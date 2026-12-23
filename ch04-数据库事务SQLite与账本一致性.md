# ch04 · 数据库事务、SQLite 与账本一致性

> 覆盖：SQLite WAL 原理与 Checkpoint/锁竞争、PostgreSQL MVCC 与隔离级别、悲观行级锁与乐观锁 CAS、PostgreSQL 事务 `aborted` 态与 `SAVEPOINT`、金融定点 `Numeric/Decimal` 与舍入、复式记账与只追加流水+快照投影、Keyset 游标分页与消 N+1、四层分布式幂等闭环、跨存储一致性与 Outbox、移动加权平均成本（WAC）、单真源白名单状态机、账本并发测试体系与一线排错。
> 简历对应锚点：`Agent Platform`（`modernc.org/sqlite` 单副本 WAL 控制面、三层创建幂等、`cleanupOMPSecret` 跨存储补偿、5 态白名单 FSM 与 `ready_timeout` 真源收口事故、长轮询严禁持有 SQLite 事务）与 `QuantAgent`（PostgreSQL + SQLAlchemy 7 表虚盘钱包、`Numeric(24,8)` + `Decimal`、`(account_id, idempotency_key)` 唯一键抢占 + `begin_nested()` SAVEPOINT 隔离、跨币种手续费与 WAC 建模、HITL 审批 `SELECT ... FOR UPDATE` + `_DeferredApprovalEventPublisher` + `(order_col, approval_id)` Keyset 游标分页 + `latest_decision_record_id` 循环外键消 N+1，及真实可深挖的 Lost Update / Outbox 演进缺口）。
> 答案读法：**加粗句连读就是可背的骨架**；正文按工程师对工程师语域写，通用工程词直接用，领域黑话随用随释；宁可写长讲透，不压缩到失真。
> 术语白话速查：
> - **WAL（Write-Ahead Logging）**：写前日志模式，改数据不直接覆盖主库文件，而是顺序追加写进 `-wal` 文件，让读和写互不挡道。
> - **Checkpoint（检查点）**：把 `-wal` 文件里攒好的最新数据页搬回主数据库文件并截断日志的“归档”动作。
> - **MVCC（多版本并发控制）**：数据库给每行数据保存多个版本快照，不同事务按各自的时间戳读不同版本，避免普通读写互相加锁阻塞。
> - **Lost Update（丢失更新）**：两个并发事务各自读到余额 100，一个扣 30 写回 70、一个扣 20 写回 80，后写的直接把先写的扣款覆盖蒸发掉。
> - **CAS（Compare-And-Swap）**：更新语句带上旧条件（如 `WHERE version = 3` 或 `WHERE status = 'running'`），只有现状没被别人改过才允许写入，影响行数为 0 就说明撞车了。
> - **SAVEPOINT（保存点）**：大事务里面的“子存档点”，里面某条语句报错时只回滚到存档点，不连累外层整个 PostgreSQL 事务作废。
> - **复式记账（Double-Entry）**：每笔资金或资产变动都拆成清晰可溯源的平衡分录（如 `TRADE` + `FEE`），只追加绝不篡改，余额可以随时从流水重算校验。
> - **WAC（Weighted Average Cost，移动加权平均成本）**：每买入一批资产就按新旧总成本除以新总股数重新算持仓均价；卖出只减数量不改变剩余持仓的单股均价。
> - **Transactional Outbox（事务发件箱）**：业务数据和“待发消息”在同一个数据库事务里落盘，再由独立后台扫表异步投递给 MQ/事件总线，消灭“库交了消息没发出去”的双写不一致。
> - **Keyset Pagination（游标分页）**：不用 `OFFSET 100000` 傻扫前十万行，而是拿上一页最后一条记录的 `(排序列, 主键ID)` 当书签，用索引直接定位下一页。
> - **N+1 查询问题**：先查 1 次拿 50 条主记录，又在循环里逐条发 50 次 SQL 查每条的关联明细，把数据库打成筛子。
> - **Fencing / 幂等载荷指纹**：把请求关键参数算成稳定哈希（SHA-256）和 `idempotency_key` 绑在一起，防止客户端复用同一个 key 却偷偷换了金额或参数。

---

## 4.1 八股题（Q4.1–Q4.7）

**Q4.1【八股·L2·Go后端】SQLite 的 WAL（Write-Ahead Logging）模式底层是怎么工作的？为什么它能做到“读者不阻塞写者、写者不阻塞读者”，Checkpoint 机制和单写者锁 `SQLITE_BUSY` 又是怎么回事？**

- **人话版**：传统 Rollback Journal 模式改数据时要直接动主文件，所以写的时候不能读、读的时候不能写；WAL 模式改为“只往旁边一个 `-wal` 文件末尾顺序追加新页”，读者拿着自己开始时的“页码水印（Read Mark）”按图索骥，写者只管往后面接着追加，彼此不打架。但写者之间依然同一时间只能有一个，且如果一直有长事务读者钉在旧水印上，Checkpoint 就搬不动日志，`-wal` 文件会被撑爆。
- **主线（照这条线讲）**：
  1. **核心机制：写前追加 + `-shm` 共享内存索引实现快照读**。开启 `PRAGMA journal_mode=WAL` 后，写事务不再原地覆盖 `.db` 主文件，而是把修改后的完整数据页顺序追加到 `.db-wal` 文件末尾，提交时写入带 commit 标记的帧。每个读事务开始时，会在 `.db-shm`（WAL-index 共享内存哈希表）里记下当前已提交的最大帧号（`end mark`）。读数据时先查 `-shm` 索引：如果有不超过自己 `end mark` 的最新版页就从 `-wal` 读，否则从主 `.db` 文件读。
  2. **为什么读写互不阻塞，但写写依然互斥**：因为新写事务永远往 `-wal` 末尾**更高帧号**追加，绝不覆写老读者正在看的旧帧和主文件页，所以读不拦写、写不拦读（天然实现单库级 Snapshot Isolation）。但 SQLite 架构上仍是**库级单写者锁（Single-Writer Lock）**，同一时刻全库只能有一个活跃写事务在推进 `-wal` 尾部，第二个并发写事务必须排队。
  3. **`SQLITE_BUSY` 的两大高频触发源**：
     - **写写竞争超出了 `busy_timeout`**：连接 B 尝试拿写锁时连接 A 还没提交，如果没设 `PRAGMA busy_timeout`（默认 0ms！）或者等待超过了超时阈值，立刻报 `SQLITE_BUSY`。
     - **隐蔽坑：读事务中途升级写事务（`DEFERRED` 事务直接报错不走 `busy_timeout`！）**。SQLite 默认 `BEGIN` 是 `BEGIN DEFERRED`——事务先执行了一句 `SELECT` 拿到读快照，接着再执行 `INSERT/UPDATE` 试图升级成写锁；如果此时恰巧别的连接已经提交了新写入，当前连接已无法基于旧快照安全写入（否则破坏可串行化隔离），SQLite 会**立刻跳过 `busy_timeout` 直接抛 `SQLITE_BUSY`**！解决办法是写事务显式用 **`BEGIN IMMEDIATE`**（一进事务就抢写锁，可正常走 `busy_timeout` 排队）。
  4. **Checkpoint（归档回写）与长读者的致命纠缠**：默认 `-wal` 满 1000 页（约 4MB）触发 `PASSIVE` Checkpoint，把已提交页写回主 `.db` 并复写/截断 `-wal`。但如果有一个读事务一直开着不关（比如长轮询或漏关 `rows.Close()`），它的 `read mark` 会像钉子一样钉在旧帧号上：Checkpoint 只能搬运该钉子之前的页，之后的页**无法覆盖回收**，于是 `-wal` 无限膨胀、读查询查索引越来越慢，最终触发饥饿或写锁抖动。
- **补充弹药（追问再掏）**：
  - **项目真实例证**：`Agent Platform` 控制面基于纯 Go 驱动 `modernc.org/sqlite` 跑 WAL 模式，核心生产纪律正是围绕 WAL 特性制定的：写路径全部短事务化（`CreateContainerIdempotent`、双版本 CAS 受理后立刻提交并释放连接），长轮询等待器（`maxParkedEventWaiters=128`）**严禁持有任何 SQLite 事务或游标**，绝不让长连接把 `read mark` 钉死拖垮 Checkpoint。
  - **Go `database/sql` 连接池配 SQLite 的经典坑**：如果只开 1 个连接池共享读写，读者和写者会在连接池层互相排队，白白浪费 WAL 的并发读优势；如果开多连接又不加区分，多个写 goroutine 并发抢写锁又易撞 `SQLITE_BUSY`。Go 里最稳的工程模式是**读写双连接池分离**：写池 `SetMaxOpenConns(1)` + `_txlock=immediate`（在 Go 进程内优雅排队，零 `SQLITE_BUSY`），读池 `SetMaxOpenConns(N)` + `mode=ro` 吃满多核并发读。
  - **四种 Checkpoint 模式**：`PASSIVE`（默认，遇锁即跳过不阻塞业务）、`FULL`（等旧读者退出后搬完）、`RESTART`（重置 WAL 指针从头写）、`TRUNCATE`（把 `-wal` 文件物理截断回 0 字节，适合停机清理或维护窗口）。
- **及格线 / 加分 / 红旗**：
  - 及格线：讲清 `-wal` 追加写 + 快照读水位让读写不互斥、写写仍是单锁互斥，以及 Checkpoint 回写主库的基本概念。
  - 加分：点破 `BEGIN DEFERRED` 读升写绕过 `busy_timeout` 直接报 `SQLITE_BUSY`（必须 `BEGIN IMMEDIATE`）、解释长读事务钉死 `read mark` 导致 `-wal` 暴涨的机理、给出 Go 侧“单连接写池 + 多连接只读池”的最佳实践。
  - 红旗：以为开启 WAL 后 SQLite 就支持多进程/多线程并发写入（行级锁）；或者以为 `SQLITE_BUSY` 只要把 `busy_timeout` 调成 60 秒就能百发百中解决。

---

**Q4.2【八股·L3·架构】PostgreSQL 的 MVCC 和事务隔离级别（`READ COMMITTED` / `REPEATABLE READ` / `SERIALIZABLE`）分别如何工作？各自挡得住和挡不住哪些并发异常？**

- **人话版**：PG 的 MVCC 靠每行隐藏的“出生证（`xmin`）”和“死亡证（`xmax`）”配合事务快照来决定你能不能看见这行数据，不靠回滚段（Undo Log）原地改，而是写新元组。`READ COMMITTED` 每条 SQL 重拍一张快照，所以防不住“先读后算再写”的丢失更新；`REPEATABLE READ` 整个事务钉死第一张快照，在 PG 里连幻读和丢失更新（首次提交者胜出）都挡掉了，唯独挡不住跨行写偏斜（Write Skew），那得靠 `SERIALIZABLE`（SSI）或显式锁。
- **主线（照这条线讲）**：
  1. **PostgreSQL MVCC 的底层实现（与 MySQL InnoDB 的本质差异）**：PG 不维护单独的 Undo Log，而是把旧版本和新版本都直接存在堆表（Heap）的物理页里，每条元组（Tuple）头部带着创建事务号 `xmin` 和删除/更新事务号 `xmax`（更新本质是“把旧行标 `xmax` + 插入新行标 `xmin`”）。事务执行时拿着自己的 Snapshot（包含当前活跃未提交事务列表）对照 `xmin/xmax` 与 CLOG（提交日志）判断可见性；过期死元组由后台 `AUTOVACUUM` 异步回收（这也是 PG 怕长事务导致表膨胀的原因）。
  2. **`READ COMMITTED`（PG 默认级别）**：
     - **快照时机**：**每条 SQL 语句开始时**重新拍一张最新快照。
     - **挡得住**：脏读（Dirty Read）、脏写。
     - **挡不住**：不可重复读、幻读，以及**最致命的丢失更新（Lost Update）**——两个事务都用普通 `SELECT` 读到余额 100，在应用层各自减 20 后 `UPDATE SET balance = 80`，后提交的会静默覆盖先提交的！（即便单条 `UPDATE ... WHERE ...` 遇到行锁等待，PG 也会用 `EvalPlanQual` 重读最新已提交行再评估 WHERE，但跨两条语句的 Read-Modify-Write 完全挡不住）。
  3. **`REPEATABLE READ`（PG 里实现为 Snapshot Isolation）**：
     - **快照时机**：**整个事务的第一条查询开始时**拍一张固定快照，全事务复用。
     - **挡得住**：脏读、不可重复读、**幻读**（按 SQL 标准 RR 允许幻读，但 PG 的 SI 快照天然屏蔽了新插入行），并且**挡得住同一行的 Lost Update**——两个并发事务修改同一行时，后一个更新在等前一个提交后会直接抛序列化错误 `ERROR: could not serialize access due to concurrent update`（SQLSTATE `40001`），强制应用重试，遵循“First-Committer-Wins”。
     - **挡不住**：**写偏斜（Write Skew）**（例如两个医生同时查“值班人数 >= 2”，各自把自己改成休假，分别改了不同行不触发行冲突，结果提交后值班人数变 0）。
  4. **`SERIALIZABLE`（SSI，可串行化快照隔离）**：
     - PG 不是靠传统的两阶段范围锁把并发卡死，而是采用 **SSI（Serializable Snapshot Isolation）**：在快照隔离基础上追踪事务间的读写依赖环（`SIREAD` 谓词锁，不阻塞读写只做冲突记账），一旦检测到危险环路就中止其中一个事务报 `40001` 让业务重试。挡住所有异常（含 Write Skew），代价是冲突检测开销和更高的重试率。
- **补充弹药（追问再掏）**：
  - **项目真实例证**：`QuantAgent` 的虚盘钱包默认跑在 PostgreSQL `READ COMMITTED` 下，如果并发处理两笔同一账户成交，只用普通 `SELECT` 读 `cash_balances`/`positions` 再在 Python 里加减写回，没有 `SELECT ... FOR UPDATE`（或原子 SQL 更新），就会精准踩中 `READ COMMITTED` 的 Lost Update（这也是项目架构复盘中显式识别出的 V1 局限和演进重点）；而在 HITL 审批模块的 `submit_input()` 中则显式加上了 `SELECT ... FOR UPDATE` 锁主表行，把并发审批彻底串行化。
  - **PG 与 MySQL InnoDB 的 RR 差异（面试高频杀手锏）**：MySQL InnoDB 的 `REPEATABLE READ` 快照读看旧版，但**当前读（`UPDATE`）会读最新已提交版并默默覆写**，因此 MySQL RR 依然会产生“先快照读、应用计算、再按值 UPDATE”的 Lost Update；而 PG 的 `REPEATABLE READ` 遇到并发更新同一行会直接报错 `40001` 拦住，不会静默覆盖！
  - **使用 `RR` / `SERIALIZABLE` 必须配套应用层重试循环**：只要升级到这两个级别，业务框架就必须捕获 SQLSTATE `40001` 并实现幂等重试，否则并发稍微一高就会直接把 500 抛给前端。
- **及格线 / 加分 / 红旗**：
  - 及格线：讲清 `xmin/xmax` MVCC 原理和三种隔离级别的快照时机，明确 `READ COMMITTED` 防不住 Lost Update，`SERIALIZABLE` 防 Write Skew。
  - 加分：指出 PG 的 `REPEATABLE READ` 实际是 Snapshot Isolation（防幻读且遇同行并发写抛 `40001` 防 Lost Update，对比 MySQL InnoDB RR 的不同行为），并点出 `AUTOVACUUM` 与长事务表膨胀的关联。
  - 红旗：背错成“PostgreSQL 有 `READ UNCOMMITTED` 可以脏读”（PG 语法接受 `READ UNCOMMITTED`，但底层直接按 `READ COMMITTED` 执行，绝不会脏读）；或以为只要在数据库开了事务就不会有 Lost Update。

---

**Q4.3【八股·L2·架构】悲观行级锁 `SELECT ... FOR UPDATE` 和乐观锁 CAS（`version` / 状态机 `WHERE status = ?`）各自的原理、适用场景与死锁规避手段是什么？**

- **人话版**：悲观锁是“进卫生间先反锁门，外面排队等我出来”，适合冲突密集、不允许白干活的场景（比如热门账户扣款、审批决策）；乐观锁是“大家先各自算，提交时核对版本号没变就过，变了就打回重算”，适合读多写少、跨 HTTP/长耗时不能一直占着数据库锁的场景。防死锁的核心只有一条铁律：多行加锁全局按固定顺序排号。
- **主线（照这条线讲）**：
  1. **悲观行级锁（`SELECT ... FOR UPDATE`）原理与边界**：
     - 事务在读目标行时立刻向数据库申请排他行锁（Row Exclusive Lock），其他事务对该行的 `FOR UPDATE` 或 `UPDATE/DELETE` 必须原地阻塞等待，直到持锁事务 `COMMIT` 或 `ROLLBACK`（普通快照 `SELECT` 不阻塞）。
     - **适用场景**：**热点行高并发争抢**（比如同一钱包账户高频扣款、同一审批单并发流转），用数据库内核队列排队一次通过，避免了乐观锁高冲突下的“海量重试风暴”；但**严禁在持锁事务里调外部 RPC 或做长耗时计算**，否则连接池瞬间被打满。
     - **变体控制**：`FOR UPDATE NOWAIT`（拿不到锁立刻报错不傻等）、`FOR UPDATE SKIP LOCKED`（任务队列抢单神器，跳过被锁行直接抢下一条待办）、`FOR NO KEY UPDATE`（PG 专属，不阻塞外键引用的 `FOR KEY SHARE`）。
  2. **乐观锁 CAS（`WHERE version = :old` 或 `WHERE status IN (...)`）原理与边界**：
     - 读阶段不加任何数据库行锁，更新时通过单条原子 `UPDATE ... SET version = version + 1, ... WHERE id = :id AND version = :expected` 让数据库执行原子比较并交换，应用层检查 `rows_affected == 1`；若为 `0` 说明被并发修改，由业务层决定重读重试或直接返回冲突错误（`409 Conflict`）。
     - **适用场景**：**写冲突率低**，或**操作跨多个独立请求/人工交互/跨系统调用**（比如前端打开编辑页 5 分钟后再提交、或者控制面先落 `accepted` 双版本 CAS 再异步下发 Worker），不可能把数据库事务和行锁开着等 5 分钟。
  3. **死锁（Deadlock）的成因与四条实战规避铁律**：
     - 经典成因：事务 A 锁了账户 1 想锁账户 2，事务 B 锁了账户 2 想锁账户 1，互相等待直到数据库死锁检测器（PG 默认 `deadlock_timeout = 1s`）干掉其中一个。
     - **规避手段**：(1) **全局固定加锁顺序**（例如转账双方永远按 `account_id` 字典序/主键升序先锁小的再锁大的）；(2) **保持事务极短且避免中途锁升级**（不要先 `SELECT ... FOR SHARE` 再 `UPDATE` 升级排他锁，直接上 `FOR UPDATE`）；(3) **批量锁定用 `ORDER BY id`**：执行 `SELECT ... WHERE id IN (...) ORDER BY id FOR UPDATE` 确保多行按确定顺序上锁；(4) **确保 WHERE 命中精准索引**（否则全表扫描可能把不相关的行全锁住，大幅放大死锁概率）。
- **补充弹药（追问再掏）**：
  - **项目真实例证**：两个项目按冲突特征精准混用了两种锁：
    - `QuantAgent` 审批引擎的 `submit_input()` 用 `SELECT ... FOR UPDATE` 锁定审批主表行，把同一笔审批单上的“用户确认 / 超时过期 / 策略阻断”硬串行化，保证状态转移和只追加历史表严格一致；同时指出主表虽有 `version` 列但未落 CAS 校验，若存在无锁修改入口会有并发缺口。
    - `Agent Platform` 控制面在工作区状态机（如 `ConditionalRelease CAS`）和 Skills/MCP 双版本配置下发中大规模采用 SQLite 条件 CAS，因为下发跨越异步 goroutine 与 K8s 网络，绝不能长持数据库事务。
  - **乐观锁的 ABA 问题与防线**：如果只按 `WHERE status = 'running'` 做状态机 CAS，当状态经历 `running -> paused -> running` 绕回原位时，旧请求可能误判“状态没变”而误操作；给对象叠加单调递增的 `version` / `generation`（`WHERE status = 'running' AND version = :v`）即可彻底消灭 ABA。
- **及格线 / 加分 / 红旗**：
  - 及格线：讲清两者锁时机差异、高冲突用悲观低冲突/长交互用乐观的选型原则，以及多行按固定顺序加锁防死锁。
  - 加分：点出 `FOR UPDATE SKIP LOCKED` / `NOWAIT`、`WHERE id IN (...) ORDER BY id FOR UPDATE`、单靠状态字段 CAS 的 ABA 隐患（需叠加单调 `version`），以及悲观锁与外部 RPC 不可混用的底线。
  - 红旗：以为乐观锁“绝对不会死锁”（多条 UPDATE 交叉改不同行照样在写锁阶段死锁）；或者在 `SELECT ... FOR UPDATE` 之后还在事务里同步等第三方 HTTP 接口返回。

