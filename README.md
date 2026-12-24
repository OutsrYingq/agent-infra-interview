# 2026 中大厂实习面试题库（Agent Infra / Go 后端 / AI 应用后端）

> 面向 **2026 年中大厂日常实习 / 暑期实习（Go 后端、Agent Infra、AI 全栈偏后端）** 的实战面试题库（**15 章 · 285 题 · 约 1.60 MB**）。
>
> 全库按真实实习面试从 **一面基本盘与手撕（ch01–ch05）→ AI Agent 与云原生安全专项（ch06–ch09）→ 个人两大项目源码级深挖（ch10–ch12）→ 生产排障、系统设计与压力面通关（ch13–ch15）** 顺排，经跨章去重瘦身，每章均按**先易后难、从一面基础到二面原理**编排，顺着目录从第 1 章刷到第 15 章即可。
>
> 项目锚点基于个人两大开源项目 **[`lorelum/agent-platform`](https://github.com/lorelum/agent-platform)** 与 **[`BqLee-AI/QuantAgent`](https://github.com/BqLee-AI/QuantAgent)** 的真实源码、ADR 与实测基准。

---

## 一、2026 中大厂实习面试全景（按轮次刷题）

| 面试轮次 | 常见时长与考官 | 核心考法 | 本库对应必刷章节 |
| --- | --- | --- | --- |
| **一面（技术初面）** | 45–60 min · 组内中高级工程师 | **基础八股（20–25 min）+ 项目浅挖（15 min）+ 手撕代码（15–20 min）** | **第一阶段**：`ch01` · `ch02` · `ch03` · `ch04` · `ch05` + `ch06(6.1)` |
| **二面（技术深面 / TL 面）** | 45–60 min · 资深工程师 / 组长 | **项目深度连环拷打（30–40 min）+ 排障/场景延伸（10–15 min）+ 手撕** | **第二、三阶段**：`ch06`–`ch12` + `ch15(押题表+快问)` |
| **三面（交叉 / 总监面）** | 45–60 min · 跨团队专家 / 主管 | **中型系统设计/架构演进 + 复杂故障排障 + 压力面真实性检验 + 技术视野** | **第四阶段**：`ch13` · `ch14` · `ch15(压力面+反问)` |
| **HR 面** | 15–30 min · HRBP | **实习时长（通常要求 3–6 个月）、到岗时间、个人规划与团队匹配** | 核对可实习周期与 [ch15 Q15.22–Q15.23](./ch15-简历押题地图与压力面通关.md) |

---

## 二、章节总目录（从 ch01 顺刷到 ch15，零重复、先易后难）

### 第一阶段 · 实习一面通用基本盘 & 现场手撕（ch01–ch05 · 106 题 · P0 必刷）

- **[ch01 · Go 语言底层与高并发网络](./ch01-Go语言底层与高并发网络.md)**（24 题）— `1.1` 一面必考基础（TCMalloc 分级内存分配、Slice 1.18+ 扩容、Map 渐进扩容与 **Go 1.24 SwissTable**、`sync.Map`、`iface`/`eface` 与 typed-nil、`defer`）→ `1.2` 并发与 GC（GMP/netpoller、三色标记混合写屏障、逃逸分析/`sync.Pool`、`channel`/`Mutex`/`atomic.Pointer`/`context`/`happens-before`）→ `1.3–1.4` 高性能代理（零缓冲 SSE、空闲看门狗、`X-Forwarded-*` 剥离时机、自研 Singleflight、`os.Root`、`select` 双就绪排错）。
- **[ch02 · 计算机网络、操作系统与精简前端](./ch02-计算机网络与操作系统高频八股.md)**（20 题）— `2.1` 计网（TCP 三次握手/四次挥手/`TIME_WAIT` 与 `CLOSE_WAIT`、滑动窗口与拥塞控制、HTTP/1.1→2→3(QUIC)、输入 URL 全链路、SSE/WS/长轮询、HTTPS、`select`/`poll`/`epoll`、端口/fd 耗尽排错）→ `2.2` OS（进程线程协程、IPC、虚拟内存/TLB/零拷贝/Page Cache、死锁与 Linux 诊断命令）→ `2.3` **4 道精简全栈前端高频**（CORS/Cookie、React Hooks 闭包与 `useEffect` 竞态、SSE 流式渲染、OpenAPI 契约类型）。
- **[ch03 · 数据库索引引擎、SQLite WAL 与账本一致性](./ch03-数据库索引引擎与事务一致性.md)**（22 题）— `3.1` 一面必考索引与引擎（B+ 树、聚簇/非聚簇与回表/覆盖索引/ICP、最左前缀与 7 类索引失效、**PostgreSQL MVCC/HOT/`VACUUM` vs MySQL InnoDB 对比**、Redo/Undo/Binlog 2PC、`EXPLAIN ANALYZE` 调优）→ `3.2–3.4` 事务隔离与锁、SQLite WAL、`SAVEPOINT`、`Numeric(24,8)` 复式账本与 WAC、四层幂等、跨存储补偿/Outbox 与 Keyset 分页。
- **[ch04 · Redis、Kafka 与高并发中间件](./ch04-Redis与Kafka高并发中间件.md)**（20 题）— `4.1` Redis（五大结构与跳表/listpack、单线程快与 6.0+ 多线程、RDB/AOF/COW、过期与 LRU/LFU、穿透/击穿/雪崩、Cache Aside 双写一致、分布式锁、Redis+Lua 分布式限流、主从/哨兵/Cluster、大/热 Key 与“何时不引 Redis”品味）→ `4.2` Kafka（百万吞吐、Rebalance、三端不丢失、幂等与顺序消费、积压止血、MQ 选型与重试风暴）→ `4.3` CAP/Raft/分布式 ID/负载均衡。
- **[ch05 · 2026 实习高频手撕代码与并发编程实战](./ch05-2026实习高频手撕代码与并发编程.md)**（20 题，全部 20 份 Go 代码均经 `go vet`/`go build` 校验）— `5.1` **8 道 Go 并发/工程高频**（多协程交替打印、优雅关闭 Worker Pool、并发安全+TTL LRU Cache、令牌桶限流器、带退避抖动重试的 LLM/Tool 批量调用器、手写 `sync.Once` 与可重试版、有界阻塞队列、防 OOM 流式 SSE 解析器）→ `5.2` **12 道大厂实习算法 Top 12**（K 个一组反转链表、合并 K 个有序链表、环形链表 II、滑窗最长无重复子串、三数之和、QuickSelect/TopK、二叉树层序与 LCA、岛屿数量、**Agent DAG 拓扑排序与环检测**、LIS、合并区间、Trie）。

### 第二阶段 · 2026 AI Agent 与云原生安全硬核专项（ch06–ch09 · 69 题）

- **[ch06 · AI Agent 工程与大模型推理基础](./ch06-AI-Agent工程与大模型推理基础.md)**（20 题）— `6.1` **2026 实习必考通用高频**（Agent vs Workflow vs Chatbot、ReAct/Plan-Execute 与长任务死循环治理、Context Engineering 与 Compaction、大规模 Tool Routing 与参数自愈、Agentic RAG vs `ripgrep`、Multi-Agent 编排边界、Agent Evals `pass@k`/LLM-as-a-Judge/Trace、**KV Cache / Prefix Caching / TTFT / TPOT / Continuous Batching / PagedAttention**）→ `6.2–6.3` Agent Harness、Prompt Caching、MCP、模型上下文非安全边界、Prompt Injection 与 HITL 单调从严、OpenAI/Anthropic 协议差异、双负载沙箱形态与 AI-Native 工程品味。
- **[ch07 · Linux 内核隔离与子进程治理](./ch07-Linux内核隔离与子进程治理.md)**（17 题）— Namespace/Cgroup、非特权 User Namespace、Bubblewrap/Landlock/容器/gVisor/microVM 谱系、容器内嵌套 bwrap 踩坑、`PR_SET_CHILD_SUBREAPER` + `waitid(WEXITED|WNOWAIT)` 防 PGID 复用误杀、`openat2` 防穿越与 TOCTOU、tar.gz 炸弹与 `tmpfs` 零落盘、三层分层沙箱与多租户 SaaS 演进。
- **[ch08 · Kubernetes 编排、存储与调优](./ch08-Kubernetes编排存储与调优.md)**（15 题）— Level-triggered Reconciler、List-Watch/`410 Gone`/Bookmark、Deployment `Recreate` 与 RWO PVC 死锁、PVC `Retain` 恢复、Projected Volume 与 `subPath` 破坏 Secret 热更、累加 `NetworkPolicy`、Pod Security 基线、OCI Image Volume 只读零拷贝挂载、单写者调度与 `wakeInbox`、RKE2 启动调优、密钥热轮换与多集群演进。
- **[ch09 · 安全工程、零信任协议与 Python 后端底座](./ch09-安全工程零信任与Python后端底座.md)**（17 题）— TLS 1.3 mTLS 与 SPIFFE URI SAN、双 CA 单端口防跨 CA 身份冒充（`VerifyConnection` 单 Root Pool 重验）、双向 HMAC 与常量时间比较、V1→V2 双过期无状态 Cookie + 稳态 CSRF + 能力级 RBAC、Python GIL/`asyncio`/ASGI、纯 ASGI 中间件淘汰 `BaseHTTPMiddleware`、分级背压异步观测、YAML AST 脱敏、Webhook 防 SSTI、Hook SHA-256 防 TOCTOU。

### 第三阶段 · 简历项目源码级演进深挖（ch10–ch12 · 54 题 · 二面绝对主场）

- **[ch10 · 项目深挖（上）：Agent Platform 核心调度与安全桥接](./ch10-项目深挖-AgentPlatform核心调度与安全桥接.md)**（20 题）— 30 秒/3 分钟叙事与四层架构、基座/资产分离与原生语义解耦、三层创建幂等与跨存储 Secret 补偿、5 态白名单 FSM 与 `ready_timeout` 真实事故、单一 Reconciler + 实例细粒度锁 + `wakeInbox`、`Provision`/`Resume` 严隔离、`Release` 硬顺序与两阶段 `Purge`、配置分发锁移交与 YAML AST 脱敏、Go-TS 代际通道与 make-before-break 热轮换、Central Paseo + `worker-bridge` + OCI 瘦身、双 CA mTLS + Credit 背压 WS + 500 轮零泄漏进程回收。
- **[ch11 · 项目深挖（下）：Agent Platform 任务引擎与 LLM 网关](./ch11-项目深挖-AgentPlatform任务引擎与LLM网关.md)**（16 题）— API/Cron/Webhook 三触发源、目录即持久占位与严禁跨实例重放、流式 MCP 代理脱敏、单任务读写分离工具沙箱池（33.8s→1.17s）、协商式增量事件流与双层长轮询（-98.9% / 21.9×）、一次性任务默认拒绝 NetworkPolicy 核验与 178B tgz 案例、单向控制 + 双向 HMAC + Collector 采证（Pi 启动 29s→8s）、纯 Go 零依赖三入口 LLM 网关（11MB / 4.3 万 QPS / 5,000 SSE / 手写 `K8sRESTStore` / `X-Gateway-Instance-Id` 防重启配额重置）与全项目真实局限反思。
- **[ch12 · 项目深挖：QuantAgent 账本、审批与观测底座](./ch12-项目深挖-QuantAgent账本审批与观测底座.md)**（18 题）— 后端边界与 `requires_interrupt=False` 收口、7 表虚盘钱包快照与只追加流水、单事务唯一键占位 + `SAVEPOINT` 并发建账、定点精度与跨币种手续费 WAC 隔离、单调从严 HITL 引擎与防插件意图注入、Fail-Closed `PolicyGate`、`FOR UPDATE` + 提交后延迟发布 + 三层脱敏 + Keyset 游标分页、API 安全底座 + 纯 ASGI 中间件 + 分级背压观测与原子归档，以及**三大模块源码级真实缺口诚实自剖**。

### 第四阶段 · 生产排障、系统设计与实习通关（ch13–ch15 · 56 题 · 全库排障总汇 + 三面冲高评）

- **[ch13 · 生产实践与硬核排障剧本](./ch13-生产实践与硬核排障剧本.md)**（20 题）— 全库所有一线生产故障树统一收口：RWO `Multi-Attach`、bwrap 降级、Secret `subPath`、累加 NetworkPolicy 漏出网、Watch 410、网关 OOM 与重启配额重置、5000 SSE 泄漏、僵尸进程与 PGID 误杀、TCP 半帧撕裂、Release 拉起与 FSM 卡死、SQLite `SQLITE_BUSY`、PG `aborted` + Lost Update、审批幽灵通知与终态覆写、178B tar.gz 炸弹、FastAPI `BaseHTTPMiddleware` 破坏 SSE/日志、磁盘抖动直写拖垮事件循环、以及 L5 上线复合三联症。
- **[ch14 · Agent Infra 与后端系统设计大题](./ch14-Agent-Infra与后端系统设计大题.md)**（12 题）— 9 道系统设计与架构演进题（千级并发 Agent 沙箱平台、5 万 QPS LLM 网关、Exactly-Once 任务引擎、高并发 ACID 账本、HITL + Outbox、零阻塞观测、异构配置治理、增量推送网关、单副本 SQLite 平滑迁多副本 PG）+ 3 道简历核心源码手撕题（Go `AdmissionSingleflight`、`KeyedLock`+FSM CAS、Python 并发幂等记账）。
- **[ch15 · 简历押题地图与压力面通关](./ch15-简历押题地图与压力面通关.md)**（24 题）— **章首「9 条简历 Bullet + 10 组实测数字逐句防穿帮映射表」** + 8 道压力面灵魂拷问（大三被疑 AI 写代码、为何用 SQLite、为何手写网关、压测口径、QuantAgent 分工等）+ 12 道 15 秒极速快问 + 行为面排障故事、分团队反问清单与实习 3/7/14 天突击路线。

---

## 三、按目标实习岗位的速查路径

| 目标实习岗位 | 一面保命（P0） | 二面拉开差距（P1） | 三面冲高定级（P2） |
| --- | --- | --- | --- |
| **Go 核心后端实习**（字节/腾讯/美团/快手） | `ch01(1.1–1.2)` + `ch02(2.1–2.2)` + `ch03(3.1–3.2)` + `ch04` + `ch05` | `ch10` + `ch11(11.3)` + `ch15(押题表+压力面)` | `ch13(13.6–13.12)` + `ch14(Q14.2/Q14.9–Q14.11)` |
| **Agent Infra / 平台实习**（字节豆包/阿里通义/腾讯/MiniMax/智谱） | `ch06(6.1–6.2)` + `ch01(1.1–1.2)` + `ch02(2.1–2.2)` + `ch05(5.1+Q5.17)` | `ch10` + `ch11` + `ch07` + `ch08` + `ch15` | `ch13` + `ch14(Q14.1–Q14.3/Q14.7–Q14.9)` |
| **AI 应用后端 / AI 全栈实习** | `ch06(6.1–6.2)` + `ch03(3.1–3.2)` + `ch09(9.1–9.2)` + `ch02(含2.3精简前端)` + `ch04` + `ch05` | `ch12` + `ch10(Q10.1–Q10.4)` + `ch15` | `ch13(13.12–13.19)` + `ch14(Q14.4–Q14.6/Q14.12)` |

---

## 四、答案读法说明

所有题目均按**候选人现场口述**语域编写，**加粗句连读即为可背诵骨架**——八股/原理题统一为「人话版 → 主线 → 补充弹药（勾连简历项目真实锚点）→ 及格线/加分/红旗」；项目深挖题（`ch10–ch12`）全部采用「遇到的问题 → 初版翻车 → 最终方案与源码落点 → 诚实局限 → 实测成效 → 连环追问」的演进叙事；手撕题（`ch05`）附可直接手写且编译通过的精简 Go 代码。
