# Agent Infra 与后端工程面试题库

> 面向 **Agent Infra / Go 后端 / AI 应用后端** 方向的开源面试题库（主目录 **9 章 · 168 题**）。
>
> 题库以**真实开源项目演进深挖、一线生产排障、现场 Code Review 排雷与务实场景设计**为核心，配套后端底线八股与高频工程手撕。所有题目均去除内部源码字段堆砌，先用具体场景把原理讲透，再附可直接口述的表达示范。
>
> 项目案例基于开源仓库 **[`lorelum/agent-platform`](https://github.com/lorelum/agent-platform)** 与 **[`BqLee-AI/QuantAgent`](https://github.com/BqLee-AI/QuantAgent)**。完整 15 章 285 题全科版本归档于 [archive/](./archive/README.md)。

---

## 一、内容结构与比重

| 板块 | 章节 | 题量 | 核心内容 |
| --- | --- | ---: | --- |
| **项目深挖与生产排障** | `ch01–ch04` | 78 题 | 架构演进、踩坑复盘、MVP 裁剪取舍、多人协作边界、源码导览与一线故障排查 |
| **Code Review 排雷与 Agent 场景** | `ch05–ch06` | 34 题 | 现场阅读带坑代码找 Bug、Agent 工程核心、大模型推理常识与务实场景设计 |
| **后端底线八股与工程手撕** | `ch07–ch08` | 36 题 | 高频基础八股精选（26 题）与偏工程并发/保底算法手撕（10 题，Go 代码全过编译校验） |
| **简历映射与压力面应对** | `ch09` | 20 题 | 项目要点与压测口径核对表、压力面常见追问、15 秒高频快问、行为面与复习路线 |

---

## 二、章节目录

### 一、项目深挖与生产排障（`ch01–ch04` · 78 题）

- **[ch01 · 项目深挖（上）：Agent Platform 核心调度与安全桥接](./ch01-项目极限深挖-AgentPlatform核心调度与安全桥接.md)**（22 题）— 产品定位与生态对比（Paseo / Agent SDK / E2B / Daytona）、四层架构与 Codex/OMP/`ap-sandbox-daemon` 只读 OCI `ImageVolume` 资产分离、三层创建幂等与跨存储补偿、5 态状态机、单一对账器与定向唤醒、创建与恢复隔离、Release/Wake 休眠归零顺序、异步配置分发与内存盘凭据零落盘、Paseo 拆分演进与轻量 `worker-bridge` 瘦身（950→171 MiB / 560→42–102 MiB / 10–20 工作区省 75%–90%）、双 CA 桥接与 500 轮零泄漏进程回收、MVP 裁剪取舍（`Q1.21`）与源码走读导览（`Q1.22`）。
- **[ch02 · 项目深挖（下）：Agent Platform 任务引擎与 LLM 网关](./ch02-项目极限深挖-AgentPlatform任务引擎与LLM网关.md)**（18 题）— Custom Agent（AP Custom v2）API/Cron/Webhook 三触发与 Paseo 续聊审批打通、目录占位与严禁跨实例重放、流式 MCP 代理脱敏、读写分离工具沙箱池（33.8s→1.17s）、协商式增量事件流与双层长轮询（-98.9% / 21.9×）、通用隔离沙箱引擎 **AP Sandbox**（PSA `restricted` 单容器 + 静态 Go PID 1 守护进程、禁 `pods/exec`、实例级 mTLS + 重连核对 Pod UID、四级网络与按轮注密、三类键/`fence-absent`、原子发布与 `multipart/mixed` 流式校验导出、物理清理与撤权双池解耦、暖启动 `2.8–4.4s` / 空载 `5–8 MiB`）、纯 Go 零依赖三协议三端口 LLM 网关（11 MB / 4.3 万 QPS / 5,000 SSE / 重启防配额逃逸）、自研 vs 现成方案取舍（`Q2.17`）与源码走读导览（`Q2.18`）。
- **[ch03 · 项目深挖：QuantAgent 账本、审批与观测底座](./ch03-项目极限深挖-QuantAgent账本审批与观测底座.md)**（20 题）— 后端边界与关闭框架临场中断、7 表虚盘钱包快照与只追加流水、单事务唯一键占位 + `SAVEPOINT` 并发建账、定点精度与跨币种手续费隔离、单调从严 HITL 引擎与防越权、默认拒绝门禁、提交后发通知与游标分页、API 安全底座与纯 ASGI 中间件、分级背压日志、三大模块局限自剖、多人协作边界复盘（`Q3.19`）与最小防线裁剪（`Q3.20`）。
- **[ch04 · 项目延伸的真实生产排障剧本](./ch04-项目延伸的真实生产排障剧本.md)**（18 题）— 单节点卷 `Multi-Attach` 死锁、容器内沙箱权限报错、密钥轮换不生效、AP Sandbox 网络策略漏出网、K8s Watch 410 循环、网关 OOM 与重启防配额白嫖、5,000 SSE 泄漏、僵尸进程与误杀新任务、TCP 半帧错位、休眠拉起与状态机卡死、SQLite 写锁冲突、PG 事务中止与丢更新、幽灵审批通知、AP Sandbox 反代 60s 断连与流式导出校验失败、FastAPI 流式卡死、磁盘抖动拖垮接口与上线复合三联症。

### 二、Code Review 排雷与 Agent 工程场景（`ch05–ch06` · 34 题）

- **[ch05 · 现场 Code Review 与 AI 代码排雷](./ch05-现场CodeReview与AI代码排雷.md)**（12 题）— 12 段含隐蔽缺陷的 Go / Python / Agent 代码（`select` 双就绪死锁、SSE 反代缓冲与伪造头、`sync.Pool` 串号覆写、先缩容后改库竞态、超时强杀漏杀孙进程、PG 丢更新与无 `SAVEPOINT` 毒化事务、FastAPI `BaseHTTPMiddleware` 破坏流式、提交前发通知、时序侧信道与原地改日志、Agent 死循环与击穿缓存、环境变量泄密与路径穿越、SSRF 302 跳转泄密）。
- **[ch06 · AI Agent 工程核心与务实场景设计](./ch06-AI-Agent工程核心与务实场景设计.md)**（22 题）— `6.1` 14 道 Agent 工程与大模型推理常识（Agent vs Workflow、死循环治理、Context 压缩、大规模工具路由、Agentic RAG vs 代码检索、多智能体边界、Evals/Trace、KV Cache/Prefix Caching/TTFT/PagedAttention、MCP 安全与 HITL）+ `6.2` 8 道务实场景设计（3 周上线云端 Agent 沙箱、1 周降本提速、团队 AI Coding 工程规范、内部系统接 MCP、长任务断点续跑与接管、轻量回归 Eval、单体 SQLite 扩容拆分、防审批疲劳设计）。

### 三、后端底线八股与高频工程手撕（`ch07–ch08` · 36 题）

- **[ch07 · 后端与云原生底线八股精选](./ch07-后端与云原生底线八股精选.md)**（26 题）— Go 6 题（内存分配、Slice、Map/SwissTable、GMP/netpoller、GC、Channel）+ 计网/OS 5 题（TCP 挥手与状态、HTTP 演进、SSE/WS/长轮询、`epoll`、进程线程协程）+ 数据库/PG 5 题（B+ 树、索引失效、PG vs MySQL MVCC、悲观锁 vs 乐观锁、SQLite WAL）+ Redis/Kafka 4 题（缓存三大问题、双写一致、分布式锁、Kafka 不丢失）+ 云原生/安全/前端 6 题（Namespace/Cgroup、RWO PVC、Secret 热更、TLS 1.3 mTLS、纯 ASGI 中间件、前端 SSE 流式消费）。
- **[ch08 · 高频并发工程与算法手撕精选](./ch08-高频并发工程与算法手撕精选.md)**（10 题，全部 10 份 Go 代码均通过 `go vet`/`go build`）— 6 道并发工程题（Worker Pool、并发安全 + TTL LRU Cache、令牌桶限流器、带退避重试的批量调用器、防 OOM 流式 SSE 解析器、Agent DAG 拓扑排序与环检测）+ 4 道经典算法（K 个一组反转链表、无重复最长子串、二叉树层序与 LCA、合并区间）。

### 四、简历映射与压力面应对（`ch09` · 20 题）

- **[ch09 · 简历映射与压力面应对](./ch09-简历映射与压力面应对.md)**（20 题）— 项目要点与压测口径对照表、8 道常见压力面追问（AI 辅助边界、过度设计质疑、团队协作与接手存量代码、GitHub 现场抽查、压测口径、SQLite 与自研网关取舍等）、8 道 15 秒高频快问、行为面复盘素材、技术反问清单与复习路线。

---

## 三、归档参考

- **[archive/（15 章 · 285 题全科归档版）](./archive/README.md)** — 包含更完整的 Go/计网/OS/MySQL/Redis/Kafka/Linux/K8s/安全八股、20 道完整手撕与系统设计大题，按需查阅。