---

**Q4.4【八股·L3·Go后端】PostgreSQL 事务中一旦某条 SQL 报错就会进入 `aborted` 态，这是什么机制？`SAVEPOINT`（嵌套保存点，如 SQLAlchemy `begin_nested()`）如何解决这个痛点？**

- **人话版**：MySQL 里事务中某句 `INSERT` 报主键冲突，你 `catch` 住异常后，同一事务里照样能继续执行 `SELECT` 和 `COMMIT`；但 PostgreSQL 极其严格——事务里任何一句 SQL 只要出错，整个事务立刻锁死进入 `aborted` 废掉状态，后面你发什么语句全给你甩一句 `current transaction is aborted, commands ignored until end of transaction block`，除非整体 `ROLLBACK` 或者提前插了 `SAVEPOINT` 局部回滚。
- **主线（照这条线讲）**：
  1. **PostgreSQL 的全事务原子中止机制**：PG 严格贯彻事务原子性，不支持像部分其他数据库那样在报错语句处自动静默回滚单条语句。一旦事务内任何语句（哪怕是预期内的唯一键冲突 `UniqueViolation`、类型转换错、除零错）失败，服务端事务状态机直接切入 `TBLOCK_ABORT`。此后客户端哪怕在应用层 `try/except` 吞掉了异常并继续发下一条 `SELECT` 回读已有行，PG 服务端也会一律拒绝执行，持续返回 `25P02: current transaction is aborted`，直到收到 `ROLLBACK`。
  2. **`SAVEPOINT`（嵌套子事务）的工作原理**：在可能发生预期内异常的危险语句前，执行 `SAVEPOINT sp_1`（SQLAlchemy 对应 `with session.begin_nested():`），PG 会在当前主事务内开启一个子事务（Subtransaction）。如果块内语句报错，框架自动执行 `ROLLBACK TO SAVEPOINT sp_1`，**只撤销存档点之后的修改并把主事务状态拉回正常活跃态**，外层事务此前写入的数据全部保留，后面可以正常 `SELECT` 回读并 `COMMIT`；若成功则执行 `RELEASE SAVEPOINT sp_1` 合并回外层。
  3. **经典适用场景：“先抢插、撞唯一键则回读”的幂等与首次建账模式**：在分布式并发环境下，想要“不存在则插入，存在则读取”（Get-or-Create）而不破坏外层大事务（比如同一事务里还要记账、写流水），在 PG 里如果直接 `INSERT` 捕获 `IntegrityError` 再 `SELECT`，必炸 `aborted`！套一层 `begin_nested()`（`SAVEPOINT`）就能优雅把冲突隔离在子事务里，安全完成回读。
  4. **不可忽视的代价与替代品（`ON CONFLICT`）**：高频滥用 `SAVEPOINT` 在 PostgreSQL 高并发下有真实性能悬崖——每个子事务在写操作时都会分配独立的 `SubXID`，PG 内存里每个后端进程的 `SubXID` 缓存上限只有 **64 个**！单事务嵌套超过 64 个活跃子事务会溢出到 `pg_subtrans` SLRU 缓存，触发全库级剧烈的 `SubtransSLRU` 锁争用和查询雪崩。因此，简单的单表幂等插入应优先用 **`INSERT ... ON CONFLICT DO NOTHING` / `DO UPDATE`**（语句级原生原子处理，不分配 SubXID、不触发事务 aborted）；只有需要回滚多条复合操作或 ORM 强依赖 flush 建模时才用浅层 `SAVEPOINT`。
- **补充弹药（追问再掏）**：
  - **项目真实例证**：`QuantAgent` 的虚盘钱包首次建账（`cash_balances` / `positions` 首次写入）正是因为跑在 PostgreSQL + SQLAlchemy 单一大事务里，专门用 `session.begin_nested()`（即 `SAVEPOINT`）包裹建账 `add + flush`，用来隔离并发首次入账时的唯一键冲突，防止把外层成交记账事务直接打进 `aborted`；而在 SQLite 本地单测环境下，不加 `begin_nested()` 居然也能凑合跑过，这正是“单测绿、上线 PG 炸 `25P02`”的经典跨库陷阱！
  - **注意 `INSERT ... ON CONFLICT DO NOTHING` 的并发可见性小坑**：在 `READ COMMITTED` 下，如果事务 A 先插入了一行但还没提交，事务 B 执行 `INSERT ... ON CONFLICT DO NOTHING` 会阻塞等 A 提交；A 提交后 B 的 `ON CONFLICT` 啥也没插返回 0 行，此时 B 再发一条 `SELECT` 就能读到 A 提交的新行；但如果隔离级别是 `REPEATABLE READ`，B 的事务快照早于 A 的提交，B 的 `SELECT` 依然读不到那行！需要显式处理或重开事务。
- **及格线 / 加分 / 红旗**：
  - 及格线：讲清 PG 语句报错会让整个外层事务进入 `aborted` 态，应用层光 `try/catch` 没用，必须靠 `SAVEPOINT`（`begin_nested()`）局部回滚恢复主事务。
  - 加分：点出 PG 与 SQLite/MySQL 在报错后行为的差异、给出更轻量的替代方案 `INSERT ... ON CONFLICT`，并能讲出 PG 子事务 `SubXID` 超过 64 溢出 `pg_subtrans` 导致的性能悬崖。
  - 红旗：以为在 Python/Go 代码里 `try/except IntegrityError` 就能直接接着在同一个 PG 事务里继续发 SQL。

---

**Q4.5【八股·L2·架构】为什么金融与账本系统严禁使用 `float/double` 而强制用 `Numeric/Decimal`？IEEE-754 精度丢失的原理是什么，定点舍入模式 `ROUND_HALF_EVEN` 和 `ROUND_DOWN` 该怎么选？**

- **人话版**：计算机里的 `float/double` 是二进制小数，像 `0.1` 在二进制里是无限循环小数（就像 `1/3` 在十进制里除不尽），存进去那一刻就已经带了微小的截断误差。普通页面展示差个 `0.00000000000000004` 看不出来，但金融系统做对账相等判断、高频累计复利和复式试算平衡时，差一分钱都能把清结算跑挂。所以从 API、内存计算到数据库落盘必须全链路用十进制精确表示（`Decimal` + `Numeric(p, s)`），并且每一步除法/乘法都得写死舍入规则。
- **主线（照这条线讲）**：
  1. **IEEE-754 浮点数的结构性缺陷**：十进制小数 $m / 10^k$ 只有在分母质因数只含 2 时才能被二进制浮点精确表示（如 `0.5`, `0.25`, `0.125`）；而金融世界最常见的 `0.1`、`0.01`（一分钱）在二进制里都是无限循环小数，IEEE-754 双精度（53 位尾数）只能截断近似存储。于是出现经典翻车：`0.1 + 0.2 == 0.30000000000000004`；更隐蔽的是大数吃小数（当金额大到 $2^{53}$ 量级时，加一分钱会被直接吞掉）以及 `==` 对账校验彻底失效。
  2. **全链路定点化（防“中途转一次 float 全盘破功”）**：
     - **传输层（JSON/HTTP）**：严禁用 JSON Number 传高精度金额（JS `Number` 本质是 IEEE-754 `double`，大数和小数解析瞬间失真），必须用**字符串**传输（如 `"100.25000000"`），或在底层内部统一按最小单位整数（如美分/聪 Satoshi `int64`）。
     - **内存计算层**：Python 用 `decimal.Decimal`（且初始化必须传字符串 `Decimal("0.1")`，绝不能写 `Decimal(0.1)`！）、Go 用 `shopspring/decimal` 或定点整型。
     - **存储层**：PostgreSQL 用 `NUMERIC(24, 8)`（按十进制基数 10000 的数组精确存储，无二进制误差；注意在 SQLite 里没有原生定点存储，存 `REAL` 会退化回 float，必须存标准化十进制字符串或放大整数）。
  3. **核心舍入模式怎么选（绝不能依赖语言默认配置！）**：
     - **`ROUND_HALF_EVEN`（银行家舍入 / 四舍六入五成双）**：遇到 `.5` 时向最近的**偶数**靠拢（`2.5 -> 2`，`3.5 -> 4`）。长期统计下来向上舍入和向下舍入的偏差互相抵消，**无系统性偏置**，广泛用于会计记账、利息计提、统计汇总和持仓均价（WAC）核算。
     - **`ROUND_DOWN` / `ROUND_FLOOR`（截断舍入，向零/负无穷舍）**：在“**宁可少给不可超发**”的场景必须用它——例如计算用户可提现额度、按资金计算最大可买股数、利息发放给用户或切分分红零头，防止向下凑整变成向上进位导致平台垫资穿仓（“尘埃套利”攻击）。
     - **`ROUND_UP` / `ROUND_HALF_UP`（向平台保守方向进位）**：常用于计收手续费、保证金最低要求、风控风险敞口估算，确保安全垫只多不少。
- **补充弹药（追问再掏）**：
  - **项目真实例证**：`QuantAgent` 虚盘钱包全链路使用 PostgreSQL `Numeric(24, 8)` + Python `Decimal` 并禁用 float；但在深水代码审计中也暴露出一个非常真实的金融工程细节——买入更新 WAC 均价做除法 `total_cost / total_qty` 时，Python `Decimal` 默认保留 28 位上下文精度，如果未显式调用 `.quantize(Decimal("0.00000001"), rounding=ROUND_HALF_EVEN)` 统一对齐到数据库列的 8 位小数，内存返回给风控的 `WalletFacts` 数值与落库后再读出来的 8 位截断值就会产生微小尾差！明确 `quantize` 规则是生产级账本的必修课。
  - **Python `Decimal` 的两个隐蔽坑**：一是 `Decimal(0.1)` 会把已经失真的 float 原样转成 `Decimal('0.1000000000000000055511151231257827021181583404541015625')`，必须在构造器和反序列化层禁止接受 `float` 类型；二是 `Decimal` 运算依赖线程/协程本地的 `decimal.getcontext()`，切忌全局偷偷改 `getcontext().prec` 影响别的模块，应在每个量化点显式传 `quantize(..., rounding=...)`。
  - **整除余数（Penny Allocation）怎么处理**：把 100 元平分给 3 个账户，按 `33.33` 记账会凭空丢掉 `0.01` 元破坏复式平衡；生产清结算必须显式处理尾差（挂进平台尾差户/Rounding Account，或按最大余数法把 1 分钱分给指定账户），保证借贷总和严丝合缝。
- **及格线 / 加分 / 红旗**：
  - 及格线：讲清二进制浮点无法精确表示 `0.1` 的原理、全链路改用 `Decimal` + `Numeric(p, s)`（含 JSON 字符串传输）、对比 `ROUND_HALF_EVEN` 与 `ROUND_DOWN` 的适用场景。
  - 加分：点出 `Decimal(0.1)` 构造陷阱、除不尽时内存 28 位精度与库表 8 位精度的 `quantize` 对齐尾差问题（直接呼应 `QuantAgent` 实战）、以及 SQLite 无原生 `Numeric` 存储的坑和余数尾差户处理。
  - 红旗：认为“前端展示时 `toFixed(2)` 一下就够了，后端算账用 `double` 没关系”；或者以为 `ROUND_HALF_UP`（小学四舍五入）就是金融默认唯一标准。

---

**Q4.6【八股·L2·架构】复式记账（Double-Entry Bookkeeping）以及“只追加审计流水（Append-only Ledger）+ 快照投影（Balances/Positions）”双表分离，在会计和工程上有什么核心意义？**

- **人话版**：只建一张 `balance` 余额表直接 `UPDATE balance = balance - 100`，就像黑板写数字擦了重写——一旦哪天 Bug 多扣了 100 块，你连钱什么时候没的、去了哪都查无死证。复式记账 + “不可变流水表 + 当前快照表”分离，相当于**流水表是铁证如山的银行对账单（只加不改），快照表是方便快速查询的当前余额小本本**；出了任何差错，把流水从头加一遍就能抓出分毫不差的真相，甚至能一键重算修复。
- **主线（照这条线讲）**：
  1. **复式记账的会计核心：守恒律（有来必有去，恒等校验）**。每一笔资金或证券事件都不是凭空改一个数，而是记录成因果闭环、总额守恒的分录（例如买股票：现金账户借/减成交额，持仓成本增加；手续费单独拆出 `FEE` 分录对应流入平台费用科目，而不是偷偷揉进成交价里掩盖掉）。任何时候把全账本借贷方向汇总，差额必须严格为 0，这就把静默丢钱、重复记账等 Bug 变成了数学上**可自动检测的不变量**。
  2. **只追加审计流水（Append-only Ledger）的工程意义**：
     - **不可篡改与可追溯**：流水行只允许 `INSERT`，严禁 `UPDATE` 和 `DELETE`。哪怕业务做错了需要冲正，也是追加一条方向相反的冲正分录（Reversal / Adjusting Entry），保留完整历史现场满足金融审计合规。
     - **天然充当事件溯源真源**：每一笔分录绑定业务单号、`entry_type`（如 `TRADE` / `FEE`）、币种、发生额与幂等键，出了争议可以逐笔回放还原任意历史时刻的资产状态。
  3. **为什么还要分离出一张“快照投影表（`cash_balances` / `positions`）”？**
     - 如果每次下单风控查余额都要去 `SUM(amount)` 扫描几百万条流水记录，读性能和锁粒度会直接崩盘（没法只锁单个账户的余额行）。
     - 将“当前余额/当前持仓”物化为快照投影表，并在**同一个 ACID 数据库事务里**完成“写不可变流水 + 更新快照投影”，兼得**O(1) 快速读取与细粒度行锁**以及**不可变流水铁证**两头好处。
  4. **双表分离带来的杀手级能力：离线/准实时对账（Reconciliation）**：
     - 快照表本质上是流水表的物化视图（`snapshot == SUM(ledger_entries)`）。定期跑一条独立对账任务把每个账户的历史流水聚合一遍与快照表比对，哪怕未来代码上线引入了隐蔽的并发 Lost Update 或缓存漂移，对账脚本能在第一时间把每一分钱的差异精准揪出来，而不是拖到几个月后资损爆雷。
- **补充弹药（追问再掏）**：
  - **项目真实例证**：`QuantAgent` 的虚盘钱包采用 7 表分离设计——`cash_balances` 和 `positions` 作为快照投影表提供毫秒级风控读（并通过冻结的 `WalletFacts` / `MappingProxyType` 对外只读暴露），`wallet_ledger_entries` 作为只追加审计流水，每次成交遇到手续费强制拆分为 `TRADE` 和 `FEE` 两笔独立分录，跨币种手续费扣减对应币种现金户并留痕。同时项目复盘也明确指出，补齐“快照 vs 流水定时离线对账任务”是迈向生产级清结算的关键一步。
  - **流水表如何防止未来越滚越大**：按时间分区（PostgreSQL 按月 Range Partitioning）+ 定期归档冷分区，并引入“日切/月结检查点余额表（Period Balance Checkpoint）”，对账时只需从上一个已封账检查点往后聚合当期流水，无需每次从创世日全表扫描。
  - **绝对不要把计算出来的 `balance_after` 当成唯一校验依据**：流水表可以顺手冗余记录当笔变更后的 `balance_after` 方便客服查账单，但对账真源永远是 `SUM(delta)`，因为并发漏锁时 `balance_after` 本身也可能被算错。
- **及格线 / 加分 / 红旗**：
  - 及格线：讲清只更新余额表无法溯源对账、只扫流水表性能太差，双表在同事务里协同写入，兼顾查询性能、审计不可变性与可重算校验。
  - 加分：准确拆解 `TRADE` 与 `FEE` 分录拆分的会计意义、说明冲正走反向追加而非 `UPDATE`、提出 `snapshot == SUM(ledger)` 对账闭环与日切检查点分区归档。
  - 红旗：觉得把 `wallet_ledger_entries` 改成允许 `UPDATE` 修正错账更方便；或者把流水写进异步 MQ 允许丢消息（把财务真源当普通业务日志用）。

---

**Q4.7【八股·L2·平台】Offset 分页和 Keyset 游标分页（`(order_col, id)` 复合索引）本质区别是什么？在 ORM 列表页里如何彻底消除 N+1 查询？**

- **人话版**：`OFFSET 100000 LIMIT 20` 就像去翻一本没有书签的书，每次都要从第 1 页一页一页数到第 100000 页再撕下 20 页扔掉前面十万页，越翻越慢，而且中途前面新插了一条数据，整页内容就会错位重复；Keyset 游标分页直接记下上一页最后一条的 `(时间戳, ID)` 当书签，走 B+ 树索引一把精准定位，翻到第一千万页照样 1 毫秒。消 ORM N+1 的本质是把“循环里查 N 次”改成“先收齐主表 ID，用一次 `IN (...)` 批量捞回来拼装”。
- **主线（照这条线讲）**：
  1. **Offset 分页的两大硬伤**：
     - **深分页性能退化（$O(N)$ 扫表）**：数据库执行 `OFFSET 100000 LIMIT 20` 必须扫描、排序并丢弃前 100,000 条满足条件的记录，I/O 和 CPU 随页码线性暴涨。
     - **动态写入下的漂移（重复与漏行）**：用户在看第 1 页时，列表顶部新插入了 2 条数据，切到第 2 页时原本第 1 页末尾的 2 条会被挤到第 2 页重复出现；若前面删了数据则会直接漏看几条。
  2. **Keyset（Seek / Cursor）游标分页的精确实现**：
     - **为什么必须用 `(order_col, id)` 双列复合游标，而不能只用单列 `created_at`？** 因为高并发下多条记录的 `created_at`（排序列）完全可能相同！只按 `WHERE created_at < :last_ts` 翻页，会把同一毫秒里的其他记录直接跳过漏掉。必须把唯一主键 `id` 作为决胜列（Tie-breaker），建立对应的复合索引 `(order_col DESC, id DESC)`，查询条件使用 PostgreSQL 原生行值比较（Row Value Comparison）：
       `WHERE (order_col, id) < (:cursor_col, :cursor_id) ORDER BY order_col DESC, id DESC LIMIT :limit`
       （支持精确走复合索引范围扫描，复杂 OR 写法很容易让优化器退化丢索引！）。
     - **游标编码与诚实边界**：将 `(order_col, id)` 序列化为不透明 Base64/签名 Cursor 返回前端；缺点是不支持随意跳到“第 57 页”，所以适合信息流、审计日志、审批单列表、订单历史等无限滚动或上/下一页场景。
  3. **ORM N+1 查询的成因与四种彻底消除手段**：
     - **成因**：ORM 默认的懒加载（Lazy Loading）让你查 1 次拿回 50 条审批主表记录，模板/序列化层遍历每条记录访问 `approval.latest_decision` 或 `approval.items` 时，悄悄往数据库补发了 50 条独立 `SELECT`。
     - **解法 1（批量 `IN` 预加载，如 SQLAlchemy `selectinload`）**：发 1 条主查询拿 50 个 ID，再发 1 条 `SELECT ... WHERE id IN (id1, ..., id50)`，总共恒定 2 条 SQL，完全避开多对多 JOIN 导致的笛卡尔积数据膨胀，内存映射最稳。
     - **解法 2（单次 `LEFT JOIN`，如 `joinedload`）**：适合严格 1-to-1 或 N-to-1 关联（如主表通过 `latest_decision_record_id` 关联唯一一条最新决策），1 条 SQL 搞定。
     - **解法 3（主键/最新指针冗余 + 批量 `IN`）**：当业务列表只需要展示“一对多子表里的**最新那一条**”时（比如每个审批单只看最新决策），直接 `selectinload` 全量历史会把几百条无用旧记录拉进内存；在主表维护一个 `latest_decision_record_id` 指针，列表页收齐这 50 个指针 ID 做一次 `WHERE decision_id IN (...)` 批量回查，精准做到零 N+1 且零冗余数据拉取。
     - **解法 4（测试期守门）**：在 CI 测试中挂载 SQL 查询计数器或开启 SQLAlchemy `lazy="raise"`（严禁隐式懒加载，敢漏预加载直接抛异常），从机制上杜绝 N+1 悄悄回流。
