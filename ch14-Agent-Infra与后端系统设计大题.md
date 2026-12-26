# ch14 · Agent Infra 与后端系统设计大题

> 覆盖：面向二面、终面与架构面的 9 道端到端系统设计大题（`Q14.1–Q14.9`）+ 3 道结合简历核心并发、状态机与事务组件的手撕代码题（`Q14.10–Q14.12`）。
> 怎么用这一章：系统设计题不是背标准答案，而是**先定调主架构，再讲清 3–4 个关键工程取舍**，让面试官看到你算过成本、踩过边界。`Q14.10–Q14.12` 的代码骨架建议亲手敲一遍，记住每处锁和状态顺序背后的防坑理由。
> 术语白话速查：
> - **CAS（Compare-And-Swap）**：带前置状态或版本号条件的原子更新，条件不符就拒写，防止并发覆盖。
> - **Singleflight**：把同一时刻多个相同的探测或回源请求合并成一次执行，结果共享，避免打垮下游。
> - **SPIFFE / URI SAN**：把服务身份写成标准 URI 塞进 mTLS 证书里，双向 TLS 握手时靠它精准验明正身。
> - **Credit-based 流控**：接收方给发送方发“信用额度”，发送方只能按额度发数据，防止快生产者把慢消费者内存打爆。
> - **WAC（加权平均成本）**：每次买入按金额和数量重新加权算持仓均价，卖出只减数量不改均价。
> - **SAVEPOINT**：数据库事务里的子事务检查点，局部报错只回滚到检查点，不把外层大事务弄废。
> - **Transactional Outbox（发件箱模式）**：把业务修改和待发事件写进同一个数据库事务，提交后由后台异步投递，既不发假通知也不丢真通知。
> - **Fail-Closed**：鉴权或策略引擎出异常时默认拒绝放行，绝不因为报错把高危操作放过去。

---

## 14.1 端到端 System Design 大题（Q14.1–Q14.9）

**Q14.1【实战·L4·架构】从零设计支持千级并发的多租户云端 Coding Agent 沙箱平台（同时承载常驻交互开发环境 + 强隔离一次性自动化任务）。**

- **场景白话**：平台要同时撑住上千个并发 Coding Agent。一类是开发者每天连着聊、改代码、跑测试的“常驻工作区”，讲究冷启动快、省内存、休眠能保盘；另一类是无人值守的“一次性任务”（自动修 bug、跑评测），讲究强隔离、用完即毁、产物防篡改。
- **整体思路**：把控制面、模型网关、执行面彻底解耦——常驻工作区和一次性任务拆成两套状态机，执行层把“胖代理”迁出 Worker 做高密共享，隔离按风险分档而不是一刀切。
- **关键取舍**：
  1. **把胖代理迁出 Worker，换单机 5–10 倍密度**：如果每个工作区 Pod 都跑一套完整的 Node/TS 代理运行时，空载就占 500MiB 以上，千级并发光内存就吃掉半个 TB。把代理集中部署成中心服务，Worker 里只留极轻的 Go 桥接进程，再把 Agent 运行时拆成 OCI 只读卷零拷贝挂载，镜像体积从近 1GB 压到 170MiB 左右，单实例独占内存降到几十到百兆，启动时间砍半。代价是多了一层中心转发，必须用双 CA mTLS 双向认证和信用流控把多租户故障半径锁死。
  2. **按风险分档选隔离，不盲目全上 microVM 也不用 DinD**：Docker-in-Docker 要特权模式太危险；全量上 Firecracker/Kata microVM 安全性最硬，但在普通云主机上受限于嵌套虚拟化且运维和内存税重。务实基线是普通租户走非特权 User Namespace（`hostUsers: false`）配 Bubblewrap 微隔离和严格网络策略；遇到完全不可信的外部高危任务，再通过 K8s `RuntimeClass` 单独切到 Kata/microVM。
  3. **创建与唤醒权限物理隔离，杜绝把用户代码“洗白”**：常驻工作区挂着 RWO 独占云盘，K8s 必须用 `Recreate` 策略防跨节点抢盘死锁。更重要的是，休眠唤醒路径在代码能力上绝不允许具备“新建云盘”权限——万一旧盘丢失或配置漂移，宁可明确报错告警，也绝不悄悄建个空盘把用户代码清空。
  4. **防子进程逃逸与数据进出口防炸防篡改**：Agent 跑编译、起服务会派生一堆孙进程，Worker 开启 `PR_SET_CHILD_SUBREAPER` 收编孤儿，并用 `waitid(WNOWAIT)` 占住组长编号防内核复用 PID 误杀新任务；一次性任务的输入压缩包先两遍扫描防压缩炸弹和路径穿越，输出采集前先确认任务进程已彻底清空再校验文件句柄与整包 SHA-256。
- **面试官常见追问**：
  - **追问 1**：几百个用户同时唤醒休眠工作区或发起探活，怎么防止把 K8s API Server 打挂？→ 探测客户端独立配 QPS/Burst 限流，并在控制面内把同一个实例的并发探测合并成一次（类似 Singleflight，但只在最后一个等待者取消时才取消后台探测、完成后绝不缓存旧状态），常态同步走 Watch 本地缓存不轮询。
  - **追问 2**：恶意 Agent 在工作区里疯狂往标准输出打印 10GB 垃圾日志，会不会把中心代理内存打爆连累别的租户？→ 不会。桥接协议对输入做信用流控、对输出做同步背压和单帧上限，慢消费者只会反压卡住它自己的子进程管道，不会把中心代理拖垮。
- **避坑提醒**：千万别把常驻交互环境和一次性任务混用同一套容器生命周期，也别提给容器开特权模式跑 Docker-in-Docker。

**Q14.2【实战·L4·Go后端】设计一个支撑 5 万 QPS、万级长连接 SSE 的多协议轻量 LLM 网关（零停机热更新、配额并发防重启逃逸、内存封顶与空闲看门狗）。**

- **场景白话**：前面同时接 OpenAI、Anthropic 等多种协议，下面同时服务常驻工作区和短命一次性任务。要求抗得住高 QPS 和上万条长 SSE 流，改路由密钥不踢断正在聊天的连接，还能给一次性任务发精确限次的临时令牌，既不能 OOM，也不能一重启就把限次清零让人白嫖。
- **整体思路**：按信任级别把流量拆成三个独立端口面（常驻直通、内网管理、临时严格限次），核心用纯 Go 标准库加无锁不可变快照转发，把体积、延迟和依赖风险压到最低。
- **关键取舍**：
  1. **三端口隔离 + 无锁不可变快照零断连热更**：常驻入口纯流式透传不解析大请求体；管理入口只对控制面开放，改配置先落持久化再切换；临时入口严查模型白名单和次数。路由和密钥放进只读快照用 `atomic.Pointer` 原子替换——正在跑的 5,000 条 SSE 连接继续拿老快照跑完不断流，新请求无锁直接命中新快照；配置源抖动时保留最后一份可用快照兜底。
  2. **SSE 空闲看门狗取代粗暴整请求超时**：大模型长推理可能跑五六分钟，设 30 秒总超时会把正常回答全砍死；但不设超时，上游装死不吐字又会泄漏连接。解法是把建连、握手、响应头超时拆开配，并给响应体套一层空闲看门狗——只要上游持续吐字就不断续命，连续 300 秒一字节不吐立刻强杀回收；转发开零缓冲直刷并用 `sync.Pool` 复用固定缓冲，同时在 Transport 层剥离伪造的转发头。
  3. **临时入口全局缓冲封顶且“读完即释”**：临时入口为了校验模型白名单必须把请求体读进内存，如果不设全局上限，上千个并发大请求瞬间就能打爆 OOM。做法是维护一个全局在途字节池（比如 256MiB 封顶），读体前先预留额度、超限直接快拒 `503`；请求体发给上游读到末尾的那一刻，立刻归还额度并清空底层切片引用，绝不陪着耗时几分钟的 SSE 下行流一起占内存。
  4. **零外部依赖防“网关重启白嫖配额”**：临时令牌只存哈希摘要，读体后二次校验并受理即扣次，用尽保留失效记录直到过期。为了防攻击者把网关打崩重启清空内存配额，网关每次启动生成一个 128 位随机实例号，控制面巡检或签发时一旦发现实例号变了，就知道网关重启清零过，立刻作废旧租约或按审计重算，不靠 Redis 也能堵死逃逸。
