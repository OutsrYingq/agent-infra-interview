# 2026 中大厂实习面试题库（Agent Infra / Go 后端 / AI 应用后端）

> 面向 **2026 年中大厂日常实习 / 暑期实习（Go 后端、Agent Infra、AI 全栈偏后端）** 的实战面试题库（**15 章 · 314 题 · 约 1.76 MB**）。
>
> 题库严格对照 **2026 年中大厂真实实习面经**，把**实习一面必考通用基本盘（Go/计网/OS/数据库索引/Redis/Kafka/Agent 通用高频/现场手撕）**与个人两大核心开源项目 **[`lorelum/agent-platform`](https://github.com/lorelum/agent-platform)**、**[`BqLee-AI/QuantAgent`](https://github.com/BqLee-AI/QuantAgent)** 的源码级演进深挖、生产排障和系统设计彻底打通。

---

## 一、2026 中大厂实习面试全景（按轮次刷题）

| 面试轮次 | 常见时长与考官 | 核心考法 | 本库对应必刷优先级 |
| --- | --- | --- | --- |
| **一面（技术初面）** | 45–60 min · 组内中高级工程师 | **基础八股（20–25 min）+ 项目浅挖（15 min）+ 手撕代码（15–20 min）** | **P0 必刷**：`ch01(1.6+1.1)` · `ch04(4.6+4.1)` · `ch06(6.6+6.1)` · `ch13` · `ch14` · `ch15` |
| **二面（技术深面 / TL 面）** | 45–60 min · 资深工程师 / 组长 | **项目深度连环拷打（30–40 min）+ 排障/场景延伸（10–15 min）+ 手撕（部分厂必考）** | **P1 核心护城河**：`ch07` · `ch08` · `ch09` · `ch12(押题表+快问)` · `ch02`/`ch03`/`ch05` |
| **三面（交叉 / 总监面）** | 45–60 min · 跨团队专家 / 主管 | **中型系统设计/架构演进 + 复杂故障排障 + 压力面真实性检验 + 技术视野** | **P2 冲高评级**：`ch10` · `ch11` · `ch12(压力面+反问)` |
| **HR 面** | 15–30 min · HRBP | **实习时长（通常要求 3–6 个月）、到岗时间、个人规划与团队匹配** | 核对可实习周期与 [ch12 Q12.22–Q12.23](./ch12-简历押题地图与压力面通关.md) |

---

## 二、题库数据分布（共 314 题）

| 题型 | 标签 | 考察重心 | 题量 | 占比 |
| --- | --- | --- | ---: | ---: |
| 原理深挖 | `【原理】` | 机制背后的 why、并发/隔离边界与量化 trade-off | 93 | 29.6% |
| 八股基础 | `【八股】` | 实习一面高频底层原理、协议规范与数据结构 | 78 | 24.8% |
| 工程与手撕实战 | `【实战】` | 20 道 15 分钟级现场手撕 + System Design 大题 | 42 | 13.4% |
| 场景排错 | `【排错】` | 给定一线报错/监控异常，按分层树定位根因与止血 | 36 | 11.5% |
| 品味判断 | `【品味】` | 选型审美、过度设计克制与源码真实局限自剖 | 31 | 9.9% |
| 开放追问 | `【开放】` | 项目叙事、压力面反杀、跨栈定位与演进判断 | 22 | 7.0% |
| 压力快问 | `【快问】` | 15 秒一针见血的高频封喉短答 | 12 | 3.8% |

**难度分布**：`L2` 74 题（23.6%，一面基本盘）/ `L3` 99 题（31.5%，二面核心）/ `L4` 135 题（43.0%，项目深挖与高阶）/ `L5` 6 题（1.9%，架构上限）。

**答案读法**：所有答案均按真实候选人开口讲述语域编写，**加粗句连读即为背诵骨架**——八股/原理题按「人话版 → 主线 → 补充弹药（勾连项目锚点）→ 及格线/加分/红旗」组织；项目深挖题（ch07–ch09）全部采用「遇到问题 → 初版翻车 → 最终方案与源码落点 → 诚实局限 → 实测成效 → 连环追问」的演进叙事；手撕题（ch15）附可直接手写且经 `go vet`/`go build` 校验的精简 Go 代码。

---

## 三、章节总目录（按实习备战优先级分组）

### 模块 A：实习一面通用基本盘 & 现场手撕（P0 必刷，防止一面翻车）

- **[ch13 · 实习一面基本盘：计网、操作系统与精简前端](./ch13-实习一面基本盘-计网与操作系统高频八股.md)**（20 题）— TCP 三次握手/四次挥手/`TIME_WAIT` 与 `CLOSE_WAIT`、滑动窗口与拥塞控制、HTTP/1.1→2→3(QUIC)、SSE/WS/长轮询、`select`/`poll`/`epoll`、进程线程协程、虚拟内存/TLB/零拷贝/Page Cache、死锁与 Linux 诊断命令；末尾附 **4 道精简全栈前端高频**（CORS/Cookie、React Hooks 闭包与 `useEffect` 竞态、SSE 流式渲染、OpenAPI 契约类型）。
- **[ch14 · 实习一面基本盘：Redis、Kafka 与高并发中间件](./ch14-实习一面基本盘-Redis与Kafka高并发中间件.md)**（20 题）— Redis 5 大结构与跳表/listpack、单线程快与 6.0+ 多线程、RDB/AOF/COW、过期与 LRU/LFU、穿透/击穿/雪崩、Cache Aside 双写一致、分布式锁与 Redlock、Redis+Lua 分布式限流（含 Agent Token 限流）、大/热 Key 治理；Kafka 百万吞吐、Rebalance、三端不丢失、幂等与积压止血；CAP/Raft/分布式 ID/负载均衡。
- **[ch15 · 2026 实习高频手撕代码与并发编程实战](./ch15-2026实习高频手撕代码与并发编程实战.md)**（20 题）— **8 道 Go 并发/工程高频手撕**（多协程交替打印、优雅关闭 Worker Pool、并发安全+TTL LRU Cache、令牌桶限流器、带退避抖动重试的 LLM/Tool 批量调用器、手写 `sync.Once` 与可重试版、有界阻塞队列、防 OOM 流式 SSE 增量解析器）+ **12 道大厂实习必考算法 Top 12**（K 个一组反转链表、合并 K 个有序链表、环形链表 II、滑窗最长无重复子串、三数之和、QuickSelect/TopK、二叉树层序与 LCA、岛屿数量、Agent DAG 拓扑排序与环检测、LIS、合并区间、Trie）。

### 模块 B：语言、存储、云原生、安全与 2026 AI Agent 硬核八股

- **[ch01 · Go 核心与高性能网络](./ch01-Go核心与高性能网络.md)**（28 题）— 含 **`1.6` 实习一面必考 Go 底层基础（Q1.23–Q1.28）**：TCMalloc 分级内存分配、Slice 1.18+ 扩容、Map 渐进扩容与 **Go 1.24 SwissTable**、`sync.Map`、`iface`/`eface` 与 typed-nil、`defer` 底层；以及 GMP/netpoller、GC 混合写屏障、逃逸分析与 `sync.Pool` 指针复用、`atomic.Pointer`、`httputil.ReverseProxy` 零缓冲 SSE 与空闲看门狗、自研 Singleflight、`os.Root`。
- **[ch04 · 数据库事务、索引引擎、SQLite WAL 与账本一致性](./ch04-数据库事务SQLite与账本一致性.md)**（26 题）— 含 **`4.6` 实习一面必考索引与引擎底层（Q4.21–Q4.26）**：B+ 树、聚簇/非聚簇与回表/覆盖索引/ICP、最左前缀与 7 类索引失效、**PostgreSQL MVCC/HOT/`VACUUM` vs MySQL InnoDB 对比**、Redo/Undo/Binlog 两阶段提交、`EXPLAIN ANALYZE` 慢查询优化；以及 SQLite WAL、PG `READ COMMITTED` Lost Update、`SAVEPOINT`、`Numeric(24,8)` 复式账本与 WAC、四层幂等、Outbox 与 Keyset 分页。
- **[ch06 · AI Native 工程与 Agent Infra 专题](./ch06-AI-Native工程与Agent-Infra专题.md)**（28 题）— 含 **`6.6` 2026 实习必考 Agent 通用高频（Q6.21–Q6.28）**：Agent vs Workflow vs Chatbot、ReAct/Plan-Execute 与长任务死循环治理、Context Engineering 与 Compaction、大规模 Tool Routing 与参数自愈、Agentic RAG vs `ripgrep`、Multi-Agent 编排边界、Agent Evals（`pass@k`/LLM-as-a-Judge/Trace）、**推理 Infra 必知常识（KV Cache / Prefix Caching / TTFT / TPOT / Continuous Batching / PagedAttention）**；以及 Harness、Prompt Caching、MCP 代理隔离、HITL 单调从严、网关热路径配额。
- **[ch02 · Linux 内核隔离与子进程治理](./ch02-Linux内核隔离与子进程治理.md)**（20 题）— Namespace/Cgroup、非特权 User Namespace、Bubblewrap/Landlock/容器/gVisor/microVM 谱系、容器内嵌套 bwrap 踩坑、`PR_SET_CHILD_SUBREAPER` + `waitid(WEXITED|WNOWAIT)` 防 PGID 复用误杀、`openat2` 防穿越、Two-Pass tar.gz 炸弹防护、`tmpfs` 凭据零落盘。
- **[ch03 · Kubernetes 编排、存储与调优](./ch03-Kubernetes编排存储与调优.md)**（20 题）— Level-triggered Reconciler、List-Watch/`410 Gone`/Bookmark、Deployment `Recreate` 与 RWO PVC 死锁、Projected Volume 与 `subPath` 破坏 Secret 热更、OCI Image Volume 只读零拷贝挂载、自研 `K8sRESTStore` 四大暗坑、累加 `NetworkPolicy` 核验、RKE2 启动调优。
- **[ch05 · 安全工程、零信任协议与 Python 后端底座](./ch05-安全工程零信任与Python后端底座.md)**（20 题）— TLS 1.3 mTLS 与 SPIFFE URI SAN、双 CA 单端口防跨 CA 身份冒充、双向 HMAC、V1→V2 Cookie/稳态 CSRF/RBAC、FastAPI 纯 ASGI 中间件淘汰 `BaseHTTPMiddleware`、分级背压异步观测与原子归档、YAML AST 脱敏与 Hook SHA-256 防 TOCTOU。

### 模块 C：简历项目源码级演进深挖（二面绝对主场）

- **[ch07 · 项目深挖（上）：Agent Platform 核心调度与安全桥接](./ch07-项目深挖-AgentPlatform核心调度与安全桥接.md)**（20 题）— 四层架构与基座/资产分离、三层创建幂等与跨存储 Secret 补偿、5 态 FSM（含 `ready_timeout` 真实事故）、单一 Reconciler + 实例锁 + `wakeInbox`、`Provision`/`Resume` 隔离、`Release` 硬顺序与两阶段 `Purge`、配置分发锁移交与 YAML AST 脱敏、Go-TS 代际通道与热轮换、Central Paseo + `worker-bridge` + OCI 瘦身、双 CA mTLS + Credit 背压 WS + 500 轮零泄漏压测。
- **[ch08 · 项目深挖（下）：Agent Platform 任务引擎与 LLM 网关](./ch08-项目深挖-AgentPlatform任务引擎与LLM网关.md)**（18 题）— 三类触发源、目录占位与严禁跨实例重放、流式 MCP 代理、单任务读写分离工具沙箱池（33.8s→1.17s）、增量事件流与双层长轮询（-98.9% / 21.9×）、一次性任务 NetworkPolicy 核验与 178B tgz 案例、单向控制 + 双向 HMAC + Collector 采证（Pi 启动 29s→8s）、纯 Go 零依赖三入口 LLM 网关（11MB / 4.3 万 QPS / 5,000 SSE / `X-Gateway-Instance-Id` 防重启配额重置）、压测口径与局限反思。
- **[ch09 · 项目深挖：QuantAgent 账本、审批与观测底座](./ch09-项目深挖-QuantAgent账本审批与观测底座.md)**（18 题）— 后端边界与 `requires_interrupt=False`、7 表虚盘钱包快照与只追加流水、单事务唯一键占位 + `SAVEPOINT` 并发建账、定点精度与跨币种手续费 WAC 隔离、单调从严 HITL 引擎与防插件意图注入、Fail-Closed `PolicyGate`、`FOR UPDATE` + 延迟发布 + 三层脱敏 + Keyset 游标分页、纯 ASGI 中间件与分级背压观测，以及**三大模块源码级真实缺口诚实自剖**。

### 模块 D：生产排障、系统设计与实习通关攻略（二面尾声 & 三面冲高评）

- **[ch10 · 生产实践与硬核排障剧本](./ch10-生产实践与硬核排障剧本.md)**（20 题）— 20 个贴合栈内架构的真实一线排障树（RWO `Multi-Attach`、bwrap 降级、Secret `subPath`、Watch 410、网关 OOM、5000 SSE 泄漏、僵尸进程与 PGID 误杀、SQLite `SQLITE_BUSY`、PG `aborted` + Lost Update、审批幽灵通知、FastAPI SSE 缓冲、磁盘抖动拖死事件循环、L5 复合三联症等）。
- **[ch11 · Agent Infra 与后端系统设计大题](./ch11-Agent-Infra与后端系统设计大题.md)**（12 题）— 9 道系统设计与架构演进题（千级并发 Agent 沙箱平台、5 万 QPS LLM 网关、Exactly-Once 任务引擎、高并发 ACID 账本、HITL + Outbox、零阻塞观测、异构配置治理、增量推送网关、单副本 SQLite 平滑迁多副本 PG）+ 3 道项目源码级核心手撕（Go `AdmissionSingleflight`、`KeyedLock`+FSM CAS、Python 并发幂等记账）。
- **[ch12 · 简历押题地图与压力面通关](./ch12-简历押题地图与压力面通关.md)**（24 题）— **章首「9 条简历 Bullet + 10 组实测数字逐句防穿帮映射表」** + 8 道压力面灵魂拷问（大三被疑 AI 写代码、为何用 SQLite、为何自研网关、压测口径、QuantAgent 分工等）+ 12 道 15 秒必杀快问 + 行为面故事、分团队反问清单与实习 3/7/14 天突击路线。

---

## 四、按目标实习岗位的刷题路线

| 目标实习岗位 | 一面保命必刷（P0） | 二面拉开差距（P1） | 三面冲高定级（P2） |
| --- | --- | --- | --- |
| **Go 核心后端实习**（字节/腾讯/美团/快手） | `ch01(1.6+1.1)` + `ch13(13.1–13.2)` + `ch14` + `ch04(4.6+4.1)` + `ch15` | `ch07` + `ch08(8.11–8.16)` + `ch12(押题表+压力面)` | `ch10(10.6–10.12)` + `ch11(Q11.2/Q11.9–Q11.11)` |
| **Agent Infra / AI 平台实习**（字节豆包/阿里通义/腾讯/MiniMax/智谱） | `ch06(6.6+6.1)` + `ch01(1.6+1.1)` + `ch13(13.1–13.2)` + `ch15(Q15.1–Q15.8/Q15.17)` | `ch07` + `ch08` + `ch02` + `ch03` + `ch12` | `ch10` + `ch11(Q11.1–Q11.3/Q11.7–Q11.9)` |
| **AI 应用后端 / AI 全栈实习** | `ch06(6.6+6.1)` + `ch04(4.6+4.1)` + `ch05(5.1–5.9)` + `ch13(含13.3精简前端)` + `ch14` + `ch15` | `ch09` + `ch07(Q7.1–Q7.4)` + `ch12` | `ch10(10.12–10.19)` + `ch11(Q11.4–Q11.6/Q11.12)` |