- **补充弹药（追问再掏）**：
  - **项目真实例证**：`QuantAgent` 的 HITL 审批列表页就是教科书级组合拳——分页直接用 `(order_col, approval_id)` 复合索引的 Keyset 游标分页；同时针对审批主表与 4 张 append-only 历史表（`inputs`/`evaluations`/`decisions`/`audit_records`）的一对多关系，在主表上维护 `latest_decision_record_id`（通过 `use_alter=True` 解决建表循环外键），列表查询先拿主表页再把非空的 `latest_decision_record_id` 做一次批量 `IN` 查询，彻底消灭 N+1 和全量历史拉取。
  - **复合排序方向不一致导致索引失效的坑**：如果查询写 `ORDER BY created_at DESC, id ASC`，而你建的索引是 `(created_at DESC, id DESC)`，PostgreSQL 在某些版本/写法下无法纯向前扫索引且行值比较 `(<)` 不能直接用于一升一降混合排序；务必保持两个排序列同向（全 `DESC` 或全 `ASC`）并与索引排序方向严格对齐。
- **及格线 / 加分 / 红旗**：
  - 及格线：讲清 Offset 深分页扫表慢与动态漂移问题、Keyset 用 `(order_col, id)` 防同时间戳漏行，以及用 `IN` 批查或 JOIN 替代循环单查消 N+1。
  - 加分：指出 PostgreSQL 行值比较 `(a, b) < (x, y)` 对复合索引的友好性、区分 `selectinload` vs `joinedload` 的适用边界、给出主表 `latest_*_id` + 批量 `IN` 解决“一对多取最新一条”的经典方案，以及 `lazy="raise"` 测试期守门。
  - 红旗：游标只放一个 `created_at` 不加唯一主键 `id`；或者以为消除 N+1 就是“不管一对多还是多对多，全都无脑写 5 张表大 `LEFT JOIN`”。

---

## 4.2 原理深挖（Q4.8–Q4.13）

**Q4.8【原理·L4·架构】一套生产级分布式幂等设计应该怎样构建四层完整闭环（无锁快查 + 载荷哈希防同名篡改 + 唯一约束抢占占位 + 并发冲突回读语义）？对比 `Agent Platform` 和 `QuantAgent` 两个项目的真实实现异同与缺口。**

- **人话版**：只写个 `if exists(key): return old` 叫“假幂等”，两个并发请求同时查到不存在，照样双双写穿；只靠数据库唯一索引挡住重复插，又挡不住客户端手滑拿同一个 `idempotency_key` 偷偷换了金额或镜像参数。完整的生产级幂等必须像四道安检门：**快查挡重放 -> 载荷哈希防串改 -> 唯一约束原子抢位 -> 并发撞车安全回读**。
- **主线（照这条线讲）**：
  1. **第一层：无锁快查（Fast Path）—— 拦截绝大多数延迟重试，不碰写锁**。客户端超时重试通常发生在首次请求已经落盘几秒之后。入口先用只读查询按 `(租户/账户作用域, idempotency_key)` 查记录：如果已经存在，直接进入第二层比对并返回历史结果，完全跳过高开销的锁竞争、参数构筑和下游外部调用。
  2. **第二层：载荷哈希校验（Payload Fingerprint / `CreateRequestHash`）—— 严防“同 Key 不同参”静默吃错单**。客户端可能因为 Bug（如把固定订单号或未递增的序列号当 key）拿同一个 `idempotency_key` 发来截然不同的请求体（比如第一次买 10 股，第二次改成了买 100 股）。服务端必须对请求的规范化核心参数算稳定摘要（如 Canonical JSON 的 SHA-256）连同 key 一起落库。快查或冲突回读命中已有 key 时，**必须比对 `stored_hash == current_hash`**：一致才返回首次结果（幂等成功），不一致立刻拒掉报 **`409 Conflict`**！
  3. **第三层：数据库唯一约束原子抢占占位（Atomic Claim）—— 彻底封死并发穿透**。任何“先 `SELECT` 再 `INSERT`”在并发下都有窗口期，最终仲裁者必须是数据库的物理 `UNIQUE(scope_id, idempotency_key)` 约束（单机/单写者场景可在进 DB 前加一层进程内局部锁如 `createMu` 削峰，但绝不能替代 DB 唯一约束）。写入动作必须把“占位记账”放在同一事务内通过 `INSERT` / `flush` 抢占唯一索引，只有一个赢家能继续推进副作用。
  4. **第四层：并发冲突回读语义（Conflict Read-Back）—— 让并发输家体面拿回赢家的结果**。当两个一模一样的请求在毫秒级并发到达，输家撞上 `UniqueViolation` 时，不能粗暴给用户甩一个 `500 Internal Server Error`：
     - 在 PostgreSQL 事务内，如果输家还在复杂事务里，需要通过 `SAVEPOINT` 或独立只读事务安全回读赢家已经提交的记录；
     - 回读后**同样必须补做第二层载荷哈希比对**（防止两个并发请求本身就是同 Key 不同参！），一致则返回首次结果（标记 `created=False`），不一致返回 `409 Conflict`。
     - *边界注意*：如果赢家事务还在运行中尚未提交，输家在 `READ COMMITTED` 下撞唯一索引时会短暂等待赢家提交/回滚（PG 唯一索引冲突等待机制），赢家提交后再回读即刻可见；若赢家回滚，输家甚至可能直接接棒插入成功。
- **补充弹药（追问再掏）**：
  - **两项目真实实现对比与坦诚缺口（面试极具杀伤力）**：
    - **`Agent Platform`（工作区创建幂等）**：实现了完整的“三层防线 + 哈希防篡改”——无锁快查 `IdempotencyKey` + `CreateRequestHash`（hash 不同直接 409）→ `createMu` 锁内二次复查（Double-Checked Locking 削峰）→ SQLite 事务 `CreateContainerIdempotent` 落盘；由于控制面单副本，且涉及 K8s 外部副作用（如 OMP Secret），还叠加了创建失败时的跨存储补偿 `cleanupOMPSecret`（`context.WithoutCancel` + 10s 超时且**先查 DB 确认无行再删 Secret**）。
    - **`QuantAgent`（虚盘钱包成交幂等）**：跑在多连接 PostgreSQL 上，实现了极干净的“单事务 `add + flush` 抢 `(account_id, idempotency_key)` 唯一约束 + 并发冲突回读返回 `created=False`”，并且首次建账用 `session.begin_nested()`（`SAVEPOINT`）防外层事务 `aborted`；**真实已知缺口**是 V1 尚未保存和校验 `request_payload_hash`（重复 key 带不同成交参数会被直接回读旧单而不报 409），这也是明确规划在 V2 补齐的加固项。
  - **作用域（Scope）绝对不能全局裸放 `idempotency_key`**：唯一键必须带上租户/账户前缀 `(account_id, idempotency_key)` 或 `(tenant_id, op_type, idempotency_key)`，否则租户 A 猜到或碰撞了租户 B 的 key，不仅会报错还可能造成跨租户信息探测（甚至越权读出别人结果）。
- **及格线 / 加分 / 红旗**：
  - 及格线：讲出不能只靠先查后插、必须用数据库唯一索引兜底、并发冲突回读旧结果，以及需要校验参数一致性防同 key 篡改。
  - 加分：完整串起四层闭环，精准对比两个真实项目在载荷哈希、进程锁削峰、PG 唯一键并发抢占与 SAVEPOINT 上的取舍与已知缺口，强调唯一约束必须带租户作用域。
  - 红旗：觉得用 Redis `SETNX` 就能替代数据库唯一约束做金融账本幂等（Redis 丢数据/主从切换瞬间立刻双花）；或者撞上唯一键冲突直接不比对参数就把旧结果原封不动返回。

---

**Q4.9【原理·L4·架构】跨存储一致性难题怎么解？对比“SQLite + K8s Secret 失败补偿”和“PostgreSQL + 事件总线（先提交后发 vs 延迟内存发布 vs Transactional Outbox）”的故障矩阵。**

- **人话版**：只要一次业务同时要写两个没有共享事务的系统（比如 SQLite + K8s，或者 PostgreSQL + Discord/Kafka 事件总线），就不存在绝对的“瞬间同时成功”，永远会面临“A 成功了 B 挂了，或者进程死在 A 和 B 中间”的裂缝。解法按业务容忍度分三档：可补偿的资源走“先落状态/先查真源再精确补偿”，可容忍极低概率丢通知的走“提交后延迟内存发”，绝不能丢事件的核心链路必须上“同库事务发件箱（Transactional Outbox）”。
- **主线（照这条线讲）**：
  1. **场景一：SQLite + K8s Secret 跨存储创建失败补偿的致命陷阱与正确解法**
     - 创建工作区既要往 K8s 建 `<id>-omp-models` Secret，又要往 SQLite 写工作区记录。如果先建了 Secret，后续写 SQLite 失败（或者请求 `ctx` 刚好被客户端取消），直接不管就会在集群里残留带明文密钥的孤儿 Secret。
     - **两大隐蔽暗坑**：
       1. *用原请求的 `ctx` 去删 Secret*：如果失败本来就是客户端断连触发 `ctx.Canceled`，你拿同一个已取消的 `ctx` 调 K8s `DeleteSecret` 必败，补偿彻底失效！必须切 **`context.WithoutCancel(ctx)` + 独立短超时（如 10s）**。
       2. *盲目回滚误删合法资源*：假设 SQLite 写超时或并发冲突时，其实数据已经落盘成功了（比如另一个并发幂等赢家已经落库），你盲目去删 Secret 就会把正常工作区的密钥给误删了！因此 `cleanupOMPSecret` 的铁律是：**补偿删除前，必须先反查 SQLite 确认确实不存在该工作区记录，才允许执行 Delete**。
  2. **场景二：PostgreSQL + 事件总线（Kafka/内部 EventBus/Discord）三种模式的故障矩阵对比**：

| 方案 | 写库成功前发事件（Commit 前发） | 提交后内存延迟发（Deferred Publisher） | 事务发件箱（Transactional Outbox） |
| :--- | :--- | :--- | :--- |
| **DB 回滚、事件已发出（幽灵事件）** | **高发！** 消费者收到通知反查 DB 查无此单，甚至触发虚假执行 | **完全杜绝**（`commit()` 成功后才刷出内存队列） | **完全杜绝**（业务行与 Outbox 行同事务原子提交/回滚） |
| **DB 已提交、发事件前进程 Crash/OOM** | 可能发生或状态倒置 | **会丢事件！**（内存队列随进程重启蒸发，需靠对账/人工补发） | **绝不丢事件！**（重启后 Relay 扫表继续投递，至少一次） |
| **事件总线短暂宕机/超时** | 拖垮 DB 事务持锁时间甚至把主库打死 | 主业务已提交不受拖累，但内存重试易丢 | 后台 Relay 指数退避重试，主交易零感知 |
| **实现与运维成本** | 最低（但属于明确反模式） | 极低（几十行代码挂 `after_commit`） | 中等（需 Outbox 表 + Relay 轮询/CDC + 消费者幂等） |

  3. **真实工程演进路线（以 `QuantAgent` 为例）**：
     - **反面教材（Worker 端现状缺口）**：如果直接在 DB `commit()` 前发审批通知事件，一旦事务回滚或还没提交，下游 Discord 机器人立刻带着 `approval_id` 回调 API 会报 404，或展示已回滚的幽灵审批。
     - **务实过渡（API 端 `_DeferredApprovalEventPublisher`）**：把事件暂存在当前请求的内存队列，挂在 `session.commit()` 成功之后再统一 publish。瞬间根治了“幽灵事件”和“发消息拖长 DB 锁”两大顽疾；但依然诚实存在“commit 成功后的几毫秒内进程 OOM/断电导致事件丢失”的窗口。
     - **终极闭环（Transactional Outbox）**：在同一 PG 事务内把事件写进 `outbox_events` 表（状态 `PENDING`），由独立 Relay Worker 用 `SELECT ... FOR UPDATE SKIP LOCKED` 批量拉取投递（或用 Debezium 听 PG WAL CDC），下游消费者严格按 `event_id` 做幂等去重，实现真正的 **At-Least-Once + 端到端有效一次**。
- **补充弹药（追问再掏）**：
  - **为什么不用分布式事务 2PC（XA）？** K8s APIServer、Discord Webhook、LLM API 根本不支持 XA 协议；即便在都支持 XA 的数据库之间，2PC 也会把跨网络 RPC 放进持锁窗口，协调者挂掉还会导致参与者长期阻塞锁死资源。现代云原生与金融系统清一色走“本地 ACID + 幂等补偿 / Outbox + 最终一致”。
  - **Outbox 表的常见性能坑**：如果 `outbox_events` 历史数据只标 `SENT` 不清理，表和索引会越滚越大拖慢 `SKIP LOCKED` 扫描；做法是给 `WHERE status = 'PENDING'` 建 PostgreSQL **部分索引（Partial Index）**，并定期把已发送完超过 7 天的行按分区丢弃或归档。
- **及格线 / 加分 / 红旗**：
  - 及格线：能清晰对比 Commit 前发、Commit 后发、Transactional Outbox 三者在“幽灵事件”和“进程崩溃丢事件”上的差异，说明 Outbox 同事务落盘 + 后台投递 + 消费幂等原理。
  - 加分：拿出 `Agent Platform` `cleanupOMPSecret` 的 `context.WithoutCancel` + 先查 DB 无行再删的细节，以及 `QuantAgent` 中 API 端 `_DeferredApprovalEventPublisher` 与 Worker 端 commit 前发事件的真实差异与演进判据，补上 Partial Index 和 `SKIP LOCKED` 落地细节。
  - 红旗：说“把发 Kafka/发 Discord 放在数据库事务里面，如果发失败就回滚 DB 就强一致了”（这既挡不住“发成功了但 DB commit 超时/失败”的幽灵事件，又会把外部网络延迟直接拉进 DB 事务锁死连接池）。

---

**Q4.10【原理·L4·架构】在 PostgreSQL 默认的 `READ COMMITTED` 隔离级别下，同一账户并发扣款或建仓为什么依然会发生丢更新（Lost Update）？首次建账时用的 `SAVEPOINT` 到底解决了什么、又没解决什么？**

- **人话版**：很多人以为“我开了数据库事务，余额加减就绝对安全”，但在 PG 默认的 `READ COMMITTED` 下，普通的 `SELECT` 不加任何锁！两笔成交同时进来读到余额 1000，A 扣 200 写 800，B 扣 300 写 700，B 把 A 的扣款凭空抹平，白赚 200 块。而 `SAVEPOINT` 只管“账户行第一次从无到有插入撞唯一键时别把整个大事务炸废”，一旦行已经存在、进入常规的读改写更新阶段，`SAVEPOINT` 一点并发保护都不提供！
- **主线（照这条线讲）**：
  1. **精确复现 `READ COMMITTED` 下的 Lost Update 时序**：
     - 假设账户 `acct-1` 已有现金余额 `1000.00`（`cash_balances` 行已存在）。并发到达两笔不同 `idempotency_key` 的买入成交：T1 需扣款 `200`，T2 需扣款 `300`（预期最终余额 `500`）。
     - `t1`：T1 执行普通 `SELECT balance FROM cash_balances WHERE account_id='acct-1'` -> 读到 `1000`。
     - `t2`：T2 执行普通 `SELECT balance FROM cash_balances WHERE account_id='acct-1'` -> 也读到 `1000`（因为普通 `SELECT` 走 MVCC 快照读，互不阻塞）。
     - `t3`：T1 在应用层算出 `1000 - 200 = 800`，执行 `UPDATE cash_balances SET balance = 800 WHERE account_id='acct-1'` 并 `COMMIT`（写入流水 `-200`，快照 `800`）。
     - `t4`：T2 在应用层早已拿着旧值算出 `1000 - 300 = 700`，执行 `UPDATE cash_balances SET balance = 700 WHERE account_id='acct-1'` 并 `COMMIT`（写入流水 `-300`，快照 `700`）。
     - **惨烈后果**：流水表总和显示 `1000 - 200 - 300 = 500`，但快照表 `cash_balances` 停在 `700`，凭空多出 200 块且两笔交易全程未报任何错误！甚至如果 T1 扣 700、T2 扣 600，应用层校验 `1000 >= 700` 和 `1000 >= 600` 竟然**全部放行**，把账户直接扣穿成负余额！
  2. **彻底辨析：`SAVEPOINT`（`session.begin_nested()`）解决了什么、没解决什么**：
     - **它解决了什么**：只解决**“首次建账（Insert-if-not-exists）”时的唯一键冲突崩溃**——当 `acct-1` 尚无 `cash_balances` 或 `positions` 行时，T1 和 T2 同时检测到查无此行并尝试 `INSERT` 一条初始行，输家撞上 `UNIQUE(account_id, currency)` 报错；有了 `SAVEPOINT`，输家局部回滚子事务，保护外层大事务不被 PG 打入 `aborted` 态，然后继续往下走。
     - **它完全没解决什么**：
       1. 对**已存在行**的并发修改，`SAVEPOINT` 压根不会触发任何冲突，Lost Update 照常发生；
       2. 即便在首次建账撞车后，输家退出 `SAVEPOINT` 紧接着去读回那一行，如果不带 `FOR UPDATE` 锁定，回读之后和第三笔并发请求之间依然面临 Lost Update；
       3. 无法防余额扣成负数的超卖竞态。
  3. **三把真正消灭 Lost Update 的工程手术刀（按推荐度）**：
     - **手术刀 1（钱包/账本首选）：悲观行锁 `SELECT ... FOR UPDATE`**。查询 `cash_balances`（以及关联 `positions`）时，在 SQLAlchemy 里加上 `.with_for_update()`（多币种/多行时按 `(account_id, currency)` 确定性排序防死锁），强迫 T2 在 `t2` 时刻直接阻塞等 T1 提交完并拿到 T1 写入的最新余额 `800` 再做余额校验和扣减。
     - **手术刀 2（单行简单加减极简解法）：数据库端原子相对更新**。直接执行 `UPDATE cash_balances SET balance = balance - :delta WHERE account_id = :id AND balance >= :delta RETURNING balance`，连读都省了，利用 PG 行写锁和 `EvalPlanQual` 自动基于最新提交值重算并验非负（但复杂业务如同时算 WAC 均价+拆手续费仍需配合 `FOR UPDATE` 锁整组状态）。
     - **手术刀 3（低冲突可选）：乐观锁 CAS 或升级事务隔离级别到 `REPEATABLE READ`**。升级到 PG `REPEATABLE READ` 时，T2 更新 T1 改过的行会直接收到 `40001` 冲突异常，配合应用层重试循环也能兜底，但热门账户重试风暴远不如 `FOR UPDATE` 稳。
- **补充弹药（追问再掏）**：
  - **项目真实例证**：这正是 `QuantAgent` 虚盘钱包最值得拿出来和面试官深度探讨的真实演进案例——V1 做了 `SAVEPOINT` 首次建账隔离、`(account_id, idempotency_key)` 唯一约束幂等与 7 表复式流水，但更新已有余额/持仓行时漏了 `.with_for_update()`。能够主动指出自己系统 V1 的真实并发边界、精确复现 `t1–t4` 的交错时序、并讲清为什么 `SAVEPOINT` 兜不住 Lost Update，在资深面试官眼里是极高的工程诚实度与深度加分。
  - **首次建账 + 锁定的最稳组合写法**：遇到查不到行时，先执行 `INSERT INTO cash_balances (..., balance) VALUES (..., 0) ON CONFLICT DO NOTHING`（零 `SubXID` 消耗、绝不触发 `aborted`），紧接着无条件执行 `SELECT ... FROM cash_balances WHERE ... FOR UPDATE`！这样无论行原本存不存在、有没有并发抢建，执行完这两句后，当前事务都 100% 拿到了已存在行的排他锁，把建账和更新统一收敛到一条极简无分支链路。
- **及格线 / 加分 / 红旗**：
  - 及格线：能画出 T1/T2 在 `READ COMMITTED` 下的交叉读写时序说明为什么会丢更新和超扣，明确指出 `SAVEPOINT` 只管建账唯一键冲突不管更新并发，给出 `FOR UPDATE` 或原子 `SET balance = balance - delta` 解法。
  - 加分：提出 `INSERT ... ON CONFLICT DO NOTHING` + 无条件 `SELECT ... FOR UPDATE` 的两步合一范式（既省了 `SAVEPOINT` 又彻底消除建账与更新之间的竞态裂缝），并指出多行加锁排序防死锁。
  - 红旗：认为“SQLAlchemy 默认开了事务，而且我们加了 `begin_nested()`，所以不会有 Lost Update”；或者以为在 Python 里加一把 `asyncio.Lock` 就能防多 Worker / 多进程部署下的并发扣款。

---

**Q4.11【原理·L3·架构】移动加权平均成本（WAC）在多币种交易与跨币种手续费场景下如何准确建模？为什么非同币种手续费不能混进持仓均价，卖出为什么不改均价？**