- **面试官常见追问**：
  - **追问 1**：如果网关要扩成多副本水平扩展，内存配额岂不是要翻倍？→ 扩多副本时看一致性要求选两条路：强精确限次用 Redis Lua 原子扣减加异常默认拒绝；超高 QPS 下按令牌哈希路由固定落到对应网关分片，或者本地批量预支小额配额。
  - **追问 2**：热更新不踢旧连接，但万一某把上游 API Key 泄露要紧急吊销，正在跑的 SSE 怎么立刻掐断？→ 普通配置迭代自然放行跑完；针对紧急吊销场景，给每个上游凭据挂一组可取消上下文，管理面带强制排空标记下发吊销时，直接批量取消关联该密钥的在途连接。
- **避坑提醒**：绝对不要给 SSE 网关配固定总超时，也不要用读写锁包住整个转发过程（热更新一拿写锁会把全站请求卡死）。

**Q14.3【实战·L4·平台】设计高可靠自主 Agent 任务编排引擎（API / Cron / HMAC Webhook 触发、不重跑不乱重试、崩溃恢复与工具沙箱池）。**

- **场景白话**：Agent 不只是聊天，还能被手动 API、定时任务和代码仓库 Webhook 自动拉起来干活。中途可能碰到 Worker 宕机、网络断连、队列堵车或用户点取消。怎么做到不漏跑、不重跑、不乱重试，而且调几十次本地工具还能飞快又安全？
- **整体思路**：把三类触发源归一化成带幂等键的标准化任务意图，控制面用持久化状态机管调度，严格区分“没接单可重派”和“超时不明禁重放”，本地高频工具走单任务级读写分离沙箱池复用。
- **关键取舍**：
  1. **三类触发的安全与防风暴细节**：定时任务强制明确 IANA 时区，拒绝含糊的本地时区，重启恢复时按补跑策略核对，绝不因为停机两小时一启动就疯狂补几十次风暴；Webhook 强制限制请求体大小、校验 5 分钟防重放窗口并用常量时间比对 HMAC 签名，把外部字段拼进提示词模板时走单遍插值，防止恶意标题里夹带模板语法注入变量。
  2. **带副作用任务“严禁跨节点盲目重放”**：Coding Agent 会改代码、提 PR、调外部接口，不能像无状态 RPC 一样超时就换台机器重试三次。派发前先把任务和目标 Pod 唯一身份持久化绑定，Worker 接单先用原子建目录占位。一旦网络超时丢了回执，控制面严禁换机器重派，只能向原 Pod 定向探测状态；如果原 Pod 已经被重建替换，诚实收敛为终态“未知”交人裁决，宁可诚实也不赌双写。
  3. **明确拒收与队列防堵车**：Worker 满载时不是让请求死挂在队列里拖垮调度器，而是返回 `429` 并明确声明“尚未认领、零副作用”，控制面收到这个明确信号就能安全解绑并重新排队或改派空闲节点；同时在派发前和落地前做双重取消拦截，已受理续跑优先于新任务防队头阻塞。
  4. **单任务读写分离工具沙箱池 + 宿主机脱敏代理**：如果每次 `grep` 或读文件都冷启一个新沙箱，30 轮检索光启动就要耗掉 30 多秒。改成单任务级懒启动的读写分离沙箱池，无网无 IPC 且不挂载模型配置，进程复用把 30 轮检索从 33.8 秒压到 1.17 秒，任务结束整组销毁；外部 MCP 请求走宿主机代理转发，密钥不进沙箱，禁重定向并按密钥长度降序脱敏响应流。
- **面试官常见追问**：
  - **追问 1**：流式响应脱敏为什么要按密钥长度从长到短替换？万一一个密钥刚好被两个网络包劈成两半怎么办？→ 先换短前缀会把长密钥截断留出尾巴，所以要按长度降序或用多模式自动机；跨包劈裂要维护一个长度为“最长密钥减 1”的滑动尾部缓冲，每次只把安全不会匹配的前半段吐出去，留尾巴拼上下个包一起扫，到流结束再全吐。
  - **追问 2**：任务动不动落成“未知”终态，体验会不会很差？怎么降低它的比例？→ 把接单回执做得极轻（原子建目录落盘立刻回 202，异步再起耗时 Agent），大幅缩窄回执丢失窗口；同时在业务层把“纯只读分析任务”和“有写副作用任务”区分开，只读任务允许显式配置安全重跑。
- **避坑提醒**：最忌讳把自主 Agent 任务当成普通无状态 HTTP 接口无脑自动重试，或者把外部 API 密钥直接塞进沙箱环境变量。

**Q14.4【实战·L4·后端】设计高并发模拟/实盘交易的 ACID 复式账本与实时风控引擎（多币种、定点精度、并发建账与扣款防更新丢失、资金冻结、热点账户与离线对账）。**

- **场景白话**：一个量化平台同时跑虚拟盘和对接实盘券商，同一个账户可能挂着十个策略并发高频下单，涉及多币种、跨币种手续费和部分成交。最怕三件事：浮点数算钱飘精度、并发扣款把钱扣穿或覆盖更新、余额表和流水表日久天长对不上账。
- **整体思路**：严格分离“当前余额/持仓快照表”和“只追加不可变流水表”，全链路用定点小数计算，靠数据库行锁加固定锁序和 `SAVEPOINT` 守住并发一致，向策略层只暴露不可变只读快照，最后靠离线对账兜底。
- **关键取舍**：
  1. **定点精度与跨币种会计口径**：全链路禁浮点数，数据库用高精度定点数，应用层全用 `Decimal`，每次除法（尤其是算加权平均成本）都显式指定舍入规则，不留无限小数隐式截断。成交和手续费拆成两笔独立流水；跨币种手续费从对应币种余额独立扣，只有同币种手续费计入买入成本均价，卖出永不改变持仓均价。
  2. **幂等防重、并发建账与防更新丢失三连护栏**：单事务最前面抢 `(账户, 幂等键)` 唯一约束，并校验请求参数指纹——同 key 换参数直接报 `409` 冲突防静默吞错；新账户首次并发建余额行时，因为 PostgreSQL 里任何 SQL 报错都会把外层事务弄废，必须用 `SAVEPOINT`（或 `ON CONFLICT DO NOTHING`）局部隔离冲突；修改已有余额和持仓一律加 `SELECT ... FOR UPDATE`，多币种或多表加锁按固定字典序排序彻底消灭死锁。
  3. **下单冻结与部分成交两阶段状态机**：真实交易下单和成交是异步的，不能等成交才扣钱。拆成“下单先从可用余额冻结进锁定余额 → 每次部分成交按实际成交价结转、差价退回可用 → 撤单解冻剩余锁定”，每步追加不可变流水，天然兼容多次部分成交。
  4. **热点账户分桶与定时离线对账**：普通用户账户天然按账户分散，行锁就够稳；但全站手续费总账这种热点行一加行锁就会把全平台串行化打死，解法是拆成 64 个子账户分桶并行入账，结算时再汇总。最后必须有定时离线对账任务，按固定流水水位核对快照余额，哪怕差 `1e-8` 立刻 P0 告警并暂停自动交易。
- **面试官常见追问**：
  - **追问 1**：同一账户同时并发一笔买 AAPL 和一笔卖 AAPL，两笔都要锁现金和持仓，怎么避免数据库死锁？→ 全局定死唯一加锁顺序，比如永远先锁现金表（表内按币种字典序），再锁持仓表（表内按标的字典序），把循环等待从结构上切掉。
  - **追问 2**：券商成交回执乱序到达（先到第 2 笔部分成交、后到第 1 笔）或者重复推送怎么办？→ 用券商全局唯一的成交编号做幂等键彻底防重；资金核销和持仓累加满足加法交换律，只要按总委托量守住边界，普通同向部分成交乱序到达最终余额和总成本完全一致。
