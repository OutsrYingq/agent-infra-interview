# Agent Infra & 后端方向个人专属面试题库

> 面向 **Agent 全栈（后端方向）/ Agent Infra** 岗位的实战面试题库（**12 章 · 234 题 · 约 1.28 MB**），深度结合个人两大核心开源项目 **[`lorelum/agent-platform`](https://github.com/lorelum/agent-platform)** 与 **[`BqLee-AI/QuantAgent`](https://github.com/BqLee-AI/QuantAgent)** 的真实源码、ADR 决策、架构边界与实测数据编写。
>
> 覆盖 **Go / Linux 隔离 / Kubernetes / 数据库事务与账本 / 零信任安全 / Python FastAPI / Agent Infra 基础设施** 全栈后端方向，采用候选人视角分层答法与项目演进叙事体系，与源码和实测数据逐一对齐。

---

## 一、题库设计体系

### 1. 题型分布（共 234 题）

| 题型 | 标签 | 考察重心 | 题量 | 占比 |
| --- | --- | --- | ---: | ---: |
| 原理深挖 | `【原理】` | 机制背后的 why、并发/隔离边界与量化 trade-off | 81 | 34.6% |
| 八股基础 | `【八股】` | 稳定的底层原理、协议规范与工程判据 | 41 | 17.5% |
| 场景排错 | `【排错】` | 给定一线报错/监控异常，按分层树定位根因与止血 | 32 | 13.7% |
| 品味判断 | `【品味】` | 选型审美、过度设计克制与真实局限自剖（无唯一解） | 27 | 11.5% |
| 开放追问 | `【开放】` | 项目叙事、压力面反杀、跨栈定位与演进判断 | 22 | 9.4% |
| 工程实战 | `【实战】` | System Design 大题 + 结合项目核心模块的白板手撕 | 19 | 8.1% |
| 压力快问 | `【快问】` | 15 秒一针见血的高频封喉短答 | 12 | 5.1% |

**难度分布**：`L2` 22 题（9.4%）/ `L3` 71 题（30.3%）/ `L4` 135 题（57.7%）/ `L5` 6 题（2.6%），火力集中在能打穿一线大厂校招 SP/SSP 与 1–3 年 Agent Infra / Go 后端面的 `L3–L4` 区间。

**面试官视角覆盖**：`【安全】`（56）· `【架构】`（52）· `【Go后端】`（49）· `【云原生】`（25）· `【平台】`（21）· `【后端】`（13）· `【综合】`（13）· `【AI工程】`（5）。

### 2. 答案结构与读法

所有答案均按**真实候选人开口讲述**的语域编写，**加粗句连读即可形成背诵骨架**，细节按追问深度分层展开：

- **八股 / 原理题**：
  - **人话版**：2–3 句面试现场能直接脱口而出的核心结论。
  - **主线（照这条线讲）**：3–5 条编号论点，每条以加粗结论句开头，附 1–3 句机制解释。
  - **补充弹药（追问再掏）**：精准勾连 `Agent Platform` / `QuantAgent` 里的真实落地、源码细节或边界反例。
  - **及格线 / 加分 / 红旗**：明确面试官打分刻度与踩雷区。
- **项目深挖题（ch07–ch09）**：一律用**演进叙事**而非干巴巴的设计说明书——`人话版 → 遇到的问题 → 最初方案与翻车症状 → 换成的方案与源码落点 → 优势与诚实局限 → 实测成效 → 面试官连环追问（2–3 跳）`。
- **排障与系统设计题（ch10–ch11）**：带**「场景白话」**与具体日志/告警现象，按「第 0 步止血/取证 → 分层排查树 → 根因与长治」或「分层骨架 → 核心取舍 → 追问链」展开。
- **每章章首**配备「简历对应锚点」与「术语白话速查」。

---

## 二、章节总目录

### 模块 A：硬核后端与 Agent Infra 八股面（ch01–ch06 · 122 题）

- **[ch01 · Go 核心与高性能网络](./ch01-Go核心与高性能网络.md)**（22 题）— GMP/netpoller、GC 混合写屏障、逃逸分析与 `sync.Pool` 指针复用、`atomic.Pointer` 无锁快照、`context.WithoutCancel`/`AfterFunc`、`httputil.ReverseProxy` 零缓冲 SSE 与空闲看门狗、Transport 剥 `X-Forwarded-*`、自研带 waiter 取消的 Singleflight、锁移交后台 goroutine、`os.Root`、纯标准库零依赖选型。
- **[ch02 · Linux 内核隔离与子进程治理](./ch02-Linux内核隔离与子进程治理.md)**（20 题）— Namespace/Cgroup、非特权 User Namespace、Bubblewrap/Landlock/容器/gVisor/microVM 谱系、容器内嵌套 bwrap 踩坑（`hostUsers: false` + `procMount: Unmasked`）、`PR_SET_CHILD_SUBREAPER` + `Setpgid` + `waitid(WEXITED|WNOWAIT)` 防 PGID 复用误杀、`openat2(RESOLVE_BENEATH|RESOLVE_NO_SYMLINKS)` 与 `/proc/self/fd` 防 TOCTOU、Two-Pass tar.gz 炸弹防护、`tmpfs` 内存盘凭据零落盘。
- **[ch03 · Kubernetes 编排、存储与调优](./ch03-Kubernetes编排存储与调优.md)**（20 题）— Level-triggered Reconciler、List-Watch 与 `resourceVersion`/`410 Gone`/Bookmark、Deployment `Recreate` 与 RWO PVC 死锁、Projected Volume 与 `subPath` 破坏 Secret 热更新、OCI Image Volume 只读零拷贝挂载、自研零依赖 `K8sRESTStore` 四大暗坑、累加放行 `NetworkPolicy` 准入核验、RKE2 高密调度与启动耗时调优。
- **[ch04 · 数据库事务、SQLite WAL 与账本一致性](./ch04-数据库事务SQLite与账本一致性.md)**（20 题）— SQLite WAL 读写并发与 Checkpoint、PostgreSQL MVCC 与 `READ COMMITTED` Lost Update、`SELECT ... FOR UPDATE` vs CAS、PG `aborted` 事务态与 `SAVEPOINT`（`begin_nested()`）、`Numeric(24,8)` 定点精度、复式记账与只追加流水分离、跨币种手续费与 WAC 建模、分布式四层幂等、跨存储补偿与 Outbox、Keyset 游标分页消 N+1。
- **[ch05 · 安全工程、零信任协议与 Python 后端底座](./ch05-安全工程零信任与Python后端底座.md)**（20 题）— TLS 1.3 mTLS 与 SPIFFE URI SAN、双 CA 单端口防跨 CA 身份冒充（`VerifyConnection` 单 Root Pool 重验）、双向 HMAC-SHA256 与常量时间比较、无状态 V1→V2 双过期 Cookie Session + 稳态 CSRF + 能力级 RBAC、FastAPI 纯 ASGI 中间件淘汰 `BaseHTTPMiddleware`、分级背压异步观测与 `os.kill(pid, 0)` 原子归档、`*yaml.Node` AST 脱敏与 Hook SHA-256 防 TOCTOU。
- **[ch06 · AI Native 工程与 Agent Infra 专题](./ch06-AI-Native工程与Agent-Infra专题.md)**（20 题）— Agent Harness 与可治理执行单元、Prompt Caching 工程约束、MCP（stdio / Streamable HTTP / SSE）代理与密钥隔离、模型上下文不是安全边界、Prompt Injection 与 HITL 单调从严、OpenAI/Anthropic 协议透传差异、常驻交互 vs 一次性任务负载模型、有副作用 Exactly-Once 禁跨实例重放、网关热路径零回查配额与防重启逃逸、协商式增量事件流。

### 模块 B：简历项目演进深挖（ch07–ch09 · 56 题）

- **[ch07 · 项目深挖（上）：Agent Platform 核心调度与安全桥接](./ch07-项目深挖-AgentPlatform核心调度与安全桥接.md)**（20 题）— 四层架构与基座/资产分离、三层创建幂等与跨存储 Secret 补偿、5 态白名单 FSM 与 `ready_timeout` 真实事故、单一 Reconciler + 实例细粒度锁 + `wakeInbox`、`Provision`/`Resume` 严隔离、`Release` 硬顺序与两阶段 `Purge`、配置分发锁移交与 YAML AST 脱敏、Go-TS 代际通道与 make-before-break 密钥热轮换、Central Paseo + `worker-bridge` + OCI 卷瘦身、双 CA mTLS + Credit 背压 WS + 500 轮零泄漏进程回收。
- **[ch08 · 项目深挖（下）：Agent Platform 任务引擎与 LLM 网关](./ch08-项目深挖-AgentPlatform任务引擎与LLM网关.md)**（18 题）— 三类触发源统一收口、目录即持久占位与严禁跨实例重放、流式 MCP 安全代理、单任务读写分离工具沙箱池（33.8s→1.17s）、协商式增量事件流与双层长轮询（-98.9% / 21.9×）、一次性任务默认拒绝 NetworkPolicy 累加核验与无网探针、178B 恶意 tar.gz 案例与 Two-Pass 解包回滚、单向控制 + 双向 HMAC + Collector 采证（Pi 启动 29s→8s）、纯 Go 零依赖三入口 LLM 网关（11MB / 4.3 万 QPS / 5,000 SSE 热更零断连 / `X-Gateway-Instance-Id` 防重启重置配额）、压测口径拆解与全项目局限反思。
- **[ch09 · 项目深挖：QuantAgent 账本、审批与观测底座](./ch09-项目深挖-QuantAgent账本审批与观测底座.md)**（18 题）— 后端边界与 `requires_interrupt=False` 收口决策、7 表虚盘钱包快照与只追加流水分离、单事务唯一键抢占 + `SAVEPOINT` 并发建账、定点精度与跨币种手续费 WAC 隔离、`WalletFacts` 与 Alpaca 双门禁 E2E、三维度单调从严 HITL 引擎、聊天文本升级 + 剥离插件意图注入 + Fail-Closed `PolicyGate`、`FOR UPDATE` + 延迟发布 + 三层脱敏 + 游标分页、API 安全底座 + 纯 ASGI 中间件 + 分级背压异步观测与原子归档，以及**三大模块源码级真实缺口诚实自剖与演进路线**。

### 模块 C：生产排障、系统设计与面试通关（ch10–ch12 · 56 题）

- **[ch10 · 生产实践与硬核排障剧本](./ch10-生产实践与硬核排障剧本.md)**（20 题）— 20 个贴合个人技术栈的真实生产故障树：RWO PVC `Multi-Attach` 死锁、容器内 bwrap 权限降级、Secret 轮换 `subPath` 不生效、累加 NetworkPolicy 漏出网、K8s Watch 410 与退避漂移、网关 OOM 与重启配额重置、5000 SSE 泄漏、僵尸进程与 PGID 误杀、TCP 半帧撕裂、SQLite `SQLITE_BUSY`、PG `aborted` + Lost Update、审批幽灵通知与终态覆写、178B tar.gz 炸弹、FastAPI `BaseHTTPMiddleware` 破坏 SSE/日志、磁盘抖动直写拖垮事件循环、以及 L5 复合三联症。
- **[ch11 · Agent Infra 与后端系统设计大题](./ch11-Agent-Infra与后端系统设计大题.md)**（12 题）— 9 道终面 30–45 分钟级 System Design（千级并发 Agent 沙箱平台、5 万 QPS LLM 网关、Exactly-Once 自主任务引擎、高并发 ACID 账本风控、HITL 审批与 Outbox 审计、零阻塞分级背压观测、异构配置与 Hook 治理、增量推送网关、单副本 SQLite 平滑迁多副本 PG + 多集群）+ 3 道简历核心源码级白板手撕题（Go `AdmissionSingleflight` + 内存封顶体包装器、Go `KeyedLock` + FSM `Release` CAS、Python/SQLAlchemy 高并发幂等记账）。
- **[ch12 · 简历押题地图与压力面通关](./ch12-简历押题地图与压力面通关.md)**（24 题）— **章首附「9 条简历 Bullet + 10 组实测数字逐句防穿帮映射表」** + 8 道压力面灵魂拷问（本科在读被疑 AI 糊代码、为何用 SQLite、为何自研网关、为何选 Bubblewrap、压测口径、QuantAgent 职责切分等）+ 12 道 15 秒极速快问快答 + 行为面排障故事模板、分团队高质量反问清单与 3/7/14 天突击刷题路线。

---

## 三、按目标岗位的刷题路径建议

| 目标岗位 / 面试阶段 | 核心必刷章节 | 重点关注 |
| --- | --- | --- |
| **考前 48 小时极速复盘** | `ch12`（押题表 + 压力面 + 快问）+ `ch07` Q7.1/Q7.4 + `ch09` Q9.1/Q9.7/Q9.12 | 把 30 秒/3 分钟叙事、10 组数字口径和诚实局限烂熟于心 |
| **Agent Infra / 平台工程一面–三面** | `ch07` → `ch08` → `ch02` → `ch03` → `ch06` → `ch10` → `ch11` | 沙箱隔离、子进程回收、LLM 网关、Exactly-Once 任务流与 K8s 调优 |
| **Go 核心后端 / 云原生开发** | `ch01` → `ch03` → `ch04` → `ch07` → `ch08` → `ch10` → `ch11`（Q11.10–Q11.11） | Go 并发与网络底层、SQLite/PG 事务与锁、手撕并发组件 |
| **AI 应用后端 / 金融风控后端** | `ch04` → `ch05` → `ch06` → `ch09` → `ch10`（10.3–10.4）→ `ch11`（Q11.4–Q11.6/Q11.12） | ACID 复式账本、HITL 单调从严审批、FastAPI 纯 ASGI 与分级背压观测 |
| **终面 / 架构师加面 / 压力面** | `ch11` + `ch12` + `ch07/ch08/ch09` 局限与演进题 | 架构取舍成本账、单副本迁多副本平滑演进、坦诚承认边界 |