- **人话版**：买股票算持仓均价（WAC），核心是“把你为了买下这批货真正花出去的同口径成本，摊到你现在手里的总股数上”。同币种手续费是买货成本的一部分，摊进均价天经地义；但如果股票按美元计价、手续费却用平台积分或另一币种（比如港币/BNB）抵扣，币种量纲都不一样，硬加就是“100 美元 + 5 块钱 = 105”的荒唐账！至于卖出，你卖掉的是一部分已经定好成本的存货，用来算这次赚赔了多少（已实现盈亏），剩下没卖的那几股当初多少钱买的压根没变，所以卖出绝不能改剩余持仓的均价。
- **主线（照这条线讲）**：
  1. **移动加权平均成本（Weighted Average Cost）的标准数学模型**：
     - 设当前持仓数量为 $Q_{\text{old}}$，持仓均价为 $P_{\text{avg, old}}$（与标的计价币种 `trade_currency` 严格一致）。
     - **买入事件**（数量 $q > 0$，成交价 $p$，手续费 $f \ge 0$，手续费币种 $C_{\text{fee}}$）：
       - 仅当 $C_{\text{fee}} == C_{\text{trade}}$ 时，计入本笔买方成本：$f_{\text{included}} = f$；否则 $f_{\text{included}} = 0$。
       - 新持仓数量：$Q_{\text{new}} = Q_{\text{old}} + q$
       - 新总成本：$Cost_{\text{new}} = Q_{\text{old}} \times P_{\text{avg, old}} + q \times p + f_{\text{included}}$
       - 新均价：$P_{\text{avg, new}} = \text{quantize}\left(\frac{Cost_{\text{new}}}{Q_{\text{new}}}, \text{scale}=8, \text{ROUND\_HALF\_EVEN}\right)$
     - **卖出事件**（数量 $q > 0$，成交价 $p$，需满足 $q \le Q_{\text{old}}$）：
       - 新持仓数量：$Q_{\text{new}} = Q_{\text{old}} - q$
       - **若 $Q_{\text{new}} > 0$，持仓均价保持绝对不变：$P_{\text{avg, new}} = P_{\text{avg, old}}$**（当 $Q_{\text{new}} == 0$ 清仓时，均价归零）。
       - 本次卖出产生的**已实现盈亏（Realized PnL）**单独核算：$\text{PnL} = q \times (p - P_{\text{avg, old}}) - f_{\text{included}}$（如果手续费异币种，则在对应币种现金账独立扣费，损益报表按结算时汇率折算，绝不污染原持仓成本）。
  2. **为什么非同币种手续费严禁混进持仓均价？**
     - **量纲污染**：股票持仓成本按 `USD` 记账，手续费如果用 `HKD`、`EUR` 或平台抵扣币支付，直接数值相加毫无物理意义。
     - **汇率锚定与可审计性问题**：如果在成交瞬间强行按某实时浮动汇率把异币种手续费折成 `USD` 揉进 `avg_cost`，一方面一旦汇率源缺失或抖动就会阻塞交易入账，另一方面事后做单币种资金对账时，现金账里扣的是 `HKD`、持仓成本里却多了一笔无法直接与 `USD` 现金流水对上的幽灵成本，破坏账表勾稽。正确做法是**现金层按实际币种独立扣减对应 `cash_balances` 并记 `FEE` 分录**，持仓 WAC 只吸收 `fee_currency == trade_currency` 的同币种成本。
  3. **为什么卖出不改变剩余持仓均价（新手最爱错的直觉）？**
     - 很多散户软件里有个叫“摊薄成本”的娱乐指标（把卖出赚的利润扣掉总成本，甚至算出负成本），但那**绝不是标准会计和量化风控里的持仓均价**！
     - 移动加权平均法把同标的存货视为同质池子：你 100 元买了 2 股，均价 100；涨到 150 卖了 1 股，你赚到的 50 元已经兑现为现金和已实现盈亏（Realized PnL）；剩下的 1 股成本依然是 100 元，它的未实现盈亏（Unrealized PnL）依然是 `150 - 100 = 50`，总盈利 `50 + 50 = 100` 严丝合缝。如果卖出改了均价，就会把已实现盈亏和未实现盈亏混为一谈，导致风控止损线（如按 `avg_cost` 跌破 -5% 触发止损）彻底乱套！
  4. **高精度舍入与防除法漂移**：
     - 频繁小额加仓做除法时，每次按固定 `scale`（如 8 位小数）做 `quantize` 会积累微小舍入残差；更严谨的进阶做法是在 `positions` 表里同时持久化 `total_cost_basis`（总成本基数）和 `quantity`，每次买入直接累加 `total_cost_basis`，展示或导出 `avg_cost` 时实时计算并 `quantize`，卖出时按比例扣减 `cost_basis`，大幅压缩连续多次除法导致的精度衰减。
- **补充弹药（追问再掏）**：
  - **项目真实例证**：`QuantAgent` 虚盘钱包精确落地了跨币种手续费独立扣减对应币种现金账户、成交与手续费拆分 `TRADE` + `FEE` 两笔不可变分录、买入仅当 `fee_currency == trade_currency` 计入 WAC 且卖出不改均价；同时在复盘中也敏锐指出了当前 WAC 除法缺少显式 `quantize` 舍入规则的改进点（应显式对齐 `Numeric(24, 8)` 精度）。
  - **WAC vs FIFO（先进先出）的业务取舍**：美股税务申报常用 FIFO 或 Specific Lot Identification（精确批次指定），需要额外建 `position_lots` 批次表记录每一笔买入的剩余数量和开仓时间；量化策略与常规交易账户的实时风控敞口与均值核算，WAC（O(1) 状态空间、无批次表膨胀）是性能与准确性的黄金标准。
- **及格线 / 加分 / 红旗**：
  - 及格线：准确写出买入 WAC 公式、说明只有同币种手续费才能计入成本、解释清楚为什么卖出不改剩余均价（区分已实现与未实现盈亏）。
  - 加分：点出混算异币种手续费会破坏单币种账表勾稽、指出持久化 `cost_basis` 缓解连续除法舍入误差、以及明确指出除法后必须显式 `quantize` 对齐存储列精度。
  - 红旗：把卖出盈利直接从剩余持仓成本里减掉算出“负持仓成本”；或者不管手续费是什么币种一律直接加进买入总成本。

---

**Q4.12【原理·L4·Go后端】高可靠白名单有限状态机（FSM）如何把业务层校验规则和数据库 CAS 约束收口为单一真源？（结合 `Agent Platform` 的 `ready_timeout` 脱节导致工作区永久卡 `failed` 的真实事故分析）**

- **人话版**：状态机最容易出的低级又致命的线上故障，就是“两张皮”：Go 业务代码里写着允许从 A 状态重试，结果底层 SQL 语句的 `WHERE status IN (...)` 或是子原因白名单里忘了同步加上这个条件。业务层一路放行、数据库层 `rows_affected == 0` 硬拦截，工作区就永远死锁在失败态谁也救不出来。根治只有一个办法：**把合法迁移边表做成唯一代码真源，业务预检和 SQL CAS 条件全部从这同一张表动态生成**。
- **主线（照这条线讲）**：
  1. **为什么必须用“白名单（Allowlist）状态机”而不是黑名单？**
     - 黑名单写法（例如 `WHERE status != 'deleting'`）在系统演化新增第 6 个状态（如 `upgrading` 或 `quarantined`）时极其危险——老代码里的黑名单会默认把新状态当成“允许操作”直接放行，引发灾难性并发踩踏。
     - 白名单模式明确枚举每一条合法的有向边 `(fromStatus, event/action, allowedReasons?) -> toStatus`，任何未显式声明的状态转移一律 Fail-Closed 拒绝。
  2. **真实事故复盘：`RetryableFailureReasons` 与 SQLite CAS 脱节导致的永久卡 `failed`**：
     - 在 `Agent Platform` 的 5 态工作区状态机（`creating / running / failed / released / deleting`）中，当工作区处于 `failed` 态时，并非所有失败都能重试（比如配置非法不能盲重，但临时超时可以）。
     - 当时代码把规则拆成了两份维护：一份在业务服务层的 `RetryableFailureReasons` 映射表里，另一份硬编码写死在底层 SQLite 存储层的 CAS `WHERE status = 'failed' AND failure_reason IN (...)` SQL 文本里。
     - 某次迭代新增了可重试失败原因 `ready_timeout`（Pod 就绪超时），只更新了业务层的 `RetryableFailureReasons`，漏改了 SQLite DAO 层手写的 `IN (...)` 白名单！结果控制面/用户发起重试时，业务层判定“允许重试”并走到数据库 CAS，SQLite 却因为 `ready_timeout` 不在 SQL 白名单里始终返回 `0 rows affected`，导致所有遇上 `ready_timeout` 的工作区**永久卡死在 `failed` 态无法自愈**。
  3. **单一真源（Single Source of Truth）的工程收口方案**：
     - **统一定义迁移规则结构体/表**：在一个独立无外部依赖的领域包（Domain Package）里声明唯一的白名单表（如 `RetryableFailureReasons` 切片/集合，以及完整的 `TransitionTable`）。
     - **SQL CAS 条件由同一真源动态绑定生成**：DAO 层严禁手写硬编码字符串状态列表！直接遍历或引用领域层导出的常量切片，参数化拼装 `WHERE status IN (?, ?) AND failure_reason IN (?, ...)`，或者把规则判断和 SQL 构建收口在同一个仓储方法里，让两处规则**在物理代码上根本没有分叉的可能**。
     - **表驱动契约测试（Matrix Contract Test）双保险**：遍历所有 `(status × failure_reason × action)` 笛卡尔积跑单测，对每个组合同时断言“业务层 `CanTransition()` 的布尔值”与“真实执行 SQLite/PG CAS 迁移是否成功”**100% 逐项一致**；一旦有人只改了一头，CI 瞬间挂红。
  4. **数据库 `CHECK` 约束与状态机协同**：还可以在建表 DDL 加上 `CHECK (status IN ('creating', 'running', 'failed', 'released', 'deleting'))` 防止拼写错误或脏数据污染状态域，但动态业务流转白名单（尤其是细粒度 `failure_reason`）由领域层单真源驱动参数化 SQL 更易平滑演进、免去频繁跑 DDL 迁移。
- **补充弹药（追问再掏）**：
  - **跨项目映照（`QuantAgent` 的审批终态漏防）**：类似的状态机收口失守在 `QuantAgent` 复盘中也出现过——审批主流程 `submit_input()` 严格校验了终态（`COMPLETED/EXPIRED/ESCALATED/BLOCKED`）防重入并记 `IGNORED` 审计，但旁路定时超时入口 `expire_approval` 却漏掉了相同的终态守卫！根源同样是把状态流转逻辑散落在多个入口，没有强制所有状态变更必须通过同一个中心化 `Transition()` 网关函数。
  - **警惕 `rows_affected == 0` 的二义性**：CAS 更新返回 0 行时，可能是“记录不存在（404）”，也可能是“当前状态/原因不允许该转换（409 Conflict）”。不要统统返回模糊的 500，在返回 0 行后（或利用 PG `RETURNING`）查回当前行真实状态与原因，给调用方明确区分 `NotFound` 与 `InvalidStateTransition(currentStatus, currentReason)`，既方便排障又防止误重试。
- **及格线 / 加分 / 红旗**：
  - 及格线：讲清白名单优于黑名单的原因、还原“业务层校验与底层 SQL 白名单分叉导致卡死”的机理，并提出把规则收口成代码单一真源 + 参数化生成 SQL。
  - 加分：结合 `ready_timeout` 真实事故和 `expire_approval` 旁路漏校验两个活生生的反例，提出“笛卡尔积矩阵契约测试验证业务预检与真实 SQL CAS 100% 一致”以及区分 `rows_affected == 0` 语义（404 vs 409）。
  - 红旗：觉得“只要数据库里加了 SQL 白名单，业务层不用管”或者反过来“业务层提前 `SELECT` 校验过状态，SQL 直接 `UPDATE ... WHERE id = ?` 就行”（后者在并发下直接被穿透）。

---

**Q4.13【原理·L3·Go后端】为什么绝对不能在持有 SQLite 事务（甚至读事务）期间执行长轮询或外部 RPC？它会在连接池、写锁和 WAL Checkpoint 上引发怎样的连锁雪崩？**

- **人话版**：持有 SQLite 事务去等一个 30 秒的长轮询或外部 HTTP 接口，相当于**一个人拿着餐厅唯一厕所的钥匙，或者占着大堂桌子不结账去外面逛街 30 秒**。如果是写事务，全系统所有写请求直接集体超时雪崩；哪怕只是只读事务，也会把 Go 连接池撑爆、把 WAL 的 `read mark` 钉死让 `-wal` 文件暴涨到几个 GB，最后连带拖死整个服务的读性能。
- **主线（照这条线讲）**：
  1. **雪崩链条 1：写锁全局冻结（如果持有写事务或隐式升级写锁）**。SQLite 全库同一时间只允许一个写事务。如果在写事务里发了一条 5 秒超时的 K8s API 或第三方 Webhook RPC，整个控制面的所有其他写接口（创建工作区、改状态、审批、心跳）全部卡死排队，5 秒一到全线爆 `SQLITE_BUSY` 500 错误，单点延迟被无限放大成全站瘫痪。
  2. **雪崩链条 2：长读事务钉死 WAL `read mark`，引发 Checkpoint 饥饿与磁盘/性能雪崩**。
     - 很多人觉得“长轮询只是读事件流，开个只读事务（`BEGIN` + `SELECT`）或拿着没关的 `*sql.Rows` 挂起等 30 秒应该不阻塞写者吧？”——大错特错！
     - 只要这个读事务没结束（或 `*sql.Rows` 没 `Close()`），它在 `-shm` 里的 `read mark` 就钉死在 30 秒前的旧帧号上。如果同时并发挂着上百个错峰进来的长轮询客户端，**每时每刻至少总有一个老读事务活着**，结果 WAL Checkpoint 永远搬不动后面的新页、永远无法把 `-wal` 重置回开头！
     - 连锁反应：`-wal` 文件从 4MB 一路狂飙到几百 MB 甚至几个 GB（吃光容器磁盘）；同时 `-shm` 哈希索引表暴涨导致每一次普通 `SELECT` 都要遍历庞大索引，读延迟从 0.2ms 恶化到几十毫秒，反过来让更多请求变慢堆积，形成正反馈死循环。
  3. **雪崩链条 3：Go `database/sql` 连接池瞬间枯竭**。哪怕你在事务外做了限流，每个长轮询请求如果占着一条数据库连接挂起 30 秒，只要来 50 个并发浏览器标签页，默认或有限大小的连接池立刻被占干，所有正常的短平快 API 请求全部卡在 `db.QueryContext` 等空闲连接直到超时。
  4. **正确架构：短事务查完即释 + 内存级事件通知 + 唤醒后二次重验**。
     - 请求进来后，先用极短的非事务/短读查询（毫秒级）校验权限并读取自 `lastEventID` 之后有没有积压事件，**立刻关闭 `*sql.Rows` 归还数据库连接**；
     - 若无新事件，将请求纯挂起在 Go 内存里的唤醒通道上（如 `chan struct{}` + 显式有界限流如 `maxParkedEventWaiters = 128` 保护内存与 FD），挂起期间**零数据库连接、零 SQLite 事务**；
     - 收到新事件唤醒（或心跳超时）后，再重新做权限与代际校验（防止挂起 20 秒期间用户已被撤销权限或 Worker 已经换代），然后再起一次毫秒级短查询读出增量事件返回。
- **补充弹药（追问再掏）**：
  - **项目真实例证**：`Agent Platform` 的双层长轮询事件流架构（内层 CP -> Worker 唤醒通道，外层 Client -> CP 长轮询）正是按这套规范死守的：外层长轮询严禁持有 SQLite 事务、用 `maxParkedEventWaiters=128` 做并发驻留上限防连接耗尽、被唤醒后必经 `ConversationAuthGuard` 重验会话权限与 Worker 代际（防权限回收/换代串流），从架构上根绝了长轮询拖死 SQLite WAL 的隐患。
  - **隐蔽的“忘关 `*sql.Rows`”等同于持有长读事务**：在 Go 里用 `db.Query()` 拿回 `rows` 后，如果中途带着 `rows` 去做流式 HTTP `Flush` 写入慢客户端（慢网络消费者卡住 `w.Write` 几十秒）才 `defer rows.Close()`，效果和在读事务里做长轮询一模一样！正确写法永远是先把有限批结果扫进内存切片 -> 立刻 `rows.Close()` -> 再往 HTTP 响应流慢慢写。
- **及格线 / 加分 / 红旗**：
  - 及格线：指出写事务做 RPC 会锁死全库写，读事务/长轮询占连接会耗尽连接池并阻塞 WAL Checkpoint 导致 `-wal` 暴涨。
  - 加分：讲透“错峰并发长读事务导致 `read mark` 永远前进不了”的 Checkpoint 饥饿机理、指出慢 HTTP 客户端未关 `rows` 的隐蔽同构坑，以及“查完即放 -> 内存驻留限流 -> 唤醒后重验权限与代际”的标准解法。
  - 红旗：以为“WAL 模式读者不阻塞写者，所以开着只读事务挂 60 秒长轮询完全无害”。

---

## 4.3 品味与判断（Q4.14–Q4.16）

**Q4.14【品味·L4·架构】平台控制面直接选用嵌入式 SQLite WAL 而不是“标配 PostgreSQL”是不是偷懒？在什么规模和边界下 SQLite 是更优解，出现哪些信号时必须迁到 PostgreSQL？**

> 场景白话：很多面试官一听“生产控制面用 SQLite”第一反应就是皱眉——“SQLite 不是玩具/本地测试库吗？”其实真正成熟的工程品味是看约束匹配度：在自托管、单副本控制面场景下，SQLite WAL 往往不是偷懒，而是主动砍掉整条数据库运维链路的最优架构决策；但你必须说得清它的硬天花板在哪、什么信号一出现就得立刻切 PG。

参考思路：
1. **为什么在特定边界内，SQLite WAL 是严格优于 PostgreSQL 的工程选择**：
   - **极致的零运维交付与零网络跳数**：像 `Agent Platform` 这类自托管控制面（单 Go 二进制 + 嵌入静态 React + `modernc.org/sqlite` 纯 Go 驱动免 CGO），用户拉起一个 Pod 挂一块 RWO PVC 就能跑完整平台，彻底免除了部署、监控、调优、升级高可用 PostgreSQL（连接池 PgBouncer、主从复制、SSL 证书、WAL 归档）的沉重门槛。同时所有 SQL 都是进程内函数调用，**读延迟是微秒级（无 TCP/序列化/内核上下文切换）**，小查询吞吐甚至吊打跨网 PG。
   - **与“单写者控制面”架构天然绝配**：控制面本身为了避免 K8s 调谐脑裂就是单副本单写者架构，控制面写入主要是工作区 CRUD、状态机流转、配置下发记录和少量事件元数据——属于典型的“**中低频短事务写（几到几百 TPS）+ 中高频点查读**”。SQLite WAL 配合理短事务和 `synchronous=NORMAL` 轻松扛下每秒数千次简单写入和数万次并发读，完全不在性能红线内。
2. **明确画死 SQLite 的硬天花板（什么时候绝不能用，以及迁移 PG 的五大触发信号）**：
   - **信号 1：需要多副本同时直写数据库（横向扩展 / 零停机滚动升级多活）**。SQLite 锁机制依赖本地文件系统/共享内存（`-shm`），绝不能跨网络挂载 NFS/SMB 多节点并发写（会直接写烂库文件）。一旦业务需要多副本无状态 API 并发写库，必须迁 PG。
   - **信号 2：写入出现持续高并发写锁争用或复杂写事务**。例如高频订单撮合、金融钱包并发资金流转（需要行级锁 `SELECT ... FOR UPDATE` 让账户 A 和账户 B 真正并行扣款互不阻塞）——SQLite 是库级单写锁，不同账户的扣款也要互相排队，此时必须上 PostgreSQL（这也是 `QuantAgent` 钱包与审批直选 PostgreSQL 的根本原因）。
   - **信号 3：原生定点金融类型与高级查询能力刚需**。SQLite 没有真正的 `NUMERIC(24, 8)` 精确十进制类型（存文本不能直接做高精度 SQL 聚合计算）、不支持 `FOR UPDATE SKIP LOCKED`（做 Outbox / 分布式抢单队列极别扭）、也不支持局部索引/分区表/强类型约束。
   - **信号 4：数据量与高可用灾备 SLA 升级**。单库体积逼近几十 GB 级导致全量备份窗口过长，或者企业客户要求跨可用区实时流复制（RPO = 0，RTO < 30s），虽然有 Litestream 可以做 SQLite 异步 WAL 流式备份到 S3，但强同步跨 AZ 复制仍是 PostgreSQL 主从的绝对主场。
   - **信号 5：多服务/多语言直接共享底层数仓与 BI 分析**。