- **避坑提醒**：绝对不能用 `float` 算钱，也不能在默认隔离级别下“先查余额、内存里算完再 `UPDATE`”不加行锁。

**Q14.5【实战·L4·安全】设计企业级 Agent 人机协同（HITL）审批与防越权审计平台（单调从严策略、防提示与插件注入、异常默认拒绝闸门、可靠事件闭环与精确脱敏）。**

- **场景白话**：企业 Agent 要发真实交易单、删数据或改权限时，必须停下来拉人审批。但这里坑极多：模型可能中了提示词注入劝系统降低审批等级，聊天软件插件回调可能夹带伪造字段，人刚点同意的瞬间单子刚好过期，或者库改完了通知丢了导致流程卡死。怎么做到零越权、零漏审、零泄密？
- **整体思路**：把审批和安全底线从脆弱的 Agent 框架内存里彻底抽离，做成独立的确定性状态机和执行前强制闸门——策略只能单调加严不能降级，审批落库与通知通过发件箱绑定在一个事务里，执行前按载荷摘要防篡改。
- **关键取舍**：
  1. **单调从严策略合成，彻底免疫提示词注入**：把业务策略、AI 风险提示、用户规则按顺序合并审批模式、确认强度和超时策略，每一步严格取更严的那个（偏序取最大值）。AI 只能把风险往高了提，永远没法把规定的“人工强确认”降级成“自动通过”，就算大模型被完全攻破也越不了权。
  2. **跨渠道防意图注入与降级强制升级**：聊天软件身份弱、容易误触且插件爱带杂七杂八的扩展字段。适配层只提取白名单里的单号标识，粗暴丢弃其余任意扩展字段；Web 接口绝不信请求体里的动作字段，只认 REST URL 路径本身（比如 `/approve` 还是 `/reject`）作为唯一意图真源；需要强确认的高危单，若来自聊天软件纯文本回复，一律不给直接通过，强制升级引导去强鉴权网页审批。
  3. **行锁加版本护栏防终态覆写，发件箱防通知丢或发假消息**：审批提交和定时过期存在并发竞态，所有写路径统一加行锁并带前置状态与版本号条件，一旦进入已完成、已过期等终态就彻底锁定免疫，后续重复请求只追加忽略审计。事件通知走 **Transactional Outbox**，业务状态和待发事件同事务提交，后台中继异步投递，既杜绝事务回滚发出“假通过”通知，又杜绝提交后进程崩溃把真通知弄丢。
  4. **异常默认拒绝闸门 + 精确脱敏不误杀**：高危执行器调用前必须过策略闸门，任何未配置或数据库抖动一律 Fail-Closed 拒绝放行。脱敏放在事件总线、入库、查询和日志多层拦截，但绝不用粗暴的子串黑名单把 `account_id` 这种合法排查主键给洗没了，而是采用“无敏技术主键白名单优先 + 明确高危词与密钥正则”的精确策略。
- **面试官常见追问**：
  - **追问 1**：怎么防止人审批时看到的是“买 10 股”，真正执行时参数被偷梁换柱改成了“买 10,000 股”？→ 发起审批时把规范化动作参数算出 SHA-256 摘要锁进审批单和凭证；真正执行过闸门时，拿即将执行的真实参数重新算一遍摘要，逐字节比对一致且单次核销（消费一次就作废）才放行。
  - **追问 2**：审批列表页既要翻 10 万条历史不卡，又要顺带展示最新决策，怎么避免深分页和 N+1 查询？→ 主表建 `(创建时间, 审批单号)` 复合索引做 Keyset 游标分页，同时在主表冗余维护“最新决策 ID”，列表页拿到主单后发一条 `IN` 批量查询把决策明细一次性捞回来，整页恒定 2 条 SQL。
- **避坑提醒**：千万别把审批逻辑交给 LLM 自己决定或塞在框架内存里，也绝不能在策略闸门报错时捕获异常直接放行。

**Q14.6【实战·L4·平台】设计面向高敏后端服务的高吞吐、零阻塞分级背压日志与全链路观测系统（防异步事件循环阻塞、多进程隔离、水位守卫与安全原子归档）。**

- **场景白话**：一个 FastAPI 金融/Agent 后端既打高频访问日志，又要留存绝不能丢的安全审计和报错堆栈，还跑着大量 SSE 长连接。最怕磁盘一卡把异步事件循环冻死、多进程写同一个文件把日志写花、把用户密钥打进日志，或者日志把盘写满拖垮整个服务。
- **整体思路**：用纯 ASGI 中间件保住流式和上下文完整，写日志按进程物理隔离不抢锁，靠有界队列分级背压把“可丢流量日志”和“核心审计日志”拆开处理，再用后台磁盘守卫和原子归档管好磁盘寿命。
- **关键取舍**：
  1. **放弃 `BaseHTTPMiddleware`，手写纯 ASGI 中间件**：Starlette 自带的 `BaseHTTPMiddleware` 内部会开子任务，不仅让下游写进 `ContextVar` 的用户身份丢失，还会缓冲破坏 SSE 逐字输出。手写纯 ASGI 中间件在同一个协程里透传每一帧数据，在响应头旁路抓状态码，并且在路由执行完的 `finally` 里再去取路由模板做监控标签，避免拿带具体 ID 的原始 URL 撑爆时序数据库。
  2. **按流分级背压，绝不在主事件循环里同步写盘**：日志按语义分成访问、应用、审计、安全、错误五条流，编码脱敏前先拷贝一份记录副本防止污染其他输出。热路径只做非阻塞入有界队列，后台独立线程批量刷盘。队列满时，高频访问日志直接丢弃并计次限流告警；审计和报错绝不静默丢，但也绝不能切回主线程同步写盘加逐行 `flush`（磁盘一抖直接冻死全站），而应投给独立受限线程池或降级输出到 `stderr` 逃生并打高优告警。
  3. **多进程按 PID 隔离写入 + 安全原子归档**：多 Worker 进程共用一个轮转日志文件必然互相覆盖丢行。改成按进程 ID 独立文件写入消除锁竞争；后台定时维护任务归档时，先确认对应历史进程已经退出，再压缩成临时文件最后原子重命名替换，断电也不会留下半截坏包。
  4. **磁盘水位守卫热路径零开销**：绝不每打一条日志就查一次磁盘空间。后台每几秒采样一次磁盘使用率，把正常、预警、危急三档状态写进内存无锁变量；热路径只读内存标志，到了预警提前压缩清理，到了危急自动停写低优访问日志保命。
- **面试官常见追问**：
  - **追问 1**：归档时如果只靠检测旧 PID 存不存在，万一容器重启新进程刚好复用了同个 PID，会不会误删新进程正在写的日志？→ 会的，所以文件名里带上进程启动时间戳或随机实例号，或者用操作系统文件锁 `flock` 当死活判据——活进程一直占着锁，进程一死内核自动释放，彻底免疫 PID 复用。
  - **追问 2**：进程收到优雅停机信号时，异步队列里最后几条关键审计日志还没刷完盘怎么办？→ 在优雅停机钩子里，先停接新请求并等在途请求结束，再往日志队列塞入停止哨兵，主线程在宽限期内等后台写线程把队列排空刷盘再退出。
- **避坑提醒**：绝对不要在异步路由里直接同步写盘还每条 `flush`，也绝对不要把带订单号、用户 ID 的原始 URL 路径塞进 Prometheus 监控标签。

**Q14.7【实战·L4·安全】设计面向异构 Coding Agent（Codex / OMP / Pi / Claude Code）的统一配置分发、密钥零落盘与插件/Hook 供应链治理系统。**