3. **好品味的关键：提前留好“无痛迁移的边界”**：
   - 在代码架构里把存储抽象成清晰的 Repository 接口，避免把 SQLite 专属方言（如隐式弱类型、无显式类型转换）泄露到核心领域层（例如 `Agent Platform` 严格要求 `internal/controlplane/native/*` 领域包禁止导入 SQLite/HTTP/client-go），同时把 SQL 迁移脚本规范化管理，这样在前期享受 10 倍交付效率红利，真撞上迁移信号时也能平滑切到 PG。

- **追问链**：
  1. *追问 1*：`Agent Platform` 选了 `modernc.org/sqlite`（纯 Go 转译版）而不是 `mattn/go-sqlite3`（CGO C 版），这背后是怎么权衡的？
     - *答法*：`mattn/go-sqlite3` 依赖 CGO，会直接破坏 Go 极简静态交叉编译体验（Windows/macOS/Linux 多平台和极简 `distroless`/`alpine` 镜像构建麻烦，且每次 CGO 调用存在栈切换开销和潜在 C 内存安全问题）；`modernc.org/sqlite` 纯 Go 零 CGO，构建极快、容器镜像极小，对于控制面这种非极限 IO 压测场景，略微的性能折损（通常 15–30%）完全可以接受，换来的是跨平台交付和工程链路的极度干净。
  2. *追问 2*：SQLite 跑在单副本 K8s Pod 里，怎么保证 PVC 坏了或者误操作不丢控制面数据？
     - *答法*：绝对不能直接用 `cp` 拷贝正在 WAL 写入中的 `.db` 文件（会拷出撕裂损坏的库！），必须使用 SQLite 原生 Online Backup API（或 `VACUUM INTO '/backup/snap.db'` 生成一致性快照）定时落对象存储，或者挂载 Litestream 持续把 WAL 帧流式同步到 S3 兼容存储，做到秒级 RPO。
- **及格线 / 加分 / 红旗**：
  - 及格线：明确 SQLite WAL 适合单副本自托管、中低频短写场景，并能说出“需要多副本并发写”和“需要行级锁并行写（如金融账本）”是迁 PG 的核心分水岭。
  - 加分：把 `Agent Platform`（控制面选 SQLite WAL）和 `QuantAgent`（账本/审批选 PG）放在同一套架构判据下做精准对比，点出 `modernc.org/sqlite` 去 CGO 取舍、SQLite 禁 NFS 多写、`VACUUM INTO` / Litestream 备份方式。
  - 红旗：非黑即白地说“生产环境永远不能用 SQLite”；或者反过来盲吹“SQLite 万能，金融撮合也能拿 SQLite 挂 NFS 扛多实例”。

---

**Q4.15【品味·L3·架构】在审批/账本主表上冗余一个指向最新明细的外键（例如 `latest_decision_record_id` + SQLAlchemy 循环外键 `use_alter=True`）来换取列表页零 N+1 查询，这笔账值不值得？怎么避免冗余字段漂移？**

> 场景白话：审批主表 `approvals` 和不可变决策明细表 `approval_decisions` 是典型的一对多关系（每次审批可能经历多次评估、驳回、升级、最终决策）。列表页一页展示 50 条审批单，每条都要把“最新那条决策摘要”一起画出来。如果不加冗余字段，要么扫 N+1，要么在列表 SQL 里写复杂的 `LATERAL JOIN` / `DISTINCT ON` 窗口函数。加一个 `latest_decision_record_id` 外键指针，查询瞬间变极简，但引入了冗余状态和两张表互指的循环外键——这笔交易划算吗？

参考思路：
1. **先算这笔架构账：什么时候极度划算，什么时候不值得**：
   - **极度划算（推荐做）的场景**：
     - 明细表是**只追加不可变（Append-only）**的（不存在删掉最新一条明细导致指针回退找“倒数第二条”的噩梦！）；
     - 读多写少，列表页高频需要按页展示“最新一条明细的多个字段”，且主表写入本来就收敛在单一受控事务入口里（比如 `QuantAgent` 的 `submit_input()`，本来就拿着主表 `SELECT ... FOR UPDATE` 行锁）；
     - 性能收益巨大：查询退化为“1 次 Keyset 查主表 + 1 次按主键 `WHERE id IN (...)` 查明细表”（恒定 2 条主键/索引点查，零窗口排序、零 N+1、零历史全量拉取）。
   - **不值得（反模式）的场景**：
     - 明细表支持任意删除/乱序补录历史（维护“谁是最新”需要反复重算回退，极易错）；
     - 存在十几个散落微服务或人工脚本直接往明细表插数据，无法保证所有写入口同步更新主表指针。
2. **怎么处理循环外键（`approvals.latest_decision_record_id -> decisions.id` 且 `decisions.approval_id -> approvals.id`）的工程麻烦？**
   - **DDL 建表与迁移解耦**：不能在 `CREATE TABLE` 时同时声明相互依赖的刚性外键，否则建表/删表直接死循环报错。标准解法正是 `QuantAgent` 采用的 **SQLAlchemy `ForeignKey(..., use_alter=True)`**：Alembic 迁移自动拆分为“先建两张表 -> 再通过 `ALTER TABLE ADD CONSTRAINT` 补加外键”，降级删表时反向先 `DROP CONSTRAINT`。
   - **写入顺序零循环**：插入新审批单时 `latest_decision_record_id` 初始为 `NULL`（可空），写明细行时 `approval_id` 已有值，明细 `flush` 拿到 `decision_id` 后再把主表指针更新上去——正常业务写入完全不撞循环约束。
3. **四道铁律彻底杜绝“冗余指针与明细表漂移”**：
   - **铁律 1（同事务 + 主表行锁绑定写入）**：任何向 `decisions` 插入新记录的入口，必须在**同一个 ACID 事务**里、在持有主表 `SELECT ... FOR UPDATE` 行锁的前提下原子更新 `approvals.latest_decision_record_id`，彻底堵死“并发插入两条决策，先插的后更新把指针指回旧记录”的乱序覆盖！
   - **铁律 2（单一写入口收口）**：禁止业务层直接往 `decisions` 裸插记录，所有决策落盘强制收口到唯一的仓储方法 `append_decision_and_advance_pointer()`。
   - **铁律 3（数据库外键守住引用真实性）**：既然加了 `use_alter=True` 外键，就天然挡住了“指向不存在明细 ID”的悬空指针（甚至可进一步加复合外键 `(approval_id, latest_decision_record_id) -> decisions(approval_id, id)` 防止指歪到别的审批单明细上！）。
   - **铁律 4（兜底巡检对账）**：因为 `decisions` 是 append-only 的，可以随时跑一条极简巡检 SQL（对比主表指针与 `MAX(created_at/seq)` 最新决策）验证零漂移。

- **追问链**：
  1. *追问 1*：如果不加这个冗余列，PostgreSQL 原生有没有优雅的单 SQL 方案在列表页取每个主表的最新一条明细？和冗余指针怎么对比？
     - *答法*：有，PostgreSQL 最优雅的写法是先按 Keyset 分页查出当前页 50 条主表作为子查询/CTE，再 **`LEFT JOIN LATERAL (SELECT * FROM decisions d WHERE d.approval_id = a.id ORDER BY d.created_at DESC, d.id DESC LIMIT 1) latest ON true`**（配合 `(approval_id, created_at DESC, id DESC)` 复合索引，只跑 50 次索引顶部点查，比全表 `DISTINCT ON` 快几个数量级）。对比来看：`LATERAL JOIN` 零冗余零漂移，但 ORM 表达较丑且跨方言（如 SQLite 单测不支持 `LATERAL`）兼容差；冗余 `latest_decision_record_id` 在 append-only + 单锁入口场景下可读性、跨库兼容性和极简点查性能都更胜一筹。
  2. *追问 2*：为什么前面强调“哪怕同事务也要先 `FOR UPDATE` 锁主表”，不锁主表会不会漂移？
     - *答法*：一定会！假设 T1 先插了 `decision_1`，T2 晚 2ms 插了 `decision_2` 并先提交把主表指针设为 `decision_2`，紧接着 T1 才把主表指针更新为 `decision_1` 并提交——结果两笔都在事务里，指针却永久指回了过时的 `decision_1`！持有主表 `FOR UPDATE` 行锁把两次追加完全串行化，就能确保指针永远严格指向最后提交的那一条。
- **及格线 / 加分 / 红旗**：
  - 及格线：能从读写比、是否 append-only、列表页查询性能三个维度权衡值不值得，说明必须同事务更新并用 `use_alter=True` 解决迁移循环外键。
  - 加分：精准点出**不锁主表时并发插入仍会产生指针倒退漂移**、提出复合外键 `(approval_id, latest_decision_record_id)` 防跨单指歪、以及与 PG `LATERAL JOIN` 方案的横向对比。
  - 红旗：一听到“冗余字段”就教条喊“违反数据库第三范式绝不能用”；或者觉得只要在同一个事务里写主表和明细表，不加行锁也不会漂移。

---

**Q4.16【品味·L3·架构】当客户端带着重复的 `idempotency_key` 却传了不同请求参数时，服务端应该静默返回首次结果，还是坚决报 `409 Conflict`？怎么设计才能不误伤正常重试？**

> 场景白话：幂等接口最容易踩的设计分歧——客户端发了同一个 `idempotency_key: "req-001"`，但第一次传 `amount=100`、第二次传 `amount=500`（或者第一次建 Codex 工作区、第二次改成了 OMP 工作区）。有人说“幂等不就是返回第一次结果吗？直接把 `100` 的结果返回去就行”，另一派说“必须坚决报 `409 Conflict`”。你怎么拍板？

参考思路：
1. **核心立场：必须坚决报 `409 Conflict`（或 `422`），绝不能静默返回首次结果！**
   - **静默返回旧结果的严重危害**：重复 key 配不同参数，**100% 说明调用方存在严重 Bug**（例如前端表单二次提交忘了重新生成 UUID、任务调度器把非唯一业务号误当幂等键、或者重试逻辑在重试途中偷偷改了价格/镜像配置）。如果服务端“贴心地”静默返回 `200 OK` 和第一次的结果，调用方会误以为“我刚发的新参数 `500` 已经生效了！”，从而把一个原本应该立刻暴露的客户端 Bug 掩埋成极其隐蔽的资损或配置错乱事故（例如 Stripe、Adyen 和 `Agent Platform` 的 `CreateRequestHash` 均强制返回 `409 Conflict`）。
   - **幂等的严谨定义**：幂等性承诺的是 $f(f(x)) = f(x)$——针对**同一个输入 $x$** 重复执行多次等价于执行一次；当输入变成了 $y \neq x$ 时，这根本不是合法的重试，而是对同一个幂等槽位的非法篡改/冲突。
2. **怎么计算载荷指纹，才能既抓出真实篡改、又不误伤合法重试？**
   - **只对“决定业务语义的规范化载荷（Canonical Payload）”算 SHA-256，剔除易变噪声字段**：
     - 合法的自动重试中间件（SDK / API Gateway / 队列消费重试）经常会在每次重试时自动刷新某些非业务元数据：例如 `X-Request-Id`、`Trace-Id`、请求时间戳、HTTP Header 顺序、或者 JSON 对象里键的排列顺序（`{"a":1,"b":2}` vs `{"b":2,"a":1}`）、小数尾零（`"100.0"` vs `"100.00"`）。
     - 如果傻傻地把原始 HTTP Body 字节流直接拿去做 SHA-256，只要客户端重试时序列化库换了字段顺序或多了个空格，就会把**完全合法的重试**误杀成 `409 Conflict`！
   - **规范化指纹构造四步法**：
     1. 先反序列化为强类型业务请求对象（或校验后的 AST），只挑选影响业务结果的字段集合（排除 trace/timestamp/auth header）；
     2. 对数值和集合做确定性标准化（`Decimal` 归一化精度、无序标签/列表先排序、默认值显式补齐）；
     3. 按键名严格字典序序列化为 Canonical JSON（固定无空白分隔符）；
     4. 计算 SHA-256 与 `idempotency_key` 同行原子落盘。
3. **响应体里给出明确诊断信息**：返回 `409 Conflict` 时附带清晰错误码（如 `idempotency_key_payload_mismatch`），绝不在报错里泄露首次请求的敏感载荷原文（防跨调用信息泄露），只提示调用方“该幂等键已被不同参数占用，请核查 key 生成逻辑”。

- **追问链**：
  1. *追问 1*：如果服务端升级了接口，新增了一个带默认值的新可选字段（如 `timeout_sec = 60`），老客户端重试没传这个字段，新客户端传了，或者滚动升级期间新旧两个版本的服务端算出来的 Canonical Hash 不一样怎么办？
     - *答法*：非常精准的工程边界！解法有两条：(a) 给载荷指纹加上显式版本号前缀（如 `v1:<sha256>`），读取历史记录发现前缀是 `v1` 就按 `v1` 规则计算比对；(b) 新增向后兼容的可选字段时，如果取默认值，在 Canonical 表示里**省略默认值字段（`omitempty`）**，只有用户显式传了非默认值才参与哈希，这样老请求和带默认值的新请求算出的哈希完全一致。
  2. *追问 2*：如果首次请求本身**业务校验失败**（比如参数非法报 `400` 或余额不足报 `422`）没落账，这时候客户端改好参数拿同一个 key 再发，应该报 409 还是允许放行？
     - *答法*：区分两类失败——对于未产生任何副作用、数据库事务已回滚的前置校验错误（400 参数错、401 鉴权错、429 限流），根本不应该占用幂等表槽位，让客户端修好参数或退避后用原 key（或新 key）重试即可；只有进入确定性状态流转或落盘成功的幂等记录才绑定指纹并触发 409 防护。
- **及格线 / 加分 / 红旗**：
  - 及格线：坚决选择 `409 Conflict` 并解释静默返回会掩盖客户端复用 key 的严重 Bug；知道不能直接哈希原始 JSON 字节，而要做字段排序规范化。
  - 加分：讲透“排除 trace/timestamp 等重试噪声 + Decimal/默认值归一化 + Canonical JSON + 版本号前缀 `v1:` 防发版兼容漂移”，并区分 400 前置失败不占幂等槽位。
  - 红旗：主张“静默返回首次结果，这样客户端省心不报错”；或者直接对 HTTP Raw Body 算 MD5/SHA-256 导致重试误报 409。

---

## 4.4 工程实战与场景排错（Q4.17–Q4.19）

**Q4.17【实战·L4·架构】请设计一套虚盘/实盘钱包从 V1 演进到高并发生产级的完整一致性改造方案（覆盖资金冻结 `locked`、行级锁/原子扣减、统一 `quantize`、载荷指纹校验、快照与流水离线对账）。**

> 场景白话：假设你接手了 `QuantAgent` 现在的 V1 虚盘钱包（已有 7 表分离、复式 `TRADE`/`FEE` 流水、`Numeric(24,8)`、唯一键幂等与首次建账 `SAVEPOINT`），现在要把它改造成能扛住高并发实盘/高频策略下单、支持部分成交、绝对不超卖不丢更新的生产级账本系统。请给出一套可落地的分步架构改造方案。

参考思路：
1. **改造一：引入两阶段资金/持仓冻结模型（`available` + `locked`），支持挂单与部分成交**
   - **现状痛点**：V1 只在成交瞬间一次性扣减余额，无法阻止“账户只有 1000 美元，同时挂 5 张 1000 美元限价买单全部通过前置风控，成交时爆仓穿负”，也不支持一笔大单分 3 次部分成交（Partial Fill）和撤单退回。
   - **模型改造**：
     - `cash_balances` 拆分为 `available_balance`（可用）和 `locked_balance`（挂单冻结），恒等约束 `available_balance >= 0 AND locked_balance >= 0`（数据库层直接加 `CHECK` 约束当最后防线！）；`positions` 同样拆分为 `available_qty` 与 `locked_qty`。
     - **完整状态流转**：
       - *下单挂单（`ORDER_LOCK`）*：冻结 `limit_price * order_qty + est_max_fee`（从 `available -> locked`），写一条 `HOLD` 流水；
       - *部分/全部成交（`FILL`）*：按实际成交价与数量从 `locked` 扣减真实成交额与同币种手续费，若实际成交价优于限价，将该笔成交对应的价差多余冻结退回 `available`（写 `TRADE` + `FEE` + `RELEASE_EXCESS` 不可变分录），并按统一 `quantize` 更新 `positions` 的 `quantity` 与 `avg_cost`；
       - *撤单/终态收尾（`ORDER_CANCEL`）*：把该订单剩余未成交的 `locked` 余额原子退回 `available`（写 `UNHOLD` 流水）。
2. **改造二：消灭 `READ COMMITTED` Lost Update 与建账竞态（`ON CONFLICT` + 确定性行锁）**
   - **统一建账+加锁两步范式**：不再仅依赖 `SAVEPOINT` 抓首次建账异常而裸做更新！任何资金/持仓变更进入事务后：
     1. 若目标 `(account_id, currency)` 或 `(account_id, symbol)` 可能不存在，先执行幂等占位 `INSERT INTO cash_balances (...) VALUES (..., 0, 0) ON CONFLICT DO NOTHING`（零 `SubXID` 消耗，不触发 PG `aborted`）；
     2. 把本笔业务涉及的所有现金账户行（如成交币种 `USD` + 跨币种手续费 `HKD`）和持仓行，**严格按 `(account_id, currency/symbol)` 字典序升序执行 `SELECT ... FOR UPDATE`**，彻底锁死并发修改且零死锁风险。
   - **强校验与数据库双保险**：在锁内做余额/可卖量校验并更新，同时利用数据库 `CHECK (available_balance >= 0)` 兜底，哪怕出现未知代码路径漏校验也绝不允许负余额落库。
3. **改造三：统一金融定点 `quantize` 规范与不可变精度契约**
   - 抽出独立的 `Money` / `Quantity` / `Price` 量化工具函数，显式固定 `SCALE = Decimal("0.00000001")`：
     - 持仓 WAC 除法和成交额核算一律显式 `.quantize(SCALE, rounding=ROUND_HALF_EVEN)`；
     - 冻结金额与手续费预估采用保守向上的 `ROUND_UP`（宁可多冻 1 聪不可漏冻）；最大可买数量测算采用 `ROUND_DOWN`（宁可少买不可超买）；
     - 持久化 `positions.cost_basis` 辅助列减少连续加仓除法截断漂移，确保内存 `WalletFacts`（`MappingProxyType`）与 DB 落盘值逐位相等。
4. **改造四：补全四层幂等载荷指纹（`request_payload_hash`）**
   - 在幂等记录表/成交表新增 `request_payload_hash VARCHAR(64) NOT NULL`（针对 `(account_id, order_id, side, symbol, qty, price, fee, fee_currency)` 规范化计算 SHA-256）。
   - 无论无锁快查命中还是唯一约束冲突回读，强制校验 `stored_hash == current_hash`，不匹配一律抛 `409 Conflict`，杜绝同 `idempotency_key` 错传参数静默吃旧单。
5. **改造五：构建“快照 vs 流水”准实时/离线对账闭环（Reconciliation）与 Outbox 联动**
   - **账表自洽对账任务**：定时（如每 5 分钟对活跃账户 + 每日零点全量基于上一日切检查点）执行独立只读查询，按账户和币种聚合 `SUM(wallet_ledger_entries.delta)`，与 `cash_balances.available_balance + locked_balance`（以及 `positions` 历史买卖净量）逐项比对；发现哪怕 `0.00000001` 的偏差立即触发 P0 告警并自动将对应账户切入只读冻结（Fail-Closed）等待人工介入核查。
   - **事件通知升级 Outbox**：把涉及审批联动/外部回执的事件写入同事务 `outbox_events` 表，替代纯内存延迟队列，确保崩溃零丢消息。

- **追问链**：
  1. *追问 1*：如果是极高并发的单一大户/做市商账户（每秒几百笔成交打在同一行 `cash_balances` 上），`SELECT ... FOR UPDATE` 会不会成为吞吐瓶颈？怎么演进？
     - *答法*：如果真到了单账户数百上千 TPS 的热点行瓶颈，有三层演进阶梯：(1) 把单账户的并发变更先经过按 `account_id` 一致性哈希分片的内存队列/单线程 Actor（类似撮合/账务定序器）微批合并（Group Commit），一次 DB 事务批量落 50 笔流水并更新 1 次快照，吞吐立涨 20 倍；(2) 若涉及资金分摊/大池子，采用**子账户分桶（Bucketed Balances）**拆成 16 个槽位分散行锁；(3) 保持锁内零 RPC、事务耗时压在 2ms 内。
  2. *追问 2*：部分成交时如果退还价差多余冻结，怎么保证不会因为舍入问题导致最后一笔成交或撤单后 `locked_balance` 残留 `0.00000001` 永远解冻不出来？
     - *答法*：在 `orders` 表上维护每个订单专属的 `remaining_locked_amount`（下单时精确记下本次实际冻了多少钱）；每次部分成交按比例从订单剩余冻结里扣减，**当订单到达终态（全部成交 `FILLED` 或撤单 `CANCELED`）时，不是按公式重算该退多少，而是把该订单剩余的 `remaining_locked_amount` 全部精确清空退回 `available_balance`**，数学上保证订单结束后冻结残留严格等于 `0`。
- **及格线 / 加分 / 红旗**：
  - 及格线：覆盖题目要求的五大改造点（`available/locked` 冻结、`FOR UPDATE` 消 Lost Update、统一 `quantize`、载荷哈希防 409、快照与流水汇总对账），逻辑闭环无明显漏洞。
  - 加分：拿出 `INSERT ... ON CONFLICT DO NOTHING` + 按字典序 `FOR UPDATE` 消灭建账与死锁、用订单级 `remaining_locked_amount` 解决部分成交终态冻结残余尾差、加数据库 `CHECK >= 0` 硬防线、并给出热点单账户 Group Commit 演进思路。
  - 红旗：冻结模型只记在 Redis 里不落库；或者撤单退钱时用 `order_qty * price - filled_qty * avg_price` 重新估算而不是跟踪每单真实 `remaining_locked_amount`（必留残余冻资）。

---

**Q4.18【排错·L3·架构】PostgreSQL 线上日志频繁报 `InFailedSqlTransaction: current transaction is aborted, commands ignored until end of transaction block`，高发在多笔成交同时触发“同一新账户首次入账”的场景。请给出完整排查链路与修复方案。**

- **故障现象**：高并发回放/成交期间，Python/FastAPI 服务日志大量抛 `psycopg2.errors.InFailedSqlTransaction` / `asyncpg.exceptions.InFailedSQLTransactionError: current transaction is aborted, commands ignored until end of transaction block`，但本地基于 SQLite 的单元与集成测试 100% 全绿。

- **排查链路**：
  - **第 0 步（抓第一现场——不要盯着 `InFailedSqlTransaction` 本身看！）**：
    - `InFailedSqlTransaction` 永远只是**受害者（次生报错）**，真正的凶手是**同一个事务里紧挨在它前面报错的那一条 SQL**！
    - 立刻查 PostgreSQL 服务端日志（开启 `log_min_error_statement = error`，匹配同一个 `pid` / `vxid` 事务号）或应用层堆栈前文，找出触发事务进入 `aborted` 的原始 SQL 报错（通常是 `UniqueViolation: duplicate key value violates unique constraint "uq_cash_balances_account_currency"` 或 `"uq_wallet_account_idempotency"`）。
  - **第 1 层（定位代码层的异常吞咽点）**：
    - 根据原始 SQL 的表名和约束名，定位对应的仓储代码（大概率出现在“首次建账 Get-or-Create”或“幂等唯一键冲突回读”逻辑）。
    - **典型翻车代码形态**：
      ```python
      try:
          session.add(CashBalance(account_id=acct, currency=ccy, balance=0))
          session.flush()  # 并发下这里撞 UniqueViolation，PG 直接把外层事务置 aborted！
      except IntegrityError:
          pass  # 开发者以为吞掉异常就行了，没用 begin_nested() 也没 rollback
      # 下一句立刻炸 InFailedSqlTransaction！
      balance = session.execute(select(CashBalance)...).scalar_one()
      ```
    - 顺带核查是不是把 `session.rollback()` 误写成了整事务回滚，或者框架重试中间件复用了同一个已经污染的 `Session` 对象却没清理事务状态。
  - **第 2 层（解释为什么本地单测全绿、一上 PG 就炸）**：
    - 检查测试配置：单测跑的是 SQLite（内存或本地文件），SQLite 在 `INSERT` 报 `UNIQUE constraint failed` 时仅回滚单条语句，外层事务仍保持活跃，紧接着的 `SELECT` 能顺利执行；而 PostgreSQL 严格中止整块事务，差异在单测里完全被掩盖。
  - **第 3 层（顺藤摸瓜排查伴生并发缺陷）**：
    - 既然发生了“并发首次入账撞唯一键”，立刻检查冲突回读后紧接着的余额更新有没有加 `SELECT ... FOR UPDATE`！如果只是修好了 `aborted` 报错却没加行锁，紧接着就会把“显式报错 500”变成更隐蔽、更可怕的 **Lost Update 静默丢钱**！
  - **止血与根治顺序**：
    1. **首选根治（原生无子事务开销）**：把“首次建账 `try insert + catch`”直接替换为 PostgreSQL 原生语句 `INSERT INTO cash_balances (...) VALUES (...) ON CONFLICT (account_id, currency) DO NOTHING`（完全不触发错误，事务绝不进入 `aborted`，且零 `SubXID` 消耗），紧接着**无条件执行 `SELECT ... FOR UPDATE`** 锁住该行再计算余额。
    2. **ORM 强依赖备选（浅层 `SAVEPOINT`）**：若块内有多条 ORM 关联操作必须作为一个子单元回滚，改用 `with session.begin_nested():` 包裹 `add + flush`（注意在 `except IntegrityError` 之后，依然必须对回读行加 `.with_for_update()`，且禁止在循环里嵌套大量 `begin_nested()` 防 64 SubXID 溢出）。
    3. **测试体系根治**：在 CI 中引入真实 PostgreSQL（如 Testcontainers）跑多线程/多协程并发首次入账压测，彻底消灭“SQLite 掩盖 PG 语义差异”的盲区。

- **及格线 / 加分 / 红旗**：
  - 及格线：立刻指出 `InFailedSqlTransaction` 是次生错误，需要先找同一事务里前一条真正的 SQL 报错（并发首次建账 `UniqueViolation`），并给出 `session.begin_nested()`（`SAVEPOINT`）或 `INSERT ... ON CONFLICT DO NOTHING` 修复方案。
  - 加分：精准解释为什么 SQLite 单测测不出来、主动追查修完 `aborted` 后紧跟的 Lost Update 行锁缺口（给出 `ON CONFLICT DO NOTHING` + `FOR UPDATE` 两步合一）、并点出 PG 日志按 `pid`/`vxid` 追原始错误和 `SubXID` 64 上限。
  - 红旗：抓着触发 `InFailedSqlTransaction` 的那条无辜 `SELECT` 语句死查语法或索引；或者提出“捕获 `InFailedSqlTransaction` 后再忽略继续跑”。

---

**Q4.19【排错·L3·Go后端】单副本 Go 控制面使用嵌入式 SQLite（WAL 模式），在高并发 SSE/长轮询期间，写接口突然大面积报 `database is locked (SQLITE_BUSY)`，同时发现 `-wal` 文件一路飙到几个 GB 降不下来。请给出完整排查树与根治方案。**

- **故障现象**：单副本 Go 控制面平时运行稳定；一旦接入几十上百个前端长轮询/SSE 客户端，写接口大面积开始返回 `database is locked (SQLITE_BUSY)`，监控告警显示数据库目录磁盘空间告急，`controlplane.db-wal` 文件涨到数 GB 且 `checkpoint` 毫无作用。

- **排查链路（双症状联动排查树）**：
  - **第 0 步（先读症状耦合信号——两个异常指向同一类根因群）**：
    - **症状 A（`-wal` 飙到数 GB 下不来）** 100% 说明：**有长时间未关闭的读事务 / 未 `Close()` 的 `*sql.Rows` 把 WAL `read mark` 钉死了**，导致自动 Checkpoint 无法回收日志帧！
    - **症状 B（大面积 `SQLITE_BUSY`）** 说明：**存在写锁争用超过 `busy_timeout`、或 `BEGIN DEFERRED` 读升写直接撞锁、或写事务本身持锁时间过长**（并且被暴涨的 `-wal` 与被动 Checkpoint 进一步放大）。
  - **第 1 层（抓死死钉住 WAL 的长读事务 / 泄漏连接）**：
    - **现场采证命令与指标**：
      1. 打 Go `pprof` Goroutine dump（`GET /debug/pprof/goroutine?debug=2`），grep `database/sql`、`sqlite`、`Rows`、`Tx`、`longPoll`、`SSE`——重点看有没有大量 goroutine 卡在网络等待/channel 阻塞里，同时调用栈上层还开着 `*sql.Tx` 或拿着没关闭的 `*sql.Rows`！
      2. 打印 `db.Stats()`（`OpenConnections`、`InUse`、`WaitCount`、`WaitDuration`）：如果 `InUse` 长期贴着上限且 `WaitCount` 飙升，说明长轮询或慢 HTTP 响应流占着数据库连接不放。
      3. 现场检查 WAL 状态：用维护连接试跑 `PRAGMA wal_checkpoint(PASSIVE);` 看返回三元组 `(busy, log, checkpointed)`——如果 `checkpointed < log` 且 `busy == 1`，铁证如山有活跃老读者卡住了 `read mark`。
    - **常见代码凶手**：
      - 凶手 1：长轮询 Handler 里开启了读事务（或查询出 `*sql.Rows` 后没关闭）就进入 `select { case <-waitCh: ... }` 挂起等 30 秒。
      - 凶手 2：SSE 推送接口把 `defer rows.Close()` 写在函数末尾，边 `rows.Next()` 边向慢网络客户端 `w.Write` + `Flusher.Flush()`，慢客户端卡住几分钟就等于开了几分钟读事务。
      - 凶手 3：某个错误分支提前 `return` 忘了调 `rows.Close()` 或 `tx.Rollback()`。
  - **第 2 层（排查 `SQLITE_BUSY` 的具体锁竞争配置与事务形态）**：
    - 检查 SQLite 连接初始化 PRAGMA 与 Go `database/sql` 连接池参数：
      1. 是否漏配 `PRAGMA busy_timeout = 5000`（注意：在 `database/sql` 里如果用 `db.Exec("PRAGMA busy_timeout=5000")` 只对**当时那 1 条连接生效**，连接池新建的其他连接依然是 `0ms`！必须配在 DSN 参数或驱动 `ConnectHook` 里确保每条物理连接都生效！）；
      2. 写事务是否默认用了 `BEGIN DEFERRED`（先 `SELECT` 后 `UPDATE` 升级写锁直接无视 `busy_timeout` 抛 `SQLITE_BUSY`），未指定 `_txlock=immediate` / `BEGIN IMMEDIATE`；
      3. 是否在持有写事务期间调用了外部 RPC（如 K8s APIServer、Worker TCP 通信）；
      4. Go 写连接池是否没限制 `SetMaxOpenConns(1)` 导致几十个写 goroutine 涌进底层争抢同一把文件锁。
  - **止血与根治顺序**：
    1. **紧急止血（保磁盘不爆）**：立刻对长轮询/SSE 入口做临时限流或重启释放卡死的长读连接（进程重启前/刚恢复无活跃长读时，SQLite 自动或手工执行一次 `PRAGMA wal_checkpoint(TRUNCATE)` 把数 GB `-wal` 物理截断回 0 字节，瞬间释放磁盘）。
    2. **根治架构（对照 `Agent Platform` 生产规范）**：
       - **长轮询/SSE 绝对零 DB 连接驻留**：查完当前增量事件立刻把结果拷贝进内存切片并 `rows.Close()` 归还连接，再挂到内存唤醒通道上等待（加有界 `maxParkedEventWaiters=128` 限流），唤醒后再短查并二次鉴权；
       - **Go 读写双连接池隔离**：写池 `SetMaxOpenConns(1)` + DSN 强制 `_txlock=immediate` + `busy_timeout=5000` + `journal_mode=WAL` + `synchronous=NORMAL`；读池独立 `mode=ro` 多连接，所有 PRAGMA 通过 DSN 或连接建立钩子注入每条连接；
       - **严禁写事务内任何网络 I/O**：所有 K8s/Worker RPC 移出 SQLite 事务外，靠短 CAS + 幂等补偿衔接；
       - **监控补全**：暴露 `-wal` 文件字节数、`db.Stats()` 连接池等待耗时与 `SQLITE_BUSY` 计数告警。

- **及格线 / 加分 / 红旗**：
  - 及格线：抓住 `-wal` 暴涨是因为长读事务/未关 `rows` 阻断 Checkpoint、抓住 `SQLITE_BUSY` 与 `busy_timeout`/写并发/持锁做 I/O 有关，能给出解除长轮询持锁和读写分离连接池方案。
  - 加分：精准点破三大高频暗坑——(1) `db.Exec("PRAGMA ...")` 只对池里单条连接生效的经典 Go 坑；(2) `BEGIN DEFERRED` 读升写直接绕过 `busy_timeout` 报错（必须 `BEGIN IMMEDIATE`）；(3) 用 `pprof` + `db.Stats()` + `PRAGMA wal_checkpoint(PASSIVE)` 三元组 `(busy, log, checkpointed)` 现场定罪，再配 `TRUNCATE` 止血释放磁盘。
  - 红旗：建议“直接 `rm -f controlplane.db-wal` 删掉几个 GB 的 wal 文件腾空间”（**灾难操作！** 没归档进主库的最新提交全在 `-wal` 里，硬删直接永久丢数据和毁库！）；或者以为关掉 WAL 切回 DELETE 模式就能解决并发写锁。

---

## 4.5 开放加餐（Q4.20）

**Q4.20【开放·L5·架构】对于账本或状态机类核心系统，除了常规单元测试，怎么把“并发正确性”验证扎实？如何系统性测出 Lost Update、SAVEPOINT 竞争以及单测用 SQLite 而线上跑 PostgreSQL 带来的行为差异？**

> 场景白话：账本和状态机最尴尬的事就是“单测覆盖率 95%，跑起来全绿，一上生产并发流量就丢钱、卡死、爆 `aborted`”。因为普通串行单测根本触发不了交错调度，而用内存 SQLite 冒充 PostgreSQL 又把行锁、隔离级别和事务中止语义全遮住了。这题考的是把并发正确性从“靠祈祷”变成“可重复、确定性可复现的工程验证体系”。

讨论框架：
1. **第一层：消灭假环境——契约测试必须直跑真实目标数据库引擎（Testcontainers PG + 真实 SQLite WAL）**
   - **铁律**：凡是涉及事务隔离级别、行级锁（`FOR UPDATE`）、唯一约束并发行为、`SAVEPOINT`、`ON CONFLICT` 和 `Numeric` 精度的仓储层测试，**严禁仅用 SQLite 替身代替 PostgreSQL 跑完就宣称通过**！
   - 在本地和 CI 中用轻量 Docker / Testcontainers 拉起与生产同大版本的真实 PostgreSQL 实例（每个测试包用独立 Schema 或 Template DB 毫秒克隆隔离），同时针对控制面 SQLite WAL 也用真实文件模式（而不仅是 `:memory:`，因为 `:memory:` 压根测不出多连接 WAL 文件锁与 `SQLITE_BUSY`！）跑测试。
   - **防脱节的矩阵契约测试**：像前面 `ready_timeout` 事故教训所示，针对有限状态机，写表驱动测试遍历 `(所有状态 × 所有失败原因 × 所有操作)` 笛卡尔积，断言“领域层预检结果 == 真实 SQL CAS 影响行数”，把双轨漂移扼杀在提交前。
2. **第二层：两招把“玄学并发 Bug”变成“100% 必现测试”（确定性并发编排 + 高强度随机压测）**
   - **招式 A：确定性屏障编排（Barrier / Hook 精确卡点）—— 100% 稳定复现 Lost Update 与 `SAVEPOINT` 竞争**。
     - 单靠起 10 个协程瞎跑，在本地快 SSD 上往往因为执行太快根本撞不到同一微秒，测试成了时过时不过的 Flaky Test。
     - 正确做法是在测试中注入两个独立数据库连接（`conn1`、`conn2`），用 `threading.Barrier(2)` / Go `sync.WaitGroup` 或 DB 测试 Hook 在关键语句之间**强制同步对齐**：
       - *必现 Lost Update 测试*：让 `conn1` 和 `conn2` 都在读完余额 `1000` 后停在 Barrier 等对方（若加了 `FOR UPDATE`，`conn2` 根本进不到 Barrier 而会在读阶段阻塞，设置超时即可正面验证锁真的生效了！若漏了 `FOR UPDATE`，两者同时过 Barrier 各自扣款提交，断言立刻抓到“余额 != 1000 - d1 - d2”直接挂红！）；
       - *必现 `SAVEPOINT` 建账竞争测试*：让 `conn1` 插入新账户后停在 `COMMIT` 前，`conn2` 尝试建同一账户并观察其等待 `conn1` 提交后是否正确通过 `ON CONFLICT` / `SAVEPOINT` 安全回读且外层事务不报 `25P02`；
       - *必现两阶段锁与死锁测试*：`conn1` 查 `(USD, HKD)`、`conn2` 反序查 `(HKD, USD)`，验证底层排序逻辑能否彻底消除 `DeadlockDetected`。
   - **招式 B：属性测试与不变量守护（Property-Based / Chaos Fuzzing）**。
     - 构造 N 个并发 Worker（如 20 并发协程 × 500 笔随机动作：入金、不同参数重复 `idempotency_key`、同参数重放、买/卖、跨币种手续费、撤单、并发休眠/恢复），在随机微秒抖动下猛打真实数据库；
     - 跑完后不再逐笔肉眼核对中间过程，而是跑**全局数学不变量断言（Invariant Checker）**：
       1. **账表恒等守恒**：每个账户每个币种 `cash_balances.available + locked == SUM(wallet_ledger_entries.delta)`，零尾差；
       2. **非负红线**：全历史任何时刻无负可用余额、无负冻结余额、无超卖负持仓；
       3. **幂等终态唯一**：相同 `idempotency_key` 无论并发重放多少次，流水表里恰好只有一组分录，且异参重放 100% 收到 `409 Conflict`；
       4. **零泄漏验证**：测试结束检查数据库连接池无泄漏、PG 无残留 `idle in transaction` 连接、SQLite `-wal` 执行 `TRUNCATE` 可完全归零（证明无泄漏长读事务）。
3. **第三层：把“并发安全与恢复验证”延展到故障注入与跨存储边界**
   - **故障注入（Failpoint / Chaos）**：在“创建 K8s Secret 成功之后、写 SQLite 之前”或“DB `commit()` 成功之后、发事件之前”注入模拟崩溃/超时/取消（`ctx.Cancel`），验证补偿函数（`cleanupOMPSecret`）会不会误删已提交记录、Outbox 重启后能不能把未发事件补齐且下游不重复执行。
   - **影子演练与生产级持续对账**：测试覆盖再全也挡不住未来代码演进引入新裂缝，把属性测试里的**不变量对账器直接复用到生产环境**做定时离线对账（Reconciliation），实现“上线前屏障测试拦已知竞态 + 压测不变量扫未知交错 + 上线后持续对账兜底止损”的三层纵深闭环。

- **追问链**：
  1. *追问 1*：在 CI 里用 Barrier 写确定性并发测试，如果加了 `FOR UPDATE` 导致 `conn2` 在 Barrier 前正常阻塞住了，怎么不让测试用例自己死锁超时？
     - *答法*：不要让两个协程同时在 `SELECT` 后等同一个 Barrier，而是利用 PostgreSQL 系统视图 `pg_stat_activity` / `pg_locks` 做**精确状态观测**：让 `conn1` 执行 `SELECT ... FOR UPDATE` 拿锁并停在外部通道 `releaseConn1` 上；另起协程让 `conn2` 发起并发扣款；主测试线程轮询 `pg_locks`（最多 2 秒）确认 `conn2` 确实进入 `granted = false` 的行锁等待态（若没进等待直接提交了，立刻判失败说明漏锁！）；确认阻塞成立后再发信号让 `conn1` 提交，最后断言 `conn2` 顺利接棒完成且最终余额严格等于两次扣减之和。这样既 100% 确定性不 Flaky，又跑得飞快（几十毫秒完成）。
  2. *追问 2*：如果系统要同时支持“高吞吐并发测试”和“CI 跑得快（几分钟内出结果）”，测试怎么分层？
     - *答法*：按执行成本分三层：(1) PR 必跑的快速层（< 60s）：领域逻辑单测 + 状态机笛卡尔积矩阵契约测试 + 基于真实 PG/文件 SQLite 的确定性 `pg_locks`/Barrier 核心竞态回归用例；(2) 合并前/夜间 Nightly 压测层：高并发随机 Fuzzing + 全局不变量对账器 + 故障注入；(3) 生产持续守护层：定时只读对账巡检。