- **场景白话**：平台同时托管四五种不同的 Coding Agent，配置文件五花八门，用户要在控制台改模型、装 Skills/MCP、开 Hook。三大难题：支持多种 Agent 不能把控制面写成一团浆糊；API Key 绝不能明文落盘或回显泄密；Hook 本质是可执行脚本，怎么防止用户审核完到点确认那一秒代码被调包？
- **整体思路**：把各家 Agent 的配置方言隔离成纯逻辑适配层，下发走“先预览确认再异步串行落地”，密钥靠语法树精准剥离并只进内存卷，可执行 Hook 强制走安装与启用解耦加源码哈希锁定。
- **关键取舍**：
  1. **纯逻辑方言隔离，禁止跨层依赖**：每种 Agent 的配置格式渲染、路径布局和校验单独放进纯函数包，通过架构测试硬性禁止它们导入数据库、HTTP 或 K8s 客户端。后面哪怕某个 Agent 隔两周就改配置格式，只改对应纯函数包和快照测试，控制面一行业务代码不用动。
  2. **预览确认 + 锁移交后台串行下发，失败绝不盲目重放**：改高影响配置先返回渲染后的 diff 预览和内容哈希令牌；提交确认后，请求线程先拿到该实例的互斥锁、把状态原子落库成已受理，然后把解锁权限移交给后台协程就立刻返回 `202`，既不让前端傻等也不并发写花配置。下发中途如果断连或超时，一律收敛为“未知”态，绝不自动重放旧配置覆盖用户新改动。
  3. **YAML 语法树脱敏 + 禁用 `subPath` + 内存盘重建**：用正则脱敏 YAML 极易被多文档、重复键或别名引用绕过，直接解析语法树拒绝多文档和凭据别名，把敏感字段替换成占位符后再落库，真密钥存进 K8s Secret。容器挂载 Secret 严禁用 `subPath`（改整目录投影挂载保热更），需要拼合的敏感 MCP 配置只在内存盘里运行期重建，真正做到密钥零落盘。
  4. **Hook 防供应链调包 + 运维通道代际热轮换**：装插件默认关闭全部 Hook；用户点审查时实时读源码算 SHA-256 展示全文，点启用时必须回传该哈希，启用瞬间重新算一遍文件哈希，哪怕多改了一个空格都直接拒启堵死 TOCTOU。控制面到 Worker 的运维长连接配连接代数防旧链误杀新链，写超时立刻废弃连接防半帧撕裂，轮换密钥走先建新后拆旧无损切换。
- **面试官常见追问**：
  - **追问 1**：把实例锁的解锁权限移交给后台协程后，如果后台协程发生 `panic`，这把锁是不是就永久死锁了？→ 不会，双保险兜底：后台协程入口第一行就注册 `defer` 解锁（带 `sync.Once` 防重复放锁），紧接着注册 `defer recover` 抓崩溃记状态；因为 Go 的 `defer` 后进先出，哪怕崩溃也 100% 会释放锁；主路径在移交前若提前出错则由主路径自己释放。
  - **追问 2**：如果 MCP Server 本身要从命令行参数或环境变量读密钥，沙箱里执行 `ps` 或读 `/proc` 不就照样偷走了？→ 高敏档位直接走宿主机代理模式，密钥根本不进沙箱，由宿主机出站时注入鉴权头；必须直连的则走受限权限的内存文件或文件描述符传递，绝不走命令行和环境变量，并隔离进程间 `/proc` 可见性。
- **避坑提醒**：千万别用正则表达式去脱敏 YAML/JSON，也别装完第三方插件就默认自动开启里面的可执行 Hook。

**Q14.8【实战·L4·架构】设计支持长输出流式回放的 Agent 事件观测推送网关（协商式增量流 + 双层长轮询 vs WebSocket 背压 vs SSE 选型，以及挂起态权限变更隔离）。**

- **场景白话**：自主 Agent 跑 20 分钟会吐出几万字推理和几百次工具调用。用户既要实时看打字机输出，也可能切走过会儿回来续看，新老客户端还并存。同时，万一管理员就在用户挂着长连接等待的时候把他的权限回收了，怎么保证绝不把后续敏感输出漏给他？
- **整体思路**：底层只存带单调序号的增量片段，通过协议协商同时兼容新老客户端；推送按场景选双层长轮询、SSE 或背压 WebSocket，死守“挂起绝不占数据库事务”和“唤醒吐数据前二次鉴权”两条红线。
- **关键取舍**：
  1. **增量流取代全量快照，彻底砍掉平方级写放大**：如果每吐一个字就把整段历史全文重写落盘和下发，写放大是 `O(N^2)`，长会话直接把存储和带宽打爆。改成只存发增量片段（`delta=1`）降到 `O(N)`，实测带宽和存储压降 98.9%、回放提速近 22 倍；老客户端不声明支持增量时，在网关层按需在线拼接兼容，不强迫全端同步发版。
  2. **双层长轮询 vs SSE vs WebSocket 务实选型**：双向高频交互（比如终端输入输出）选带信用流控的 WebSocket；纯服务端单向持续吐字选 HTTP/2 下的 SSE（原生支持断点续传）；而控制面需要严控连接数、频繁重验细粒度权限且要极强代理穿透性时，双层长轮询非常稳——控制面按会话复用单条上游到 Worker，对外按游标挂起并限流，客户端消费慢就不会发下一次拉取，天然自带背压。
  3. **挂起等待期间严禁持有数据库事务**：这是 SQLite WAL 和 PostgreSQL 最容易踩爆的坑。在 SQLite 里捏着读事务挂起会把 WAL checkpoint 卡死导致磁盘写满，在 PG 里会把连接池瞬间抽干。必须严格拆成三段：查完现有增量立刻关事务放连接 → 在纯内存通道上挂起等唤醒 → 被唤醒后再开短事务查新增量。
  4. **唤醒吐包前二次重验权限与 Worker 代际**：用户刚进门时有权限，挂起等了 10 秒期间管理员可能撤销了他的访问权，或者背后工作区已经被重建成新实例。唤醒准备吐数据前必须再跑一遍权限和 Worker 代际核验，任一不符立刻 `403`/`409` 掐断，堵死挂起态越权偷看。
- **面试官常见追问**：
  - **追问 1**：双层长轮询里，如果新事件正好发生在“查完库没数据”和“进入内存挂起”之间的 5 毫秒，客户端是不是要白白干等满 30 秒超时？→ 不会，标准防丢唤醒顺序是“先拿当前内存唤醒版本号或先订阅 → 再查一次库 → 没查到才带着这个版本号去挂起”；如果查库期间新事件来了，版本号已经变了，挂起函数立刻返回绝不睡死。
  - **追问 2**：如果一个超长会话攒了 10 万条增量事件，新打开页面的用户从头回放会不会卡死浏览器？→ 超过阈值（比如每轮回答结束）后台异步生成折叠后的完整消息快照；新进页面默认加载最近几轮折叠消息加订阅最新实时增量，往上翻历史再按游标分段拉取。
- **避坑提醒**：千万别只在建立长连接那一刻做一次鉴权就放任它看一整天，也绝对不能在数据库事务里挂起等待新事件。

**Q14.9【实战·L5·架构】架构演进题：把现有“单副本控制面 + SQLite WAL + 单 RKE2 集群”平滑演进为“多副本高可用控制面 + PostgreSQL + 多集群弹性调度”，分阶段怎么拆、哪些地方最容易翻车？**