- **及格线 / 加分 / 红旗**：
  - 及格线：指出单测用 SQLite 会掩盖 PG 并发与事务行为差异（必须跑真实 PG/文件 SQLite）、提出多协程并发压测 + 最终余额与流水求和核对的不变量思想。
  - 加分：拿出“基于 `pg_locks` 观测阻塞态的确定性行锁验证（零 Flaky）”解决传统 Barrier 测试死锁难题、提出故障注入测跨存储补偿/Outbox、以及把测试不变量直接复用为生产定时对账器的三层闭环。
  - 红旗：认为“把测试覆盖率刷到 100% + 多写几个 Mock Session 单测就能证明并发安全”；或者以为用 SQLite `:memory:` 起两个 goroutine 就能测出 PostgreSQL 的锁和 WAL 行为。

---

## 4.6 2026 实习一面必考：关系型数据库索引、执行计划与引擎底层

**Q4.21【八股·L2·后端】为什么 MySQL InnoDB 和 PostgreSQL 默认都用 B+ 树做索引，而不用 Hash 表、红黑树或普通 B 树？（从磁盘页/树高 I/O、范围查询、顺序扫描、局部性讲透）**

- **人话版**：数据库索引主体放在磁盘上，最大的性能瓶颈不是内存里的 CPU 比较次数，而是**磁盘随机 I/O 次数**。B+ 树把数据全压到叶子节点、让非叶子节点纯存索引键把单页“扇出”拉到上千，2000 万行数据树高也才 3 层（1–2 次 I/O 就能落袋）；同时叶子节点用双向链表串成有序链，点查、范围查询和 `ORDER BY` 排序一把通吃，这是 Hash 表、红黑树和普通 B 树都做不到的综合最优解。
- **主线（照这条线讲）**：
  1. **第一性原理：磁盘按页读取，索引的核心目标是“压低树高 + 兼顾有序范围扫描”**。磁盘一次随机 I/O 耗时在百微秒到毫秒级，比内存慢 4–5 个数量级，因此存储引擎按固定数据页（InnoDB 默认 **16 KiB**，PostgreSQL 默认 **8 KiB**）批量读写磁盘。谁能在一个磁盘页里塞进最多的分支指针（高扇出），谁的树就越矮、I/O 次数就越少。
  2. **为什么不用 Hash 表？** Hash 索引等值点查确实是 $O(1)$，但哈希打散后**彻底丧失了有序性**——无法支持范围查询（`BETWEEN`、`>`、`<`）、前缀模糊（`LIKE 'abc%'`）、`ORDER BY` 排序和联合索引最左前缀；此外数据倾斜/海量哈希冲突时链表退化严重。因此业务表不会拿它当默认索引（InnoDB 仅在内存里自动维护 Adaptive Hash Index 给高频热点页做辅助加速）。
  3. **为什么不用红黑树 / AVL（平衡二叉树）？** 二叉树每个节点最多只有 2 个子节点（扇出太小），存 1,000 万行数据树高高达 $\log_2(10^7) \approx 24$ 层，最坏需要 24 次磁盘随机 I/O，根本扛不住。对比之下，InnoDB 一个 16 KiB 非叶子页里，一个 `BIGINT` 主键（8 B）加子页指针（6 B）才 14 B，一页能存约 **1,170 个分支指针**；假设每叶子页存 16 条 1 KiB 数据行，**仅仅 3 层 B+ 树就能装下 $1170 \times 1170 \times 16 \approx 2,190$ 万行数据**！由于根页和二层目录页常驻内存 Buffer Pool，一次点查往往只需 **0–1 次物理磁盘 I/O**。
  4. **为什么不用普通 B 树（B-Tree），而要升级成 B+ 树？**
     - **更高扇出、更矮树高**：普通 B 树的每个非叶子节点既存键又存整行数据（或数据指针），严重挤占单页容量，导致扇出暴跌、树高上升、I/O 变多；B+ 树非叶子节点**不存数据行**，把全部空间让给索引键，单页扇出最大化。
     - **范围查询与顺序扫描碾压**：普通 B 树做 `WHERE id BETWEEN 100 AND 500` 必须做中序遍历，在父子节点之间反复上下跳页，局部性极差；B+ 树把所有叶子节点用**双向链表**顺序串联，找到起点 `100` 后直接沿叶子链表一路向右顺序扫页即可，吃满磁盘顺序预读和 CPU 缓存局部性。
     - **查询性能稳定**：B 树命中高层节点快、命中底层慢，延迟波动大；B+ 树每次查询都走到叶子层，I/O 次数稳定可控。
- **补充弹药（追问再掏）**：
  - **PostgreSQL 索引类型写着 `BTREE`，它其实是 B 树还是 B+ 树？** 这是一面极易踩的术语坑——PG 文档和 DDL 里叫 `B-Tree`，但底层实现（`nbtree`）实际是基于 **Lehman-Yao 算法的高扇出 B+ 树变体**：真正指向堆表元组（`ctid`）的指针都在叶子层，叶子页之间同样用左右兄弟指针相连，且每页额外存一个 **High Key（当前页最大键值）**，允许并发分裂时读者无锁向右滑行定位，并发度比传统锁耦合（Lock Coupling）更高。
  - **项目真实锚点**：`QuantAgent` 的 HITL 审批列表采用 `(order_col, approval_id)` 复合索引实现 Keyset 游标分页，本质上就是吃透了 B+ 树叶子双向链表“定位起点后纯向右顺序扫 20 条”的物理特性，彻底绕开 `OFFSET` 翻页扫描并丢弃前面几十万行的开销。
  - **什么时候反过来不用 B+ 树？** 全文检索/JSONB 多值数组包含查询用 **GIN（倒排索引）**；地理空间/范围重叠用 **GiST**；超大规模纯时序追加日志表（几十亿行按时间严格物理有序）用 PG 的 **BRIN（块范围索引）**，几百 KB 就能索引几十 GB 的时序表。
- **及格线 / 加分 / 红旗**：
  - 及格线：从磁盘页 I/O 出发，对比淘汰 Hash（不支持范围/排序）、红黑树（树太高 I/O 太多）、普通 B 树（非叶存数据挤占扇出、范围查询需回溯），讲清 B+ 树矮胖+叶子双向链表优势。
  - 加分：手算出 16 KiB 页 3 层 B+ 树装 2,000 万行的数量级、指出 PG 的 `BTREE` 底层实际是 Lehman-Yao B+ 树变体（带 High Key 提升并发），以及知道 GIN/BRIN 等专用索引边界。
  - 红旗：说“红黑树查找时间复杂度比 B+ 树差”（两者内存比较次数同为 $O(\log N)$，核心差在磁盘页扇出与 I/O 次数）；或者说“B+ 树是因为查找比 Hash 快才当默认索引”。

---

**Q4.22【八股·L2·后端】什么是聚簇索引（Clustered Index）与非聚簇索引？回表、覆盖索引和索引下推（ICP）各自是怎么提升查询性能的？**

- **人话版**：聚簇索引是“索引和完整数据行长在一起”，非聚簇索引是“书末尾的目录，只告诉你页码，要看正文还得翻回去”——这个翻回去的动作就是**回表**。覆盖索引就是“目录里已经把你要的答案全印齐了，压根不用回表”；索引下推（ICP）则是“翻回正文前，先在目录里顺手把不符合其他条件的条目划掉”，把无用回表砍到最少。
- **主线（照这条线讲）**：
  1. **聚簇索引 vs 非聚簇索引（注意区分 MySQL InnoDB 与 PostgreSQL）**：
     - **MySQL InnoDB（索引组织表 IOT）**：**聚簇索引就是表本身**，叶子节点直接存放完整的行记录，一张表有且仅有一棵（优先用主键；无主键选第一个非空唯一索引；再没有由引擎生成隐藏 6 B `row_id`）。其他所有二级索引都是**非聚簇索引**，叶子节点只存 `索引列 + 主键 ID`（存逻辑主键而不是物理页地址，是为了避免数据页分裂搬家时被迫级联修改全部二级索引！）。
     - **PostgreSQL（堆表 Heap Table）**：**默认所有索引（含主键）都是非聚簇索引**！完整行存在无序的堆表里，索引叶子统一存指向堆表物理位置的 **`ctid`（块号, 行偏移）**。PG 的 `CLUSTER` 命令只是一次性重排物理页，后续插入并不自动维护聚簇顺序。
  2. **回表（Bookmark Lookup）为什么昂贵**：在 InnoDB 中用二级索引查 `SELECT * FROM orders WHERE user_id = 42`，先在 `idx_user` 找到 500 个主键 ID，再拿着这 500 个散乱的主键回聚簇索引查 500 次完整行（PG 则是拿 `ctid` 回堆表取元组并验证 MVCC 可见性）。每次回表都极易变成一次离散随机 I/O，一旦需要回表的行数占比过高，优化器干脆放弃索引退回全表扫描。
  3. **覆盖索引（Covering Index）——直接把回表变成 0**：
     - 如果查询涉及的全部列（`SELECT`、`WHERE`、`ORDER BY`、`GROUP BY`）都已经被某棵二级索引完整包含，引擎直接从二级索引叶子节点拼出结果返回，**完全跳过回表**。
     - MySQL `EXPLAIN` 的 `Extra` 出现 **`Using index`** 即命中覆盖索引；PostgreSQL 则显示 **`Index Only Scan`**——但 PG 有一个极重要的专属细节：**PG 索引里不存 `xmin`/`xmax` 事务可见性信息**，必须查每张表伴随的 **Visibility Map（VM）** 确认该堆页全员可见才能跳过回堆；如果 `AUTOVACUUM` 没及时更新 VM，PG 依然要回堆表验可见性（`EXPLAIN ANALYZE` 里看 `Heap Fetches` 是否很大）。
  4. **索引下推（ICP, Index Condition Pushdown）——大幅减少无效回表**：
     - 针对联合索引 `(a, b)` 执行 `WHERE a = 1 AND b LIKE '%foo'`：
       - **无 ICP 时**：存储引擎只用 `a = 1` 定位出 10,000 条记录，把这 10,000 条**全部回表**读出整行交给 Server 层，Server 层再判断 `b LIKE '%foo'` 筛掉 9,950 条，白白浪费 9,950 次随机 I/O。
       - **开启 ICP（MySQL 5.6+ 默认开启）**：Server 层把 `b LIKE '%foo'` 这条涉及索引列的过滤条件下推给存储引擎；引擎在扫二级索引叶子节点时顺手先过滤 `b`，只对剩下的 50 条做回表（`EXPLAIN` 显示 **`Using index condition`**）。
- **补充弹药（追问再掏）**：
  - **为什么 InnoDB 主键强烈推荐自增 `BIGINT` / 趋势递增 ID（如雪花 ID / UUIDv7），尽量别用随机 UUIDv4？** 两个致命原因：① 聚簇索引按主键物理有序存放，随机 UUID 往 B+ 树中间乱插会频繁触发**页分裂（Page Split）**，导致页填充率跌到 50% 左右、写放大和磁盘碎片暴涨；② InnoDB 的**每一棵二级索引的叶子节点都要冗余存一份主键值**，36 B 的字符 UUID（甚至 16 B 二进制）会让所有二级索引体积膨胀数倍，显著拉低 Buffer Pool 缓存命中率！
  - **PG 11+ 的 `INCLUDE` 覆盖列设计**：如果想在 PG 里用 `Index Only Scan` 覆盖一个辅助展示列 `status`，又不想把它放进 B+ 树排序键增大非叶节点体积，可以用 `CREATE INDEX idx_u ON t(user_id) INCLUDE (status)`，只把 `status` 附在叶子层（InnoDB 无此语法，只能拼进联合索引尾部）。
  - **项目真实锚点**：`QuantAgent` 的审批列表既要分页展示又要附带最新决策记录，先靠 `(order_col, approval_id)` 复合索引精准定位单页主表记录、再拿 `latest_decision_record_id` 批查 `IN` 消除 N+1，避免无脑 `SELECT *` 跨大表回表与乱序扫描。
- **及格线 / 加分 / 红旗**：
  - 及格线：讲清 InnoDB 聚簇索引存完整行、二级索引存主键 ID 需要回表，以及覆盖索引（消灭回表）和 ICP（先在索引层过滤再回表）的核心提速原理。
  - 加分：点出 PostgreSQL 是堆表+`ctid` 无自动聚簇索引、PG `Index Only Scan` 依赖 Visibility Map（`Heap Fetches`）的底层差异，以及随机 UUIDv4 作 InnoDB 主键引发页分裂和二级索引膨胀的双重代价。
  - 红旗：认为“一张表可以建多个聚簇索引”；或者以为覆盖索引就是“给 `WHERE` 里的每个字段各自单独建一个单列索引”。

---

**Q4.23【八股·L2·后端】联合索引的最左前缀原则底层原理是什么？实际写 SQL 时哪 7 类常见写法会导致索引失效？**

- **人话版**：联合索引 `(a, b, c)` 就像电话簿先按“姓 `a`”排、同姓里再按“名 `b`”排、同名里再按“手机号 `c`”排——你跳过姓直接找名叫“伟”的人，电话簿压根没法二分查找；你找“姓张且名字大于 M”的人，在名字大于 M 的那一大段里手机号也是乱的，只能用上 `a` 和 `b`。实际写 SQL 时最常踩的 7 类索引失效坑，本质要么是破坏了排序键的原值映射，要么是命中比例太高被优化器主动抛弃。
- **主线（照这条线讲）**：
  1. **最左前缀原则的物理排序本质**：联合索引 `(a, b, c)` 的 B+ 树按键元组 `(a, b, c)` 字典序组织——全局只有 `a` 有序；仅在 `a` 取定同一个值时 `b` 才有序；仅在 `(a, b)` 都定值时 `c` 才有序。
     - **能走索引**：`a = 1`、`a = 1 AND b = 2`、`b = 2 AND a = 1`（查询优化器会自动重排 `AND` 顺序，别被顺序骗了！）、`a = 1 AND b = 2 AND c = 3`。
     - **范围截断**：`a = 1 AND b > 10 AND c = 3` 中，`a`、`b` 能走 B+ 树范围定位，但 `b > 10` 跨越多个不同 `b` 值，下面对应的 `c` 全局无序，因此 **`c` 无法用于索引定位**（不过 MySQL 仍可通过 ICP 在索引页内顺手过滤 `c = 3`）。注意 `b >= 10` 在边界点 `b = 10` 和 `b IN (10, 20)` 在离散等值点上，优化器可以把 `c` 也纳进定位范围！
  2. **生产 SQL 中最高频的 7 类索引失效场景**：
     1. **违反最左前缀**：跳过首列 `a` 直接查 `WHERE b = 2`（注：MySQL 8.0 在首列 `a` 区分度极低如只有男女 2 个枚举值时，可能触发 `Index Skip Scan` 自动改写，但绝大多数业务场景仍会失效）。
     2. **对索引列做函数调用或算术运算**：如 `WHERE YEAR(created_at) = 2026`、`WHERE price * 2 > 100`。索引树存的是原始列值，套函数后无法映射到原树有序区间。**改法**：把计算移到常量右侧（`created_at >= '2026-01-01' AND created_at < '2027-01-01'`、`price > 50`），或建函数/表达式索引。
     3. **隐式类型转换或字符集/排序规则不一致**：最经典的坑是 `order_no` 列为 `VARCHAR` 却写 `WHERE order_no = 10001`（漏加引号），MySQL 会按数字比较把字符串列隐式转成浮点（等价 `CAST(order_no AS DOUBLE) = 10001`），直接废掉索引！（反过来整型列传 `'10001'` 则是把常量转整型，索引仍有效）。多表 `JOIN` 时两张表连接列一个是 `utf8mb4_0900_ai_ci`、一个是 `utf8mb4_general_ci` 也会触发隐式转换导致被驱动表索引失效。
     4. **左模糊或全模糊匹配**：`LIKE '%abc'` 或 `LIKE '%abc%'` 开头不确定，无法定位 B+ 树起点（只有右模糊 `LIKE 'abc%'` 可以走范围索引；需要任意子串模糊匹配应上 PG `pg_trgm` GIN 索引或全文检索）。
     5. **`OR` 连接了未建索引的列**：`WHERE a = 1 OR d = 2`（`d` 无索引），因为查 `d = 2` 注定全表扫，优化器干脆整条走全表扫描；若两侧都有索引才可能走 `Index Merge`（或改写为 `UNION ALL`）。
     6. **优化器基于成本（CBO）主动放弃索引（高命中率 / 否定条件）**：用 `!=`、`<>`、`NOT IN`、`IS NOT NULL`、或者查一个命中全表 30%+ 行数的常见状态（如 `status = 'ACTIVE'`）——**语法上并非绝对不能走索引**，而是 CBO 算出海量随机回表的 I/O 代价远超顺序全表扫描，主动切回了 `Seq Scan` / `ALL`。
     7. **`ORDER BY` 顺序/方向错配或跨两棵索引**：如联合索引 `(a, b)` 却查 `ORDER BY b, a`，或旧版 MySQL 混排 `ORDER BY a ASC, b DESC` 无法顺着单向叶子链扫，触发昂贵的 `Using filesort`（MySQL 8.0+ / PG 均支持建降序索引 `CREATE INDEX ... (a ASC, b DESC)` 解决）。
- **补充弹药（追问再掏）**：
  - **高区分度列一定要放联合索引最前面吗？——经典反套路追问！** 答案是**不一定，要结合查询模式按 ESR 原则权衡**：
    - 如果高频 SQL 是 `WHERE tenant_id = ? AND created_at >= ? ORDER BY created_at DESC`，即使 `tenant_id` 只有 50 个值、区分度远低于 `created_at`，依然必须把 **`tenant_id`（等值列 E）放前面、`created_at`（排序/范围列 S/R）放后面**！如果反过来把高区分度的 `created_at` 放前面，范围查询后后面的 `tenant_id` 就无法定位了。只有在多个列都是**纯等值条件**且单独查询频率相当时，才把区分度高、单列查询多的列放最左。
  - **项目真实锚点**：`QuantAgent` 的钱包流水和审批列表建联合索引时，严格按 `(account_id, created_at DESC, id DESC)` 排布——先用等值 `account_id` 锁到单个账户，紧跟有序时间与主键做 Keyset 游标分页，既吃满最左前缀又彻底消灭 `filesort`。
  - **`IS NULL` 会导致索引失效吗？** 常见八股误区！InnoDB 和 PG 的 B+ 树**都会把 `NULL` 存进索引**（InnoDB 放最左端），查 `WHERE col IS NULL` 如果 `NULL` 行数很少，完全能高效走 `ref` 索引！真正容易不走索引的是命中率极高的 `IS NOT NULL`。
- **及格线 / 加分 / 红旗**：
  - 及格线：讲清联合索引按 `(a, b, c)` 字典序排列的原理，说出 5–7 类典型失效写法（违背最左前缀、列函数运算、隐式类型转换、左 `%` 模糊、`OR` 无索引列、高命中率 CBO 放弃、`ORDER BY` 错配）。
  - 加分：分清“语法破坏有序性”与“CBO 算完回表成本主动放弃”的本质区别、破除“高区分度必放最左”和“`IS NULL` 必失效”两大误区，并指出 `WHERE b = 2 AND a = 1` 会被优化器自动重排。
  - 红旗：背错成“`WHERE b = 2 AND a = 1` 因为书写顺序不对所以索引失效”；或认为 `!=` / `IS NULL` 在语法上永远不可能走索引。

---

**Q4.24【原理·L3·后端】简历写了 PostgreSQL，大厂一面必问对比：PostgreSQL 的 MVCC（堆表 `ctid` + 元组 `xmin`/`xmax` + HOT 更新 + `VACUUM` 膨胀）和 MySQL InnoDB 的 MVCC（聚簇索引 + Undo Log 版本链 + ReadView + Next-Key Lock）底层核心差异是什么？**