- **场景白话**：单副本 Go 控制面配 SQLite WAL 和单集群在几百个实例下极稳、运维成本几乎为零。现在业务涨到上万并发，要求控制面多副本抗宕机、跨地域多集群弹性调度，但不能停服推倒重写。怎么分步拆？老架构里依赖单进程内存的隐性假设，哪几个一上分布式就必翻车？
- **整体思路**：绝对不要一步到位停服重写，更不能换个数据库驱动就直接起三副本——单副本里大量正确性是隐式靠进程内存保住的。按“单副本先换库 → 消灭内存假设上多副本选主 → 剥离长连接 → 多集群单元化”四步可灰度推进。
- **关键取舍**：
  1. **Phase 1 单副本先切稳 PostgreSQL，拆开换库风险与多副本风险**：先把存储接口后面的 SQL 收口，在依然只有 1 个控制面副本的前提下切到 PG。这里藏着最大的坑——SQLite 单写者串行掩盖了很多没加行锁的先查后改，一换到 PG 多连接并发写，更新丢失、报错中止外层事务和多行死锁会在第一周集中爆发。切库前必须审计全部写事务，补齐 `SELECT ... FOR UPDATE`、`SAVEPOINT` 和统一锁序。
  2. **Phase 2 消灭进程内状态，给巡检和定时任务上选主与防脑裂**：单机内存锁在多副本下彻底失效，状态一致性必须全压回数据库的唯一约束和带版本号 CAS 护栏；后台巡检和定时调度用 K8s `Lease` 做主备选主，切主必须带单调递增的 Fencing Token（代际号）写库校验，防止假死恢复的老主节点搞破坏；长轮询唤醒从内存通道迁到 PG `LISTEN/NOTIFY` 或 Redis Pub/Sub 跨副本广播。
  3. **Phase 3 剥离有状态长连接与后台协程，让控制面 API 彻底无状态**：把到 Worker 的 TCP 长连接抽成独立的连接代理层，控制面发版扩缩容不再踢断运维通道；把原来依赖本地后台协程跑的异步配置下发，改造成数据库持久化的期望状态表加 `FOR UPDATE SKIP LOCKED` 队列消费，发版重启不再制造一堆半拉子未知状态；多副本 LLM 网关的临时配额也同步迁出单机内存。
  4. **Phase 4 多集群选 Cell 单元化，不搞一个大中心直连全球 20 个集群**：给常驻工作区持久化绑定所属集群（带独占云盘严禁静默跨集群漂移），无状态一次性任务按水位和地域动态调度。与其让单个中心控制面跨公网直连几十个远程集群把故障放大到全网，不如顶部一层薄路由管租户归属，每个地域/集群内部署自治的完整控制面单元，单集群故障半径严格锁死在单元内，且每集群独立中间 CA 隔离信任域。
- **面试官常见追问**：
  - **追问 1**：做了 Lease 选主后，老主节点发生长时间 GC 停顿或网络分区，新主上位后老主又活过来了，手里还攥着一条缩容或清理指令打向 K8s 怎么防？→ 必须配单调递增的 Fencing Token：写数据库带“只允许新代际覆盖旧代际”条件，写 K8s 带资源版本乐观锁或准入校验，同时节点发现租约续期失败立刻取消全局上下文主动退出。
  - **追问 2**：如果公司现在只有 200 个活跃工作区，业务方却要求直接上 Phase 4 多集群微服务，你怎么劝？→ 算运维和排障成本账。千级以下规模单副本加 SQLite 亚毫秒延迟、零脑裂、运维近乎为零，提前上全套分布式立刻多出 3 倍维护税。现在守住清晰的存储接口和显式状态机 CAS 边界，等单库写等待、单集群水位或硬性双活合规真正撞线时，再按阶段逐级点火。
- **避坑提醒**：最危险的答法就是“把 SQLite 驱动换成 PostgreSQL，然后直接把控制面副本数调成 3”，那会把单机内存锁、多副本重复巡检和网关配额翻倍的雷一次性全引爆。

---

## 14.2 结合简历的核心代码架构手撕题（Q14.10–Q14.12）

**Q14.10【实战·L4·Go后端】手撕核心并发组件（Go）：实现一个支持等待者引用计数取消、绝不缓存历史结果的并发探测合并器，并配套一个支持全局内存上限与读完即释的 HTTP 请求体缓冲包装器。**

- **场景白话**：这题考两个实战里极吃并发基本功的组件。第一个合并同一时刻对同一个 Worker 的并发探活：标准库 `singleflight` 没法精确控制取消（第一个人取消要么连累别人，要么全取消了后台还在白跑），而且我们绝不缓存历史结果。第二个用于网关临时入口读体校验：全局在途缓冲必须有硬上限防 OOM，并且上游一读完请求体就立刻释放额度和内存引用，绝不等慢响应结束。
- **边写边讲的思路**：
  1. **并发合并器守住三个不变量**：每个进行中的探测维护等待者计数和后台独立取消函数；有人取消时只减计数，**只有最后一个等待者也退出且探测尚未完成时**，才从 map 摘除并取消后台探测；探测结束必须先比对 map 里存的还是自己再删除（防误删新一轮探测），同时加 `recover` 兜底防止崩溃让等待者永久卡死。
  2. **有界缓冲池先预留再读体**：已知长度按实际预留（超单请求上限直接拒），未知长度（chunked）先按单请求上限悲观预留，读完立刻把多预留的差额退回池子，超全局上限直接拒绝不碰上游。
  3. **读完即释与幂等归还**：把缓冲体直接交接给上游 `Transport`，内部加互斥锁保护释放逻辑——无论是读到末尾还是异常提前关闭，都严格只归还一次额度，并且立刻重置底层 reader 切断对大字节切片的引用，让 GC 马上回收；如果读体或校验阶段就失败还没交接，外层 `defer` 负责归还防泄漏。