- **人话版**：MySQL InnoDB 是“原地改主表，把旧版挪进旁边的 Undo Log 抽屉串成链，靠 ReadView 回溯旧版、靠 Next-Key Lock 锁间隙防幻读”；PostgreSQL 压根没有 Undo Log，每次更新直接把新旧版本**都平铺在堆表里**，靠每行自带的 `xmin`/`xmax` 出生死亡证判可见性——换来的是**瞬间回滚、无间隙锁死锁**，代价则是**非聚簇索引写放大（靠 HOT 抢救）和死元组撑爆表（必须靠 `AUTOVACUUM` 擦屁股）**。
- **主线（照这条线讲）**：
  1. **多版本存储模型（一切差异的源头）**：
     - **MySQL InnoDB**：聚簇索引原地只存**最新版本**；每次 `UPDATE` 覆写原位置，把旧值写进独立回滚段 **Undo Log**，通过隐藏列 `DB_TRX_ID` 和 `DB_ROLL_PTR` 串成历史版本链。优点是主表始终紧凑不膨胀；缺点是长事务回滚要逐条重放 Undo 很慢，且老版本回溯链太长会拖慢并发读。
     - **PostgreSQL**：**无独立 Undo Log**，所有新旧版本元组（Tuple）平等存在同一个堆表（Heap）物理页里，每条元组头部记录 `xmin`（创建事务号）、`xmax`（删除/更新事务号）和物理地址 `ctid`（页号, 偏移）。`UPDATE` 底层就是“给旧元组打上 `xmax` + 插入一条带新 `xmin` 的新元组”。优点是回滚几乎 O(1) 瞬间完成（只在 CLOG 把该事务标 `Aborted` 即可）；代价是旧元组赖在堆表里占空间。
  2. **并发控制与防幻读机制（Next-Key Lock vs Snapshot Isolation / SSI）**：
     - **InnoDB**：快照读靠 **ReadView** 对照版本链可见性；但在 `REPEATABLE READ` 下，**当前读**（`UPDATE`/`DELETE`/`SELECT ... FOR UPDATE`）必须读最新已提交行，为了防幻读引入了 **Next-Key Lock（记录锁 + 间隙锁 Gap Lock）**，副作用是高并发插入极易撞出令人头疼的间隙锁死锁，且应用层“快照读 → 算余额 → UPDATE”仍会静默发生 Lost Update。
     - **PostgreSQL**：快照读对照事务 Snapshot + CLOG（以及元组头 **Hint Bits** 缓存提交状态免反复查 CLOG）；**没有 Gap Lock**！PG 的 `REPEATABLE READ` 实现为严格 Snapshot Isolation，天生防幻读且遇到并发改同一行直接按 First-Committer-Wins 抛 `40001` 拦住 Lost Update；`SERIALIZABLE` 则靠 **SSI（可串行化快照隔离）**追踪 `SIREAD` 读写依赖环，不阻塞读写只在成环时中止冲突事务。
  3. **更新写放大与 PG 专属救星——HOT（Heap-Only Tuple）优化**：
     - **PG 的致命软肋**：因为 PG 所有索引都直接存堆表物理位置 `ctid`，按理说每做一次 `UPDATE` 生成新元组（新 `ctid`），哪怕改的不是索引列，也得把**整张表的所有索引全部插一遍新指针**，引发惨烈的写放大！
     - **HOT 怎么救场**：当同时满足两个条件——① 本次更新**没动任何被索引的列**；② 新元组能塞进**旧元组所在的同一个 8 KiB 堆页的空闲空间**——PG 就不更新任何索引，只让旧元组的 `ctid` 指向页内新元组形成 HOT 链，查索引仍落到旧槽再页内跳一步拿到新版本，并支持轻量页内修剪（HOT Pruning）。工程上常把高频更新表的 **`fillfactor` 从 100 调低到 70–80**，刻意给每页留出空位吃满 HOT 红利！
     - **InnoDB 对比**：二级索引存逻辑主键 ID，更新非索引列不碰任何二级索引，天然免疫地址漂移写放大。
  4. **垃圾回收机制（`VACUUM` 表膨胀 & XID 回绕 vs Undo Purge）**：
     - **PostgreSQL**：过期死元组（Dead Tuples）不会自动消失，必须依赖后台 **`AUTOVACUUM`** 扫描回收空闲槽位（注意普通 `VACUUM` 只标记空间可复用而不归还操作系统磁盘，只有锁全表的 `VACUUM FULL` 或第三方 `pg_repack` 才缩物理文件）。更要命的是：PG 事务号 `XID` 只有 32 位（有效空间约 20 亿），`AUTOVACUUM` 还肩负把老元组冻结（**Freeze**）防 **Transaction ID Wraparound（事务号回绕停服）** 的重任。一旦线上挂着一个 `idle in transaction` 长事务，全局最老活跃 XID 被钉死，高频更新表就会迅速**表膨胀（Bloat）**，索引和扫描性能断崖崩塌！
     - **InnoDB**：后台 Purge 线程独立清理无人引用的 Undo Log；同样怕长事务（会导致 Undo 表空间暴涨、历史链拉长），但不会把业务主表本身撑膨胀。
- **补充弹药（追问再掏）**：
  - **项目真实锚点**：对照 `QuantAgent` 落到 PG 的表结构设计，这套原理直接对应两条调优动作——① `cash_balances` 和 `positions` 属于“按主键锁行、高频原地更新非索引数值列”的典型热点表，天然吃 **HOT 更新**（配合适当调低 `fillfactor=80` + 严格监控死元组比例）；② `wallet_ledger_entries` 和审批 4 张历史表全是只追加（Append-Only），几乎零更新膨胀，重点只盯 `AUTOVACUUM` 的 Freeze 进度，并给数据库全局配上 `idle_in_transaction_session_timeout` 斩杀异常泄漏事务。
  - **追问：PG 既然没有 Undo Log，那崩溃恢复靠什么？** 靠 **WAL（Write-Ahead Logging）**！任何数据页和 CLOG 修改前先顺序落盘 WAL（含全页写 Full-Page Writes 防掉电半页撕裂），重启后重放 WAL 即可把已提交事务重做；未提交的事务在 CLOG 里压根没标 Committed，重启后对所有读者天然不可见，连 Undo 回滚都不需要做！
- **及格线 / 加分 / 红旗**：
  - 及格线：对比出多版本存放位置（PG 堆表 `xmin`/`xmax` 共存 vs InnoDB 聚簇索引+Undo 链）、PG 依赖 `VACUUM` 清理死元组与表膨胀风险，以及 InnoDB 靠 ReadView + Next-Key Lock。
  - 加分：讲透 PG 因 `ctid` 物理指针引发的索引写放大及 **HOT 更新 + `fillfactor`** 优化、点出 Hint Bits、32-bit XID 回绕冻结，以及 PG RR 无间隙锁却能凭 `40001` 挡 Lost Update 的语义差异。
  - 红旗：把 InnoDB 的 Undo Log / Next-Key Lock 套在 PostgreSQL 头上；或者以为 `VACUUM` 执行完就能立刻释放操作系统磁盘空间（普通 `VACUUM` 不缩文件，需 `VACUUM FULL` 或 `pg_repack`）。

---

**Q4.25【八股·L2·后端】MySQL InnoDB 的 Redo Log、Undo Log 和 Binlog 各自干什么？为什么需要“两阶段提交（2PC）”保证崩溃恢复和主从一致？**

- **人话版**：Undo Log 管回滚和 MVCC 读旧版（保原子性）；Redo Log 管把内存脏页修改先顺序落盘防断电丢数（保持久性）；Binlog 是 MySQL Server 层的逻辑流水，管主从复制和按时间点恢复。因为 Redo Log 和 Binlog 分属引擎层和 Server 层两个独立文件，不做两阶段提交（2PC）的话，在写完一个、还没写另一个的瞬间宕机，就会撞出“主库有、从库无”或者“从库有、主库无”的账目分裂事故。
- **主线（照这条线讲）**：
  1. **三大日志的核心职责与层级边界**：
     - **Undo Log（回滚日志，InnoDB 引擎层，逻辑日志）**：记录事务修改的逆操作（`INSERT` 记 `DELETE`，`UPDATE` 记旧值）。负责两件事：① 事务失败时回滚保证 **Atomicity（原子性）**；② 串联历史版本链支撑 **MVCC 快照读**。注意对 Undo 页本身的修改也会记入 Redo Log 保持久。
     - **Redo Log（重做日志，InnoDB 引擎层，物理逻辑页级日志，固定大小循环写）**：记录“某表空间某数据页某偏移量改成了什么字节”。践行 **WAL（Write-Ahead Logging）**——事务提交时无需把分散在内存 Buffer Pool 里的 16 KiB 随机脏页立刻刷回磁盘，只需把极小的 Redo 记录**顺序追加落盘**即可返回成功，大幅拉高写吞吐同时确保宕机后能重放恢复，保证 **Durability（持久性 / Crash-Safe）**。
     - **Binlog（归档日志，MySQL Server 层，所有引擎通用，只追加归档写）**：记录表结构的 DDL 和行数据逻辑变更（格式有 `STATEMENT` / `ROW` / `MIXED`，生产一律用 **`ROW`** 避免 `NOW()`/`UUID()` 等不确定函数导致主从漂移）。用于 **主从复制** 和 **基于全量备份 + Binlog 的 PITR（按时间点恢复）**。
  2. **反证法：为什么没有两阶段提交（2PC）必出主从不一致？**
     - 假设事务把余额从 100 改成 80：
       - **先写 Redo Log，后写 Binlog（中间宕机）**：主库重启后 InnoDB 扫到 Redo Log，把主库恢复成了 **80**；但 Binlog 没来得及写，从库压根同步不到这条变更，从库依然是 **100**（或者以后拿 Binlog 恢复新备库也是 100）→ **主库 80、从库 100，裂了！**
       - **先写 Binlog，后写 Redo Log（中间宕机）**：Binlog 已经落盘并同步给了从库，从库变成了 **80**；但主库重启后 InnoDB 没找到 Redo Log，判定事务未提交，主库回滚成 **100** → **主库 100、从库 80，又裂了！**
  3. **MySQL 内部 XA 两阶段提交（2PC）流程与崩溃恢复判据**：
     - **Stage 1（Prepare）**：InnoDB 修改内存脏页，将带统一事务 ID（`XID`）的 Redo Log 刷盘，并将该事务状态置为 **`PREPARE`**。
     - **Stage 2（Write Binlog）**：Server 层把带同一个 `XID` 的 Binlog 写入并刷盘。
     - **Stage 3（Commit）**：InnoDB 在 Redo Log 里写入该事务的 **`COMMIT`** 标记，事务提交完成。
     - **崩溃恢复铁律**：重启扫描 Redo Log——① 看到已 **`COMMIT`**，直接重放；② 看到停在 **`PREPARE`**，拿它的 `XID` 去查 Binlog：**只要 Binlog 里完整存在该 `XID`（含尾部校验），就自动补提交；如果 Binlog 里不存在或不完整，就用 Undo Log 自动回滚！** 由此以 Binlog 完整落盘为唯一原子分界线，100% 锁死主从与崩溃恢复一致。
  4. **生产持久性配置（“双 1”）与 Group Commit（组提交）优化**：
     - 金融/账本强一致必配 **`innodb_flush_log_at_trx_commit = 1`**（每次提交 Redo `fsync`）和 **`sync_binlog = 1`**（每次提交 Binlog `fsync`）。
     - 如果每个并发事务各做 2 次 `fsync`，磁盘 IOPS 会瞬间被拖垮；MySQL 通过 **Binlog Group Commit（Flush / Sync / Commit 三阶段队列）** 将同一微秒内到达的多个并发提交打包成一组，合并成**一次磁盘 `fsync`** 批量刷盘，在严守双 1 零丢数据的同时把并发 TPS 抬高一个数量级。
- **补充弹药（追问再掏）**：
  - **横向对比 PostgreSQL 与 SQLite WAL（简历亮点联动）**：为什么 PostgreSQL 不需要这种 Redo + Binlog 两阶段提交？因为 PG 的 **WAL 既是崩溃恢复日志，又直接用于物理流复制**（单一真源日志，不存在跨层双写撕裂；逻辑复制也是从同一条 WAL 解码出来的）。类似地，`Agent Platform` 单副本控制面跑在 SQLite WAL 模式下，只需要在 `synchronous=NORMAL`（仅 Checkpoint 时 `fsync`，高性能但 OS 断电可能丢极少量最新提交）和 `FULL`（每次提交 `fsync`）之间按业务持久性需求做单点权衡。
  - **小细节加分项**：在 2PC 的 Stage 3（写 Redo `COMMIT` 标记）时，其实并不需要强制再做一次同步 `fsync`！因为只要 Stage 2 的 Binlog 已经完整 `fsync` 落盘，即使 Stage 3 标记没来得及刷盘就断电，重启时看到 `PREPARE + 完整 Binlog` 依然会自动提交，省掉了一半 `fsync` 次数！
- **及格线 / 加分 / 红旗**：
  - 及格线：说清三种日志各自作用和层级，用反证法讲明白单阶段先写谁都会主从不一致，并准确描述 `Prepare -> Binlog -> Commit` 流程及重启按 Binlog 完整性裁决 `PREPARE` 的规则。
  - 加分：讲出“双 1”参数、Binlog Group Commit 合并 `fsync`、Stage 3 可免额外 `fsync` 的原因，以及横向对比 PostgreSQL 单 WAL 无内部 2PC 负担。
  - 红旗：把 Redo Log 和 Undo Log 搞反；或者说“两阶段提交是为了解决主库和从库之间的网络分布式事务”（错！这里的 2PC 是主库单机内部 InnoDB 引擎与 Server 层之间的日志一致性协议，主从复制默认是异步/半同步的）。

---

**Q4.26【实战·L3·后端】线上有一条慢查询跑了 3 秒，如何用 `EXPLAIN` / `EXPLAIN ANALYZE` 一步步看懂执行计划（Seq Scan vs Index Scan / type / key / rows / Extra / Buffers）并做索引与 SQL 调优？**

> 场景白话：面试官扔给你一条跑了 3 秒的线上慢查询（比如查某用户近三个月的审批/交易分页列表，或者多表关联统计），问你拿到 SQL 后怎么不靠猜、按标准排障步骤看懂执行计划并把它压回 20 毫秒以内。这题考的是把八股里的索引和引擎原理，落地成真正能上生产动刀的排障手艺。

- **人话版**：看执行计划千万别只背名词，按三步抓凶手：**先跑带真实统计的 `EXPLAIN ANALYZE`（PG 必加 `BUFFERS`）看耗时和读页数真正花在哪；再盯死扫描方式、索引命中长度、估行偏差和排序/临时表五个信号；最后按“改写 SQL 救索引 → 按 ESR 建联合/覆盖索引 → 治深分页和统计信息”顺序精准下刀**，全程避开高峰锁表红线。
- **主线（照这条线讲）**：
  1. **第一步：先拿真实执行剖面，绝不盲信静态 `EXPLAIN` 估行**
     - 普通 `EXPLAIN` 只走优化器静态估算，线上统计信息一旦过期，估出来 100 行实际可能扫了 100 万行。
     - PostgreSQL 优先跑 **`EXPLAIN (ANALYZE, BUFFERS)`**，MySQL 8.0+ 跑 **`EXPLAIN ANALYZE`**（注意：涉及 `UPDATE`/`DELETE` 或测试调优时务必套在 `BEGIN; ... ROLLBACK;` 里，且避免业务高峰直接打生产大表）。重点先抓顶层和每个算子的 **`Actual Time`**、**`Actual Rows × Loops`** 和 **`Buffers: shared hit / read`**（立刻分清是 CPU 排序慢，还是海量物理磁盘页读 `shared read` 拖垮的）。
  2. **第二步：30 秒盯死 5 个核心信号字段定位根因**
     - **信号 1（扫描方式：MySQL `type` / PG Scan Node）**：MySQL 生产查询至少应落在 `const`/`eq_ref`/`ref`/`range`；见 **`ALL`**（全表扫描）或 **`index`**（全索引扫描）直接标红。PG 重点看是否退化成 **`Seq Scan`**，如果走 **`Index Only Scan`** 还要扫一眼 `Heap Fetches`——数值很大说明表太久没 `VACUUM` 更新 Visibility Map，名义上只扫索引实际全回堆表了！
     - **信号 2（索引真用上了几列：MySQL `key` & `key_len` / PG `Index Cond` vs `Filter`）**：MySQL 别只看 `key` 非空，要用 **`key_len`** 算清联合索引到底用到了前几列（是不是在范围列或隐式转换处半路断了）。PG 盯死 **`Index Cond`**（真走 B+ 树定位）与 **`Filter`**（扫出来再逐行扔掉）——看到 `Rows Removed by Filter: 480000` 就是典型的漏列或条件失效。
     - **信号 3（预估 vs 实际行数暴差：`rows` vs `Actual Rows`）**：如果估算和实际差了 2–3 个数量级，优化器极易选错连接算法（比如本该 `Hash Join` 却选了 `Nested Loop` 循环扫了几万次），往往是统计信息过旧或极端数据倾斜。
     - **信号 4（高危额外开销：MySQL `Extra` / PG Sort & Hash）**：见 MySQL **`Using filesort`**（没吃到索引有序性被迫排序）、**`Using temporary`**（建临时表做聚合/去重），或 PG 出现 **`Sort Method: external merge Disk`**（`work_mem` 不够落盘做外排）立刻列为头号嫌疑；反过来见 `Using index`（覆盖索引）和 `Using index condition`（ICP）是正向健康信号。
     - **信号 5（扫描放大比：`Rows_examined / Rows_sent`）**：如果扫了 50 万行最终只返回 20 条（典型如 `OFFSET 100000 LIMIT 20` 或高比例无效回表），哪怕挂着索引也会因几十万次随机回表拖到几秒。
  3. **第三步：按投入产出比排序的五大调优动作**
     - **改写 SQL 救活已有索引**：把索引列上的函数/算术挪到常量侧、补齐字符串引号消灭隐式转换、把 `SELECT *` 收窄到业务真正展示的列，尽量凑出覆盖索引。
     - **按 ESR 原则建精准联合索引**：按 **Equal（等值过滤）→ Sort（排序列）→ Range（范围列）** 顺序设计复合索引（PG 可把非过滤展示列放进 `INCLUDE(...)` 拿 `Index Only Scan`），一步把 `Seq Scan + Filesort` 变成零回表、零排序的纯索引顺序扫；严禁为了单个低频查询无节制加索引拖慢写吞吐。
     - **根治深分页 `OFFSET`**：将 `LIMIT 20 OFFSET 100000` 改为 **Keyset 游标分页**（`WHERE (created_at, id) < (:ts, :id) ORDER BY created_at DESC, id DESC LIMIT 20`）；若产品硬要求跳页，改用**延迟关联**（子查询先走覆盖索引快速跳过并取出 20 个主键 ID，再回表 `JOIN` 拿详情）。
     - **修统计信息与连接边界**：执行 `ANALYZE` 修正估算偏差；核查多表 JOIN 连接列是否都有索引、类型和字符集/排序规则是否完全一致，避免大表驱动小表。
     - **拆解复杂大查询 / 消 N+1**：把带多表聚合的大 SQL 拆为“主表精准分页 + 收集 ID 后 `WHERE id IN (...)` 批量补全”。
- **补充弹药（追问再掏）**：
  - **项目真实锚点**：`QuantAgent` 的审批列表页就是典型实战样本——前端要按时间倒序分页并展示每笔审批的最新决策。靠 **`(order_col, approval_id)` 复合索引 + Keyset 游标分页** 把扫描行数锁死在单页 20 行（`Buffers` 读页常数级、零 `Sort`），再用 **`latest_decision_record_id` 批查 `IN`** 一次补齐关联记录彻底消掉 N+1，从根上杜绝了深分页与回表雪崩。
  - **生产上线索引的防锁表红线（面试官极看重工程素养）**：绝不能在生产大表上裸跑 `CREATE INDEX idx ...`！在 PostgreSQL 中普通 `CREATE INDEX` 会拿 `SHARE` 锁**阻塞该表所有并发写操作**，线上立刻雪崩，必须使用 **`CREATE INDEX CONCURRENTLY`**（不阻塞读写，且建完后检查 `pg_index.indisvalid` 确认没有残留 `INVALID` 索引）；在 MySQL 中确认走 Online DDL（`ALGORITHM=INPLACE, LOCK=NONE`）并在低峰期变更。
  - **追问：为什么建了完全合规的索引，优化器还是死活不走？** 四条高频排查顺序：① 表总行数太小，顺序扫 2 页比走索引便宜；② 条件筛选度太差（命中超过 15%–25% 行），CBO 判定回表随机 I/O 比全表扫更贵；③ 统计信息严重过期，执行 `ANALYZE` 刷新直方图；④ 确实遭遇特殊数据倾斜且校验过新计划明显更快时，才考虑绑定计划/微调查询或改写覆盖索引（慎用硬编码 `FORCE INDEX`，防止数据分布变化后变成定时炸弹）。
- **及格线 / 加分 / 红旗**：
  - 及格线：能按 `EXPLAIN`/`EXPLAIN ANALYZE` 读懂扫描方式（`Seq Scan`/`ALL` vs `Index Scan`/`ref`）、`key`、`rows`、`Using filesort`/`Using temporary`，并给出改 SQL、建联合覆盖索引、治深分页等有效调优动作。
  - 加分：熟练结合 PG `EXPLAIN (ANALYZE, BUFFERS)`（`shared hit/read`、`Index Cond` vs `Filter`、`Heap Fetches` 与 VM）、MySQL `key_len` 精准判断联合索引命中列数、ESR 建索引原则，以及牢记 **`CREATE INDEX CONCURRENTLY`** 防生产锁表红线。
  - 红旗：不看执行计划直接拍脑袋说“加个 Redis 缓存”或“给 `WHERE` 里所有字段全建一遍单列索引”；或者在生产大表上直接裸跑 `CREATE INDEX` 不考虑阻塞写入。