```go
package concurrency

import (
	"bytes"
	"context"
	"errors"
	"fmt"
	"io"
	"net/http"
	"sync"
)

// ==================== Part 1: AdmissionSingleflight ====================

type flight[T any] struct {
	ch      chan struct{}
	cancel  context.CancelFunc
	waiters int
	done    bool
	val     T
	err     error
}

// AdmissionSingleflight merges concurrent probes for the same key.
// - Cancels the background probe iff the last active waiter cancels.
// - Never caches completed results; each flight is removed upon completion.
type AdmissionSingleflight[T any] struct {
	mu      sync.Mutex
	flights map[string]*flight[T]
}

func NewAdmissionSingleflight[T any]() *AdmissionSingleflight[T] {
	return &AdmissionSingleflight[T]{
		flights: make(map[string]*flight[T]),
	}
}

func (g *AdmissionSingleflight[T]) Do(
	ctx context.Context,
	key string,
	probeTimeout context.Context, // 可传入带 timeout 的独立父上下文或由 timeout 控制
	fn func(context.Context) (T, error),
) (T, error) {
	var zero T
	if err := ctx.Err(); err != nil {
		return zero, err
	}

	g.mu.Lock()
	f, exists := g.flights[key]
	if !exists {
		probeCtx, cancel := context.WithCancel(probeTimeout)
		f = &flight[T]{
			ch:     make(chan struct{}),
			cancel: cancel,
		}
		g.flights[key] = f
		go g.run(key, f, probeCtx, fn)
	}
	f.waiters++
	g.mu.Unlock()

	select {
	case <-f.ch:
		return f.val, f.err
	case <-ctx.Done():
		g.mu.Lock()
		f.waiters--
		if f.waiters == 0 && !f.done {
			// 最后一个等待者已退出：立即摘除 map 并取消后台探测，避免新请求搭上已取消的航班
			if g.flights[key] == f {
				delete(g.flights, key)
			}
			f.cancel()
		}
		g.mu.Unlock()
		return zero, ctx.Err()
	}
}

func (g *AdmissionSingleflight[T]) run(
	key string,
	f *flight[T],
	probeCtx context.Context,
	fn func(context.Context) (T, error),
) {
	defer func() {
		if r := recover(); r != nil {
			f.err = fmt.Errorf("admission probe panic: %v", r)
		}
		f.cancel()
		g.mu.Lock()
		f.done = true
		if g.flights[key] == f {
			delete(g.flights, key)
		}
		g.mu.Unlock()
		close(f.ch)
	}()

	f.val, f.err = fn(probeCtx)
}

// ==================== Part 2: Global Bounded Request Body ====================

var (
	ErrBufferLimitExceeded = errors.New("global request buffer limit exceeded")
	ErrPayloadTooLarge     = errors.New("request body exceeds max single body limit")
)

type BoundedBodyPool struct {
	mu  sync.Mutex
	cap int64
	use int64
}

func NewBoundedBodyPool(maxBytes int64) *BoundedBodyPool {
	return &BoundedBodyPool{cap: maxBytes}
}

func (p *BoundedBodyPool) Reserve(n int64) bool {
	p.mu.Lock()
	defer p.mu.Unlock()
	if n < 0 || p.use+n > p.cap {
		return false
	}
	p.use += n
	return true
}

func (p *BoundedBodyPool) Unreserve(n int64) {
	if n <= 0 {
		return
	}
	p.mu.Lock()
	p.use -= n
	p.mu.Unlock()
}

// ReleaseOnEOFBody wraps a buffered HTTP body and releases its pool reservation
// and underlying byte slice as soon as the upstream transport finishes reading
// or closes the body (whichever happens first).
type ReleaseOnEOFBody struct {
	pool      *BoundedBodyPool
	base      http.RoundTripper
	handedOff bool

	mu       sync.Mutex
	reserved int64
	reader   bytes.Reader
}

func (p *BoundedBodyPool) ReadAndReserve(
	w http.ResponseWriter,
	r *http.Request,
	maxSingleBody int64,
	base http.RoundTripper,
) ([]byte, *ReleaseOnEOFBody, error) {
	if r.ContentLength > maxSingleBody {
		return nil, nil, ErrPayloadTooLarge
	}
	reserveN := maxSingleBody
	if r.ContentLength >= 0 {
		reserveN = r.ContentLength
	}
	if !p.Reserve(reserveN) {
		return nil, nil, ErrBufferLimitExceeded
	}

	upload := &ReleaseOnEOFBody{
		pool:     p,
		base:     base,
		reserved: reserveN,
	}

	var body []byte
	var err error
	if r.Body != nil {
		limited := http.MaxBytesReader(w, r.Body, reserveN)
		if r.ContentLength < 0 {
			body, err = io.ReadAll(limited)
		} else {
			body = make([]byte, reserveN)
			if _, err = io.ReadFull(limited, body); err == nil {
				var extra [1]byte
				_, err = io.ReadFull(limited, extra[:])
				if err == io.EOF {
					err = nil
				}
			}
		}
		if err != nil {
			_ = upload.Close()
			var mbe *http.MaxBytesError
			if errors.As(err, &mbe) {
				return nil, nil, ErrPayloadTooLarge
			}
			return nil, nil, err
		}
	}

	// chunked 场景若实际体小于悲观预留，立刻退还差额
	if actual := int64(len(body)); actual < upload.reserved {
		p.Unreserve(upload.reserved - actual)
		upload.reserved = actual
	}
	upload.reader.Reset(body)
	return body, upload, nil
}

// RoundTrip transfers body ownership directly to the upstream transport.
func (b *ReleaseOnEOFBody) RoundTrip(req *http.Request) (*http.Response, error) {
	b.handedOff = true
	req.Body = b
	req.GetBody = nil
	return b.base.RoundTrip(req)
}

func (b *ReleaseOnEOFBody) HandedOff() bool { return b.handedOff }

func (b *ReleaseOnEOFBody) Read(p []byte) (int, error) {
	b.mu.Lock()
	defer b.mu.Unlock()
	n, err := b.reader.Read(p)
	if b.reader.Len() == 0 {
		b.releaseLocked()
	}
	return n, err
}

func (b *ReleaseOnEOFBody) Close() error {
	b.mu.Lock()
	defer b.mu.Unlock()
	b.releaseLocked()
	return nil
}

func (b *ReleaseOnEOFBody) releaseLocked() {
	if b.reserved != 0 {
		b.reader.Reset(nil) // 立即释放对 []byte 的引用，便于 GC
		b.pool.Unreserve(b.reserved)
		b.reserved = 0
	}
}
```

- **面试官常见追问**：
  - **追问 1**：探测结束删 map 时，为什么要先判断 `g.flights[key] == f`？→ 因为最后一个等待者取消时已经提前把老任务从 map 摘掉了，紧接着可能有新请求为同一个 key 建了新任务；老任务退出时不比对指针直接删，就会把正在跑的新任务误删掉。
  - **追问 2**：已知请求长度读满之后，为什么还要多探 1 个字节？→ 为了防止客户端实际发的数据比声明还长，多读 1 字节触发限流读取器返回超长错误，精准报 `413` 而不是静默截断。
- **避坑提醒**：绝对不能直接把第一个调用方的 `ctx` 传给后台探测，也不能忘了在释放额度时清空 `bytes.Reader` 对大字节切片的引用。

**Q14.11【实战·L4·Go后端】手撕核心状态与锁组件（Go）：实现一个按实例 ID 隔离、带引用计数回收、支持非阻塞尝试与防 `select` 取消误拿锁的细粒度锁，并结合白名单状态机写出正确的休眠流程。**

- **场景白话**：控制面管着几百个容器，每个实例操作耗时几十秒，不能一把全局锁锁死全站，要按实例 ID 隔离加锁，用完还得从 map 回收防内存泄漏，还要支持超时等待和非阻塞尝试。最后把这把锁和 5 态白名单状态机拼起来，守住休眠时不跟后台巡检打架的硬顺序。
- **边写边讲的思路**：
  1. **用 1 缓冲 channel 代替 `sync.Mutex`**：`sync.Mutex` 没法放进 `select` 里响应 `ctx` 超时取消；用容量为 1 的 channel 天然同时支持阻塞拿锁、非阻塞尝试和带超时等待。
  2. **堵死 `select` 双就绪误拿锁的隐蔽死锁**：如果锁刚好释放且 `ctx` 也刚好取消，Go 的 `select` 会随机二选一。万一选进了拿锁分支，必须立刻复查 `ctx.Err()`，一旦已取消立刻放锁再报错，否则这把锁就永久泄漏死锁了。
  3. **引用计数回收绝不能先减计数再放锁**：解锁必须**先读出 channel 释放锁，再减引用计数并在归零时删 map 项**，并套 `sync.Once` 防重复解锁。要是先删了 map 项还没放锁，后来的请求会建出一把新锁和老持锁者同时冲进临界区。
  4. **休眠三步硬顺序 + 放锁后再唤醒**：先摘除运维通道防复活，再拿单一真源白名单把数据库原子 CAS 改成已休眠，最后才调 K8s 缩容到 0（防止后台巡检反向拉回 1）；如果缩容报错需要主动唤醒巡检补尾，必须**先释放实例锁再发唤醒信号**，免得巡检醒来撞锁白跑一趟。

```go
package lifecycle

import (
	"context"
	"errors"
	"fmt"
	"sync"
)

// ==================== Part 1: KeyedLock ====================

type keyedEntry struct {
	held chan struct{}
	refs int
}

type KeyedLock struct {
	mu    sync.Mutex
	locks map[string]*keyedEntry
}

func NewKeyedLock() *KeyedLock {
	return &KeyedLock{locks: make(map[string]*keyedEntry)}
}

func (l *KeyedLock) acquire(id string) *keyedEntry {
	l.mu.Lock()
	defer l.mu.Unlock()
	op := l.locks[id]
	if op == nil {
		op = &keyedEntry{held: make(chan struct{}, 1)}
		l.locks[id] = op
	}
	op.refs++
	return op
}

func (l *KeyedLock) release(id string, op *keyedEntry) {
	l.mu.Lock()
	defer l.mu.Unlock()
	op.refs--
	if op.refs == 0 && l.locks[id] == op {
		delete(l.locks, id)
	}
}

func (l *KeyedLock) unlockFunc(id string, op *keyedEntry) func() {
	var once sync.Once
	return func() {
		once.Do(func() {
			<-op.held // 必须先释放信号量，再减引用计数！
			l.release(id, op)
		})
	}
}

func (l *KeyedLock) Lock(id string) func() {
	op := l.acquire(id)
	op.held <- struct{}{}
	return l.unlockFunc(id, op)
}

func (l *KeyedLock) TryLock(id string) (func(), bool) {
	op := l.acquire(id)
	select {
	case op.held <- struct{}{}:
		return l.unlockFunc(id, op), true
	default:
		l.release(id, op)
		return nil, false
	}
}

// Wait blocks until the lock is acquired or ctx is canceled.
// Even if both select cases are ready simultaneously, a canceled ctx never retains the lock.
func (l *KeyedLock) Wait(ctx context.Context, id string) (func(), error) {
	if err := ctx.Err(); err != nil {
		return nil, err
	}
	op := l.acquire(id)
	select {
	case op.held <- struct{}{}:
		if err := ctx.Err(); err != nil {
			l.unlockFunc(id, op)()
			return nil, err
		}
		return l.unlockFunc(id, op), nil
	case <-ctx.Done():
		l.release(id, op)
		return nil, ctx.Err()
	}
}

// ==================== Part 2: Whitelist FSM + Release CAS ====================

type Status string

const (
	StatusCreating Status = "creating"
	StatusRunning  Status = "running"
	StatusFailed   Status = "failed"
	StatusReleased Status = "released"
	StatusDeleting Status = "deleting"
)

var (
	ErrInvalidTransition = errors.New("fsm: state transition not allowed")
	ErrCASConflict       = errors.New("store: state or version conflict")
)

// 单一真源白名单：禁止业务层与 SQL 各写一套状态列表导致脱节
var allowedTransitions = map[Status]map[Status]bool{
	StatusCreating: {StatusRunning: true, StatusFailed: true, StatusDeleting: true},
	StatusRunning:  {StatusReleased: true, StatusFailed: true, StatusDeleting: true},
	StatusFailed:   {StatusCreating: true, StatusReleased: true, StatusDeleting: true},
	StatusReleased: {StatusCreating: true, StatusDeleting: true},
	StatusDeleting: {}, // 终态占位，仅允许清理完成后删除行
}

// ReleasableStatuses 导出给数据库条件更新，保证代码与 SQL 同源
func ReleasableStatuses() []Status {
	var out []Status
	for from, targets := range allowedTransitions {
		if targets[StatusReleased] {
			out = append(out, from)
		}
	}
	return out
}

type Store interface {
	GetStatus(ctx context.Context, id string) (Status, int64, error)
	// ConditionalRelease executes:
	// UPDATE containers SET status = 'released', version = version + 1
	// WHERE id = ? AND version = ? AND status IN (<allowed>)
	ConditionalRelease(ctx context.Context, id string, expectedVersion int64, allowed []Status) error
}

type IPCRegistry interface {
	Unregister(ctx context.Context, id string) error // 置防复活标记
}

type K8sScaler interface {
	ScaleZero(ctx context.Context, id string) error
}

type LifecycleService struct {
	locks  *KeyedLock
	store  Store
	ipc    IPCRegistry
	scaler K8sScaler
	wake   func(id string) // 释放锁后触发定向唤醒，避免干等周期巡检
}

func (s *LifecycleService) Release(ctx context.Context, id string) error {
	unlock, err := s.locks.Wait(ctx, id)
	if err != nil {
		return fmt.Errorf("acquire instance lock: %w", err)
	}
	releasedLock := false
	defer func() {
		if !releasedLock {
			unlock()
		}
	}()

	cur, ver, err := s.store.GetStatus(ctx, id)
	if err != nil {
		return err
	}
	if cur == StatusReleased {
		return nil // 幂等成功
	}
	if !allowedTransitions[cur][StatusReleased] {
		return fmt.Errorf("%w: %s -> %s", ErrInvalidTransition, cur, StatusReleased)
	}

	// Step 1: 先摘除运维通道，防止休眠期间继续收发或自动复活
	if err := s.ipc.Unregister(ctx, id); err != nil {
		return fmt.Errorf("ipc unregister: %w", err)
	}

	// Step 2: 必须先执行数据库白名单 CAS，再缩容到 0，防止后台巡检把副本修回 1
	if err := s.store.ConditionalRelease(ctx, id, ver, ReleasableStatuses()); err != nil {
		return fmt.Errorf("conditional release cas: %w", err)
	}

	// Step 3: 下发 K8s 缩容到 0（若此处网络失败，数据库已是 released，后台巡检会幂等补齐）
	scaleErr := s.scaler.ScaleZero(ctx, id)

	// 严格在释放实例锁后再发定向唤醒信号，防止后台巡检醒来撞锁白跑一趟
	unlock()
	releasedLock = true
	if scaleErr != nil {
		if s.wake != nil {
			s.wake(id)
		}
		return fmt.Errorf("scale zero (reconciler will converge): %w", scaleErr)
	}
	return nil
}
```

- **面试官常见追问**：
  - **追问 1**：如果第一步摘除运维通道成功了，紧接着第二步数据库 CAS 失败了，Worker 还在跑但通道断了怎么办？→ 因为数据库状态依然是运行中且没缩容，后台巡检看到“运行中但运维通道失联”，会自动重新建连自愈，不会留失联孤儿。
  - **追问 2**：解锁函数里为什么要套一层 `sync.Once`？→ 在提前解锁或把锁移交给后台协程的复杂路径里，多调一次解锁会直接把别人刚拿走的锁撬开或卡死，加上 `sync.Once` 就把双释放降级成了安全无操作。
- **避坑提醒**：千万别用 `sync.Map` 存一堆 `sync.Mutex` 只增不删导致内存泄漏，也绝不能先缩容到 0 再改数据库状态。

**Q14.12【实战·L4·后端】手撕核心事务组件（Python + SQLAlchemy）：实现一个高并发幂等记账函数（唯一键占位 + `SAVEPOINT` 并发建账 + 行级锁防更新丢失 + 显式舍入均价计算 + 事务提交后延迟发事件）。**

- **场景白话**：处理一笔股票或币种成交（含买卖和跨币种手续费），要求同笔成交并发重试绝不重复扣钱、同 key 换参数要报错、新账户首单并发在 PostgreSQL 里不把外层事务弄崩、老账户并发改余额不丢更新、均价计算精度严格可控，而且外部通知必须等数据库真正提交落盘后才发出。
- **边写边讲的思路**：
  1. **幂等占位加参数指纹**：事务一进来先用 `SAVEPOINT` 包裹插入幂等占位记录并刷盘抢唯一键；撞冲突时回滚子事务并回读，参数指纹对不上立刻抛冲突错，对得上直接幂等返回。
  2. **固定锁序加行锁 + `SAVEPOINT` 并发建账**：涉及多币种时按币种字典序先锁现金行、再锁持仓行，消灭死锁和更新丢失；遇到首次建行查不到记录时，用 `SAVEPOINT` 包住插入，并发撞键只回滚子事务再加行锁回读，不弄废外层 PG 事务。
  3. **定点舍入、均价口径与提交后发事件**：全用 `Decimal` 并按 8 位小数显式舍入；成交和手续费拆两条只追加流水，仅同币种手续费计入买入均价，卖出不改均价；事件先暂存在延迟发布器里，等外层 `commit` 成功后再统一发出（生产级演进直接同事务写发件箱表）。

```python
from __future__ import annotations

import hashlib
import json
from dataclasses import dataclass
from decimal import Decimal, ROUND_HALF_UP
from typing import Callable, Literal

from sqlalchemy import select
from sqlalchemy.exc import IntegrityError
from sqlalchemy.orm import Session

QUANT_8 = Decimal("0.00000001")
ZERO = Decimal("0")


def q8(value: Decimal) -> Decimal:
    return value.quantize(QUANT_8, rounding=ROUND_HALF_UP)


class LedgerError(Exception): ...
class IdempotencyConflictError(LedgerError): ...
class InsufficientBalanceError(LedgerError): ...
class InsufficientPositionError(LedgerError): ...


@dataclass(frozen=True)
class TradeFillCommand:
    account_id: str
    idempotency_key: str
    symbol: str
    side: Literal["BUY", "SELL"]
    quantity: Decimal
    price: Decimal
    trade_currency: str
    fee_amount: Decimal = ZERO
    fee_currency: str = ""

    def fingerprint(self) -> str:
        canonical = json.dumps(
            {
                "account_id": self.account_id,
                "symbol": self.symbol,
                "side": self.side,
                "quantity": str(q8(self.quantity)),
                "price": str(q8(self.price)),
                "trade_currency": self.trade_currency,
                "fee_amount": str(q8(self.fee_amount)),
                "fee_currency": self.fee_currency or self.trade_currency,
            },
            sort_keys=True,
            separators=(",", ":"),
        )
        return hashlib.sha256(canonical.encode("utf-8")).hexdigest()


@dataclass(frozen=True)
class FillResult:
    created: bool
    trade_entry_id: str


class DeferredEventPublisher:
    """Buffers domain events inside a DB transaction; publishes only after commit()."""

    def __init__(self, dispatch_fn: Callable[[dict], None]) -> None:
        self._dispatch = dispatch_fn
        self._pending: list[dict] = []

    def enqueue(self, event: dict) -> None:
        self._pending.append(event)

    def flush_after_commit(self) -> None:
        events, self._pending = self._pending, []
        for ev in events:
            self._dispatch(ev)

    def discard_on_rollback(self) -> None:
        self._pending.clear()


def _lock_or_create_cash(session: Session, account_id: str, currency: str):
    """Concurrently safe row-lock or SAVEPOINT-protected creation."""
    stmt = (
        select(CashBalance)
        .where(CashBalance.account_id == account_id, CashBalance.currency == currency)
        .with_for_update()
    )
    row = session.execute(stmt).scalar_one_or_none()
    if row is not None:
        return row

    try:
        with session.begin_nested():  # SQL SAVEPOINT: 冲突不破坏外层 PG 事务
            row = CashBalance(account_id=account_id, currency=currency, available=ZERO)
            session.add(row)
            session.flush()
    except IntegrityError:
        pass  # 并发事务刚刚建完该币种行，回退到 SAVEPOINT 后立即加行锁回读

    return session.execute(stmt).scalar_one()


def _lock_or_create_position(session: Session, account_id: str, symbol: str):
    stmt = (
        select(Position)
        .where(Position.account_id == account_id, Position.symbol == symbol)
        .with_for_update()
    )
    row = session.execute(stmt).scalar_one_or_none()
    if row is not None:
        return row

    try:
        with session.begin_nested():
            row = Position(account_id=account_id, symbol=symbol, quantity=ZERO, avg_cost=ZERO)
            session.add(row)
            session.flush()
    except IntegrityError:
        pass

    return session.execute(stmt).scalar_one()


def record_trade_fill(
    session: Session,
    cmd: TradeFillCommand,
    publisher: DeferredEventPublisher,
) -> FillResult:
    if cmd.quantity <= ZERO or cmd.price <= ZERO or cmd.fee_amount < ZERO:
        raise LedgerError("quantity/price must be positive and fee non-negative")

    fee_currency = cmd.fee_currency or cmd.trade_currency
    qty = q8(cmd.quantity)
    price = q8(cmd.price)
    notional = q8(qty * price)
    fee = q8(cmd.fee_amount)
    fp = cmd.fingerprint()

    # 1. 唯一键幂等占位 + 载荷指纹比对（SAVEPOINT 隔离并发撞键）
    try:
        with session.begin_nested():
            idem = LedgerIdempotency(
                account_id=cmd.account_id,
                idempotency_key=cmd.idempotency_key,
                payload_hash=fp,
            )
            session.add(idem)
            session.flush()
    except IntegrityError:
        existing = session.execute(
            select(LedgerIdempotency).where(
                LedgerIdempotency.account_id == cmd.account_id,
                LedgerIdempotency.idempotency_key == cmd.idempotency_key,
            )
        ).scalar_one()
        if existing.payload_hash != fp:
            raise IdempotencyConflictError(
                f"idempotency_key {cmd.idempotency_key} reused with different payload"
            )
        return FillResult(created=False, trade_entry_id=existing.trade_entry_id)

    # 2. 按固定字典序加行锁（现金 -> 持仓），杜绝死锁与 Lost Update
    currencies = sorted({cmd.trade_currency, fee_currency})
    cash_map = {ccy: _lock_or_create_cash(session, cmd.account_id, ccy) for ccy in currencies}
    pos = _lock_or_create_position(session, cmd.account_id, cmd.symbol)

    trade_cash = cash_map[cmd.trade_currency]
    fee_cash = cash_map[fee_currency]

    # 3. 强校验 + 现金与持仓投影更新（显式 quantize 计算 WAC）
    if cmd.side == "BUY":
        required_trade_cash = notional + (fee if fee_currency == cmd.trade_currency else ZERO)
        if trade_cash.available < required_trade_cash:
            raise InsufficientBalanceError("insufficient trade currency balance")
        if fee_currency != cmd.trade_currency and fee_cash.available < fee:
            raise InsufficientBalanceError("insufficient fee currency balance")

        trade_cash.available = q8(trade_cash.available - notional)
        if fee > ZERO:
            fee_cash.available = q8(fee_cash.available - fee)

        # 仅同币种手续费计入买入 WAC；显式 quantize 杜绝无限小数漂移
        old_cost = pos.quantity * pos.avg_cost
        added_cost = notional + (fee if fee_currency == cmd.trade_currency else ZERO)
        new_qty = q8(pos.quantity + qty)
        pos.avg_cost = q8((old_cost + added_cost) / new_qty)
        pos.quantity = new_qty
        cash_delta = -notional
    else:  # SELL
        if pos.quantity < qty:
            raise InsufficientPositionError("insufficient sellable position")
        if fee_currency != cmd.trade_currency and fee_cash.available < fee:
            raise InsufficientBalanceError("insufficient fee currency balance")
        if fee_currency == cmd.trade_currency and (trade_cash.available + notional) < fee:
            raise InsufficientBalanceError("insufficient balance to cover fee")

        trade_cash.available = q8(trade_cash.available + notional)
        if fee > ZERO:
            fee_cash.available = q8(fee_cash.available - fee)

        pos.quantity = q8(pos.quantity - qty)
        if pos.quantity == ZERO:
            pos.avg_cost = ZERO  # 卖出部分不改均价；全部清仓归零
        cash_delta = notional

    # 4. 追加只读审计流水（TRADE + FEE 分开记账）
    trade_entry = WalletLedgerEntry(
        account_id=cmd.account_id,
        idempotency_key=cmd.idempotency_key,
        entry_type="TRADE",
        symbol=cmd.symbol,
        currency=cmd.trade_currency,
        cash_delta=cash_delta,
        qty_delta=qty if cmd.side == "BUY" else -qty,
    )
    session.add(trade_entry)
    if fee > ZERO:
        session.add(
            WalletLedgerEntry(
                account_id=cmd.account_id,
                idempotency_key=cmd.idempotency_key,
                entry_type="FEE",
                symbol=cmd.symbol,
                currency=fee_currency,
                cash_delta=-fee,
                qty_delta=ZERO,
            )
        )
    session.flush()
    idem.trade_entry_id = trade_entry.id

    # 5. 注册提交后延迟发布（若改走生产级 Outbox，此处直接同事务写发件箱表）
    publisher.enqueue(
        {
            "event": "wallet.trade_filled",
            "account_id": cmd.account_id,
            "trade_entry_id": trade_entry.id,
            "symbol": cmd.symbol,
            "side": cmd.side,
        }
    )
    return FillResult(created=True, trade_entry_id=trade_entry.id)
```

- **面试官常见追问**：
  - **追问 1**：第一步撞唯一键去回读时，如果先占坑的并发事务还没提交，当前事务会不会查不到记录报错？→ PostgreSQL 遇唯一键冲突时会先阻塞等前一个事务结束：如果前一个提交了，在 `READ COMMITTED` 下回读必能看到；如果前一个回滚了，当前事务甚至不会报错而是直接插入成功。只有在更严的 `REPEATABLE READ` 下才可能看不到新提交行，需要按可重试竞态处理。
  - **追问 2**：如果数据库提交成功了，紧接着内存发布器发通知前进程崩了，事件不就丢了吗？→ 对，内存延迟发布只防“回滚发假通知”，防不住“提交后崩溃丢真通知”。生产级演进很简单：第 5 步直接把事件插进同库的发件箱表随账本一起提交，交给后台中继异步投递。
- **避坑提醒**：在 PostgreSQL 里千万别裸 `except IntegrityError` 不开 `SAVEPOINT`，也别在卖出时重算持仓均价或在 `commit` 前就往外发通知。
