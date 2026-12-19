# ch11 · Agent Infra 与后端系统设计大题

> 覆盖：面向终面、加面与架构师面的 9 道端到端 System Design 大题（Q11.1–Q11.9）+ 3 道结合简历核心并发/状态/事务组件的白板手撕与 Take-home 代码设计题（Q11.10–Q11.12）。
> 简历对应锚点：横跨 `Agent Platform`（高密多租户沙箱、纯 Go 零依赖 LLM 网关、自主任务编排与流式观测、异构 Agent 配置分发、控制面高可用演进）与 `QuantAgent`（ACID 复式账本、HITL 单调从严审批与审计、分级背压日志与观测体系）两大核心项目的全部架构取舍与底层手写组件。
> 答案读法：**加粗句连读就是可背的骨架**；正文按工程师对工程师语域写，通用工程词直接用，领域黑话随用随释；宁可写长讲透，不压缩到失真。
> 术语白话速查：**System Design**=系统设计大题（从需求边界推导分层架构与工程取舍）；**Take-home**=带回家限期完成的工程编程题；**CAS（Compare-And-Swap）**=带前置状态/版本条件的原子更新，防止并发覆盖；**Singleflight**=把同一时刻多个相同探测或回源请求合并成一次执行、共享结果；**SPIFFE**=用标准 URI（如 `spiffe://...`）把工作负载身份写进 mTLS 证书的规范；**Credit-based Flow Control**=按剩余信用额度放行发送的流控机制，防止发送方把接收方内存打爆；**WAC（Weighted Average Cost）**=加权平均持仓成本价；**SAVEPOINT**=数据库事务里的子事务检查点，子步骤失败只回滚到检查点而不弄坏外层事务；**Transactional Outbox**=把外部事件写入同库同事务的发件箱表，提交后由后台异步投递以保证最终一致；**HITL（Human-in-the-Loop）**=高危动作先暂停交人审批再继续执行的机制；**TOCTOU**=检查时与使用时时间差导致的篡改漏洞；**Fail-Closed**=鉴权/策略系统出异常或未配置时默认拒绝而非放行。

---

## 11.1 端到端 System Design 大题

**Q11.1【实战·L4·架构】从零设计支持千级并发的多租户云端 Coding Agent 沙箱平台（同时承载常驻交互开发环境 + 强隔离一次性自动化任务）。**

> 场景白话：一家公司或云平台要同时撑住 1,000 个以上并发的 Coding Agent 实例。这里有两类完全不同的活：一类是开发者每天连上去对话、改代码、跑测试的“常驻交互工作区”，要求冷启动快、省内存、断线能续、休眠能保留磁盘状态；另一类是无人值守的“一次性自动化任务”（比如自动修 issue、跑批量评测），要求极强隔离（零外网或受控代理、用完即毁、产物防篡改）。两类负载塞进同一套底座，怎么设计？

参考思路：

- **分层架构骨架（五层解耦，控制面与执行面边界清晰）**：
  1. **统一接入与零信任网关层**：对人（控制台 / WebSocket / SSE）走身份鉴权 + RBAC；对模型流量走独立的多协议 LLM 网关（按常驻入口与一次性短期令牌入口拆端口），凭证永远不进沙箱主进程上下文。
  2. **双引擎控制面（Control Plane）**：把**常驻工作区生命周期引擎**（5 态白名单 FSM：`creating / running / failed / released / deleting`，支持休眠 `Release` 与无损 `Resume`）和**一次性任务引擎**（投递输入包 → 建短命 Pod → 双向鉴权采证 → 回收）拆成两套状态机，共用同一套身份/镜像目录与租户配额校验。
  3. **零信任桥接与中心代理层（Central Bridge）**：不把庞大的 Node/TypeScript 代理运行时塞进每个 Worker，而是集中部署轻量多租户中心代理（如 Central Paseo），Worker 侧只保留极小 Go 进程（`worker-bridge`），双方用双 CA + TLS 1.3 mTLS 双向认证 + 自研背压 WebSocket 复用字节流。
  4. **镜像资产与存储层**：采用“极简基座 + 只读外部资产”分离架构。Agent 运行时不再打进基础镜像，而是按兼容性走 K8s OCI `image:` 只读零拷贝卷或 `init-copy` 注入；常驻工作区配 RWO PVC 持久化代码目录，一次性任务全程 `emptyDir` + 内存卷用完即焚。
  5. **节点隔离执行层（Linux Defense-in-Depth）**：Pod 基线强制非 root + `hostUsers: false`（User Namespace 隔离）+ 严控网络策略；容器内再用 Bubblewrap 按场景做三档微隔离（交互态遮盖凭据、自定义 Run 只读最小 rootfs、工具池无网无 IPC 复用）。

- **五个核心决策点与工程取舍**：
  1. **高密成本取舍：把“胖代理”迁出 Worker 换单机 5–10× 密度**：如果每个常驻 Pod 跑一份 Node/TS 运行时和完整工具链，单实例空载就占 500MiB+，千级并发直接吃掉 500GB 内存。拆出中心代理 + OCI 只读卷零拷贝后，基座镜像可从 950 MiB 压到 171 MiB，单实例独占内存降到 42–102 MiB，启动耗时砍半（实测 -54%）。**代价**是多了中心代理的高可用与连接隔离复杂度，所以必须靠 mTLS URI SAN + 背压通道把多租户故障半径锁死。
  2. **隔离分档取舍：Bubblewrap + User Namespace 替代盲目上 Firecracker / DinD**：纯容器共享内核、DinD 要求特权模式面太大；全量上 microVM（Firecracker/Kata）安全边界最硬，但在通用公有云虚拟机上依赖嵌套虚拟化，且冷启动/镜像分发/运维门槛高。折中基线是普通租户走 `hostUsers: false` + Bubblewrap（`--unshare-net --unshare-ipc --disable-userns`）+ NetworkPolicy 无网探针；仅对高敏/完全不可信外部代码的“一次性高危档”挂 Kata/microVM RuntimeClass——**隔离按租户与任务风险分档，不搞一刀切**。
  3. **持久化与防漂移取舍：`Provision` 与 `Resume` 物理隔离 + `Recreate` 策略**：常驻工作区挂多块 RWO PVC，K8s 默认 `RollingUpdate` 会因新老 Pod 同时抢同一块卷而永久 Pending 死锁，必须强制 `Recreate`。更关键的是，`Resume` 路径在代码能力上**严禁具备创建 PVC 或降级身份的能力**——一旦卷丢失或 spec 漂移，直接阻断告警，绝不静默建个空卷把用户代码“洗白”。
  4. **进程回收与资源防泄漏取舍：`Subreaper` + `waitid(WNOWAIT)` 防 PGID 复用误杀**：Coding Agent 会频繁派生孙进程（编译、单测、dev server），只 `kill` 直接子进程必留孤儿。Worker 进程设为 `PR_SET_CHILD_SUBREAPER`，子任务独立 `Setpgid` + `Pdeathsig`；回收时用 `unix.Waitid(P_PID, pgid, WEXITED|WNOWAIT)` 保留僵尸占位，配合互斥锁隔离 `Start` 与 `Reap`，杀完整个进程组再真正摘除僵尸，避免内核复用 PID 误杀无辜进程（500 轮压测回收 P50 1.43 ms，零泄漏）。
  5. **一次性任务的数据进出口安全取舍：Two-Pass 预检 + 产物采证防篡改**：输入包解压前必须两遍扫描（防 178B 构造炸弹解压出 69MB、限制目录深度 <=32、拒软硬链接与设备节点）并用 `os.Root`/`openat2(RESOLVE_BENEATH)` 写入防路径穿越；采集输出由独立 `collector` 容器（共享 PID ns）执行，先查任务 UID 无存活进程（否则 `409 processes_alive`），再用 `fstat`/`lstat` `SameFile` 与逐字节 `SHA-256` 校验防边采边改。

- **追问链（3 跳）**：
  - **第一跳**：千级并发下，几百个用户同时唤醒休眠工作区或发起连接探活，怎么防止把 K8s APIServer 打挂？
    - 答：探测路径独立 clientset 配 QPS/Burst 限流（如 QPS 10/Burst 30）+ 进程内 `AdmissionSingleflight` 合并同一实例的并发探测，并且用引用计数保证最后一个等待者取消时立刻 cancel 后台探测、完成后即删不缓存过期状态；常态状态同步走 Informer/Watch 本地缓存而非直接轮询 List/Get。
  - **第二跳**：中心代理挂了或者要发版，1,000 个在线用户的终端会话和流式输出会不会全断？
    - 答：中心代理必须无状态化或按租户分片多副本部署；发版走 Rainbow/优雅排空（新会话切新副本，旧副本等在途流式任务自然结束或达到宽限期），Worker 侧 `worker-bridge` 支持凭据热轮换的 make-before-break 重连（新握手成功才切流量），控制面事件流支持带游标断点续传。
  - **第三跳**：如果某个恶意或写崩的 Agent 在交互工作区里 `yes | head -c 10G` 狂吐 stdout，会不会把中心代理内存打爆、连累其他租户？
    - 答：不会。自研传输协议（如 `ap-worker-bridge.v2`）对 Stdin 采用 Credit-based 流控（初始 32KiB，写进管道后才回发 credit），Stdout/Stderr 采用同步背压 + 交替轮转防饥饿，单帧严格封顶且独立通道传输 `TERMINATE` 信号——慢消费者只反压到该任务自己的子进程管道阻塞，绝不拖垮中心代理和其他租户。

- **及格线 / 加分 / 红旗**：
  - 及格：说清常驻与一次性两类负载的差异、给出控制面/网关/沙箱分层、提到 K8s 隔离与存储持久化。
  - 加分：拿出密度优化（胖代理外移 + OCI 只读卷）、`Provision`/`Resume` 能力隔离、`waitid(WNOWAIT)` 防 PGID 复用误杀、背压流控与 Two-Pass 解压预检等实战落点。
  - 红旗：两类负载混用同一套长生命周期容器；给容器挂 `privileged: true` 跑 DinD；完全不提内存密度、僵尸进程回收和慢消费者背压。

---

**Q11.2【实战·L4·Go后端】设计一个支撑 5 万 QPS、万级长连接 SSE 的多协议轻量 LLM 网关（零停机热更新、配额并发防重启逃逸、内存封顶与空闲看门狗）。**

> 场景白话：平台里既有人在交互环境里一直调模型，也有成百上千个短命自动化任务在跑，上游还同时接了 OpenAI Chat、OpenAI Responses、Anthropic Messages 等多套协议。我们要在最前面架一层 LLM 网关，既能抗 5 万 QPS 和上万条长 SSE 流、改配置不踢掉在途长连接，又能给短命任务发精确限次/限模型的一次性令牌，还要防 OOM、防上游僵死连接、防网关重启后配额清零。

参考思路：

- **分层架构骨架（三端口面隔离 + 不可变快照数据面）**：
  1. **三端口安全隔离面**：
     - `:8080` 常驻数据面：服务已认证常驻实例，纯流式透传，不解析完整请求体。
     - `:8081` 管理面：仅暴露给控制面（内网/mTLS），负责写入配置（Persist-First）、签发/撤销短期执行令牌。
     - `:8082` 临时执行入口：服务一次性不可信任务，走严格白名单路径、一次性令牌鉴权、模型白名单校验与配额扣减。
  2. **配置同步与不可变快照层（`Store`）**：用 `atomic.Pointer[Snapshot]` 持有只读配置快照（路由表、上游密钥、协议槽位、限流参数）。变更由 `K8sRESTStore`（List+Watch ConfigMap/Secret）或管理面先写持久化介质成功后再原子 `Swap`，数据面全程无锁读。
  3. **零拷贝流式转发与传输护栏层（`Transport`）**：基于纯 Go `net/http` 标准库自定义 `http.RoundTripper` 链，覆盖头清洗、超时看门狗、流式即时刷写与 `sync.Pool` 缓冲复用。
  4. **临时令牌状态机与并发配额层（`ExecAuth`）**：内存哈希表只存令牌 `SHA-256` 摘要（不存明文）+ 原子计数 + 墓碑机制 + 网关实例代际标识。

- **五个核心决策点与工程取舍**：
  1. **极简零依赖 + 零停机热更新取舍**：不引入重型代理框架（Envoy/Kong/Python 网关），纯 Go 标准库实现可做到 11 MB 二进制、7.4 MB 空载内存、4.3 万 QPS、P99 附加延迟 3.5 ms、5,000 并发 SSE 热更新零断连。热更新通过 `atomic.Pointer` 替换新快照实现：**在途长 SSE 连接继续使用启动时拿到的旧快照引用和旧 Transport，新请求立刻命中新快照**，做到 0 锁竞争且不断流；配置同步故障时保留 last-known-good 快照，不因 APIServer 抖动把全站打挂。
  2. **SSE 吞吐与慢死连接治理取舍**：`httputil.ReverseProxy` 设 `FlushInterval: -1` 保证每个 token chunk 零缓冲直出；配合 `sync.Pool` 复用固定 `*[32KiB]byte` 拷贝缓冲，把万级并发下的 GC 压力压到极低。针对上游“发一半卡死不回包也不关 TCP”的僵尸 SSE，不能设全局 `http.Client.Timeout`（会误杀合法的 10 分钟长推理），必须在自定义 `idleWatchRT` 中给响应体包一层 `idleBody` 看门狗（如 300s 无新字节才强杀），同时把 `TLSHandshakeTimeout`、`ResponseHeaderTimeout` 拆开配置，并在 **Transport 层**剥离 `X-Forwarded-*` 防客户端伪造头穿透到上游。
  3. **临时入口（`:8082`）内存封顶防 OOM 取舍**：一次性任务需要解析 JSON 里的 `model` 字段做白名单校验，必须把请求体读进内存。如果 1,000 个恶意任务各发 10MB 请求体就是 10GB 直接 OOM。解法是**全局在途缓冲额度池**（如 `MaxExecBufferBytes = 256MiB`）：读体前按 `ContentLength`（未知长度按单请求上限）先 `reserve`，超限直接 `503` 零上游触达；读完封装成 `execUpload` 交给 `Transport`，**在 `Read` 到 EOF 或 `Close` 的第一时间归还额度并 `Reset(nil)` 释放切片引用**，不等慢上游回完响应才释放请求体内存。
  4. **配额并发扣减与防网关重启逃逸取舍**：单次请求允许在“读体校验模型通过后”再扣配额，但读体期间令牌可能已被撤销或超限，因此必须做**读体前初检 + 读体后二次校验并原子 `used++`**（受理即扣，不事后回滚防并发超发），撤销或耗尽的令牌保留墓碑直至 `ExpiresAt`。最容易漏的攻击面是**网关重启清空内存令牌表**：网关启动时生成 128-bit 随机 `X-Gateway-Instance-Id` 随管理面响应返回给控制面，控制面或校验链发现网关实例 ID 变化，即可立即识别“配额内存已重置”，拒绝沿用旧租约或按剩余额度重新下发/熔断，堵死“把网关打崩重启白嫖配额”的逃逸路径。
  5. **自研轻量 K8s Watch 客户端取舍**：为了保住零外部依赖，自己写极简 `K8sRESTStore` 而不引整套 `client-go`（省几十 MB 二进制体积）：每次请求重读 projected ServiceAccount token（自动适配轮换）、单对象 GET relist + 集合路径 watch、`resourceVersion` 当不透明字符串透传、遇 `410 Gone` 立刻清空游标做无 RV 全量 relist、开 `allowWatchBookmarks=true` 推进游标、断连指数退避且健康收包后退避回基。

- **追问链（3 跳）**：
  - **第一跳**：既然 `:8082` 入口靠内存表做配额计数，网关要扩成多副本水平扩展时，限次配额怎么不翻倍？
    - 答：三种演进路线看一致性要求：强精确限次用 Redis Lua 脚本做原子扣减（带 TTL）并在网关降级策略里选 Fail-Closed；超高 QPS 下用控制面按配额分片（或令牌绑定到特定网关分片的一致性哈希 + 本地批量预支 token bucket），兼顾微秒级本地扣减与全局上限。
  - **第二跳**：你用 `atomic.Pointer` 热更新配置，如果某次更新改了上游的 `api_key` 或禁用了一个泄露的 key，正在跑的 5,000 条 SSE 连接怎么办？
    - 答：正常配置迭代（改路由、扩上游、轮换未泄露 key）遵循优雅不中断，旧连接自然跑完；如果是**密钥泄露应急吊销**，给每个 Snapshot 关联一个 `context.CancelFunc` 或按 provider 维度挂 `cancelGroup`，管理面发带 `force_drain=true` 的紧急吊销指令时，主动 cancel 关联该泄露凭据的在途请求。
  - **第三跳**：`FlushInterval: -1` 会导致每个小字节块都触发一次 `write` 系统调用，万级 SSE 并发时 syscall 开销会不会变成瓶颈？
    - 答：单条 LLM SSE 速率通常在 30–100 token/s，5,000 条并发合起来约 15–50 万次/秒小包写，Go 运行时 epoll + 协程调度可扛住，但高密下确实会吃 CPU。优化方式是“微批合并 flush”（例如默认直刷，或者当内核写缓冲有积压/每秒 chunk 极密时做 5–10ms 级自适应 coalesce），在不影响人类感知首字延迟（TTFT）的前提下把 syscall 砍掉一个量级。

- **及格线 / 加分 / 红旗**：
  - 及格：拆出多协议路由、流式透传（SSE 不缓冲）、无锁配置热更新、基本限流与超时控制。
  - 加分：讲清三端口面隔离、空闲看门狗（`idleBody`）与总超时的区别、在途请求体全局内存上限与读完即释、`X-Gateway-Instance-Id` 防重启配额逃逸、K8s Watch 410 处理细节。
  - 红旗：给 SSE 接口配置固定的 `http.Client.Timeout` 导致长推理全被切断；用 `sync.RWMutex` 包住整个上游转发过程导致热更新卡死全部请求；把请求体 `io.ReadAll` 后不设全局上限。

---

**Q11.3【实战·L4·平台】设计高可靠自主 Agent 任务编排引擎（API / Cron / HMAC Webhook 触发、Exactly-Once、Worker 崩溃恢复探测、严禁跨实例重放与工具沙箱池）。**

> 场景白话：用户希望 Agent 不只是聊天，还能被三种方式自动唤醒干活：手动 API 调用、按时区定时跑（Cron）、或者代码仓库推了 PR 发来 Webhook 触发。任务跑起来可能需要调很多 MCP 工具和代码检索，中途可能碰到 Worker 宕机、网络断连、用户点取消、或者队列堵车。怎么保证“不漏跑、不重跑、不乱重试、工具又快又安全”？

参考思路：

- **分层架构骨架（触发接入 → 持久化调度 → 幂等认领与执行 → 工具隔离池）**：
  1. **多源触发归一化层**：统一将 API、IANA Cron、HMAC Webhook 三类输入归一化为带 `idempotency_key`、`trigger_version`、`payload_hash` 的标准化 `RunIntent`。
  2. **控制面调度与状态机层**：持久化状态机（`pending -> dispatching -> running -> succeeded/failed/canceled/unknown`），配合有界并发调度池（如 `errgroup.SetLimit(8)`）与优先级队列（已受理续跑优先于新任务，防队头阻塞）。
  3. **Worker 端幂等执行与持久占位层**：Worker 接收派发前先校验实例容量、会话单活与取消态，以文件系统原子目录占位确立执行所有权。
  4. **受控工具代理与读写分离沙箱池（`runhost` + Tool Pool）**：Agent 不直接拿外部凭据和宿主机网络，MCP 请求经宿主机代理脱敏转发；高频本地检索/只读工具跑在常驻懒启动的无网沙箱池里复用进程。

- **五个核心决策点与工程取舍**：
  1. **多源触发的安全与语义严谨性取舍**：
     - **Cron**：强制解析 IANA 时区（`CRON_TZ`，显式拒绝模糊的 `Local`）；控制面重启恢复时对比 `boot_time` 与计划时间，严格区分“停机期间漏跑（按 misfire 策略记账或补一次）”与“准点触发”，绝不因进程重启连补几十次风暴。
     - **Webhook**：256KiB 严格读体上限 + `±300s` 时间窗防重放 + `hmac.Equal` 常量时间验签；把 Webhook 字段拼进 Prompt 模板时必须用**单遍安全插值（single-pass interpolation）**，防二次展开把恶意 PR 标题里的 `{{secret}}` 当模板变量注入。
  2. **Exactly-Once 与“严禁跨实例盲目重放”取舍**：普通无状态 RPC 超时可以换个节点重试，但 Coding Agent 任务带有**不可逆副作用**（改文件、提 PR、调外部 API）。因此系统在派发前先做数据库版本锁定 CAS，Worker 端通过 `os.Mkdir`（原子系统调用）建立目录占位且**早于**写 `observation.json`，并严格执行“单会话单活”。一旦派发请求发出后在网络回执阶段超时/断连，控制面**严禁跨实例重放**：记录已绑定的目标 `PodUID`，后台恢复逻辑只向原 `PodUID` 探测真实状态；如果原 Pod 已被重建替换（`PodUID` 变更），直接收敛为终态 `Unknown` 交由人或显式策略裁决。
  3. **背压防队头阻塞与前置取消拦截取舍**：Worker 满载时不是把请求死挂在 TCP 队列里拖垮调度器，而是明确返回 `429` + 自定义头 `X-AP-Run-Unclaimed: 1`——告诉控制面“我压根没认领、没产生任何副作用”，控制面据此安全退回队列重试或改派其他槽位；若任务在排队期间已被用户取消，在派发前与 Worker 落地前做双重前置取消拦截。
  4. **工具执行性能 vs 安全边界取舍（读写分离沙箱池）**：每次 `grep`/`ripgrep`/读文件都冷启一个新容器或新 Bubblewrap，30 轮检索就会花掉 33.8 秒。拆出**单任务级读写分离工具沙箱池**（`ro` 只读池 + `rw` 写入池）：懒启动、进程复用、参数 `--unshare-net --unshare-ipc --disable-userns` 且不挂载任何模型配置与密钥。实测 30 轮检索耗时从 **33.8s 降至 1.17s**，热调用 **P50 3.5ms**，兼顾了极速与隔离。
  5. **流式 MCP 代理防撕裂与防泄密取舍**：宿主机 `runhost` 代理转发流式 MCP 时，启动即校验配置 `mcp-digest` 防止动态配置半途撕裂；禁用 HTTP 重定向（防 SSRF 绕过白名单）、禁用不安全透传头、按密钥**长度降序**对响应流做全量脱敏（防短前缀子串先替换破坏长密钥匹配）。

- **追问链（3 跳）**：
  - **第一跳**：为什么脱敏要“按长度降序”替换，且流式响应里如果一个密钥刚好被两个 TCP chunk 劈成两半怎么办？
    - 答：如果同时注册了 `sk-abc` 和 `sk-abcdef`，先替换短串会把长串变成 `[REDACTED]def`，既破坏匹配又可能泄露剩余特征，所以静态串按长度降序（或用 Aho-Corasick 自动机）。跨 chunk 劈裂必须维护长度等于 `maxSecretLen - 1` 的滑动尾部缓冲区（tail holdback buffer）：每次只把安全不会匹配的前半段 flush 出去，留尾巴拼上下一个 chunk 一起扫描，直到 EOF 再刷出残余。
  - **第二跳**：如果工具沙箱池复用进程，前面工具执行完修改了环境变量、工作目录或留了临时文件，会不会污染下一次调用？
    - 答：只读工具池（`ro`）根目录只读挂载且只允许固定白名单子命令，每次请求以显式工作目录与洁净 env 启动轻量 worker 或隔离调用上下文；写工具池（`rw`）严格绑定在**单次任务（per-run）**生命周期内，绝不跨任务、跨租户复用，任务一结束整个进程组连同 `tmpfs` 一键销毁。
  - **第三跳**：当大量任务最终因为原 Pod 被驱逐而落到 `Unknown` 终态，用户体验会不会很差？怎么降低 `Unknown` 比例？
    - 答：`Unknown` 是为了守住“宁可诚实汇报未知，绝不静默双花/双写”的底线。降低它的工程手段有三件：把“认领回执”做得极轻（`os.Mkdir` 落盘即回 `202 Accepted`，异步启动重负载 Agent）；给控制面到 Worker 的派发设短连接探测 + `PodUID` 存活快速确认；在业务侧区分“纯只读分析类任务（可配置 `idempotent_replay=true` 自动重跑）”与“写副作用任务（严格不重放）”。

- **及格线 / 加分 / 红旗**：
  - 及格：覆盖三类触发源、任务持久化状态机、幂等键、失败恢复与工具隔离。
  - 加分：明确区分“未认领可安全重派（`X-AP-Run-Unclaimed`）”与“已绑定回执丢失严禁跨实例重放（只探原 `PodUID`）”、给出读写分离工具池复用与流式脱敏边界。
  - 红旗：把 Agent 任务当成普通无状态 HTTP 请求做自动 3 次重试；在 Worker 里用普通 `time.Sleep`/内存 timer 跑 Cron 丢任务；把外部 API 密钥直接塞进沙箱环境变量。

---

**Q11.4【实战·L4·后端】设计高并发模拟/实盘交易的 ACID 复式账本与实时风控引擎（多币种、定点精度、并发建账与扣款防 Lost Update、资金冻结、热点账户与离线对账）。**

> 场景白话：一个量化 Agent 平台既要跑虚拟盘回测/模拟交易，也要对接实盘券商。用户可能同时挂 10 个策略在一个账户上高频下单，涉及美元/港币/加密货币等多币种、跨币种手续费、部分成交。最怕三件事：小数点浮点精度飘了账对不上、并发下单把钱扣成负数或者丢更新（Lost Update）、还有余额表和流水表日久天长对不上账。这套账本和风控引擎怎么设计？

参考思路：

- **分层架构骨架（风控前检 → 冻结预占 → ACID 复式记账 → 不可变风控视图 → 离线对账）**：
  1. **只读风控快照层（`WalletFacts`）**：向策略和风控引擎暴露深度冻结的只读事实对象（如 Python `MappingProxyType` + frozen dataclass），确保策略代码无法原地篡改账本内存态。
  2. **交易指令幂等与路由层**：每个下单/成交回执强制携带 `(account_id, idempotency_key)` + `request_fingerprint`（请求载荷指纹），统一收口进账本服务，杜绝业务层散落改余额。
  3. **核心 ACID 复式账本存储层（PostgreSQL）**：严格分离**当前快照投影表**（`cash_balances` 含 `available` 与 `locked`、`positions` 含 `quantity` 与 `avg_cost`）和**只追加不可变审计流水表**（`wallet_ledger_entries`，严禁 `UPDATE/DELETE`）。
  4. **券商适配与安全门禁层**：本地 `BrokerSimulatorHarness` 与实盘适配器共用同一套账本契约；模拟盘适配器硬编码锁死 `paper-api.alpaca.markets` 并叠加双环境变量门禁，从代码结构上杜绝测试误打实盘。
  5. **旁路离线对账与告警层**：定时任务按快照点聚合 `wallet_ledger_entries` 核对 `cash_balances`/`positions` 一致性，并与外部券商清算单三方对账。

- **五个核心决策点与工程取舍**：
  1. **定点精度与跨币种会计口径取舍**：全链路禁用 IEEE 754 `float`，数据库用 `Numeric(24, 8)`，应用层全量 `Decimal`。所有除法（尤其是买入更新加权平均成本 WAC）必须显式指定 `quantize(Decimal("0.00000001"), rounding=ROUND_HALF_UP)`（或按交易所最小报价 tick/朝不利于平台舍入的金融规则），绝不留无限循环小数隐式截断。成交与手续费拆为两笔独立分录（`TRADE` + `FEE`）；跨币种手续费从对应币种余额独立扣减，**买入 WAC 仅把同币种手续费（`fee_currency == trade_currency`）计入成本，卖出永不改变持仓均价**。
  2. **并发建账（`SAVEPOINT`）与并发扣款防 Lost Update 取舍**：
     - 幂等防重：单事务内先插入幂等占位记录并 `flush()` 抢 `(account_id, idempotency_key)` 唯一键；撞冲突时回滚局部并回读原记录，同时校验 `payload_fingerprint`——**同 key 不同载荷直接报 `409 Conflict` 防静默吞错**，同 key 同载荷返回 `created=False`。
     - 首次并发建账：PostgreSQL 中一旦某条 SQL 触发 `UniqueViolation`，**整个外层事务会立刻进入 `aborted` 状态**，裸 `try/except IntegrityError` 后续查库必炸。必须用 `session.begin_nested()`（SQL `SAVEPOINT`）包住并发建账插入，冲突时仅回滚子事务再 `SELECT ... FOR UPDATE` 回读。
     - 防 Lost Update：修改已有 `cash_balances` / `positions` 前**必须加行级排他锁 `SELECT ... FOR UPDATE`**（多行加锁按 `(account_id, currency/symbol)` 字典序排序防死锁），杜绝“两笔并发读取同一余额、先后覆盖写回”的经典丢更新 bug。
  3. **资金冻结与部分成交状态机取舍**：真实交易下单与成交是异步两阶段，不能等成交才扣钱（会超买）。拆分为**下单冻结（`available -= notional, locked += notional`）→ 部分成交释放并结转（按成交价释放对应冻结额、差价退回 `available`、增加持仓）→ 撤单解冻剩余 `locked`**。每一步都落只追加流水，天然支持多次部分成交与挂单撤销。
  4. **热点账户并发瓶颈取舍**：如果出现“全站所有手续费都进同一个平台总账账户”的热点行，`SELECT ... FOR UPDATE` 会把全平台 TPS 串行化打死。解法是**热账分桶（Sub-account Sharding）+ 异步汇总**：把平台手续费户拆成 `N=64` 个子桶（按订单哈希路由落账），记账彻底并行；展示余额或结算时聚合 64 个子桶（或定时归集）。普通用户账户天然按 `account_id` 分散，直接行锁最简单可靠。
  5. **快照与流水双轨防漂移（离线对账）取舍**：账本最怕“某天上线一个 bug 漏记一条流水或算错一次余额，三个月后才发现”。必须在每个时间窗口（如每小时/日切）跑离线对账作业：在固定 `ledger_id` 水位上计算 `SUM(delta)` 与快照表比对（或增量 checkpoint 对账），只要出现 `1e-8` 的偏差立即触发 P0 告警并自动暂停该账户出金/自动交易。

- **追问链（3 跳）**：
  - **第一跳**：如果同一策略并发发两笔订单，一笔买 AAPL（锁 USD 现金 + AAPL 持仓），另一笔卖 AAPL 换 USD（锁 AAPL 持仓 + USD 现金），数据库会不会死锁？怎么根治？
    - 答：会死锁。根治方法是**全局统一锁顺序（Lock Ordering）**：所有账本事务强制先锁账户级主行（或先按固定表序 `cash_balances -> positions`，同表内按 `currency`/`symbol` 字典序升序一次性 `SELECT ... FOR UPDATE` 锁齐全部涉及行），把死锁环路从结构上消除。
  - **第二跳**：在多币种组合风控里，需要把用户持有的 USD、HKD、BTC 折算成统一基准币算总敞口和保证金率，汇率波动时怎么保证账本本身不乱？
    - 答：**历史账本永远记录原币种精确数额，绝不按实时汇率覆盖原币种分录**；折算只发生在风控视图（估值层）和结汇成交（显式产生一笔 FX 兑换双边分录）时，汇率带版本号和时间戳进风控审计快照，确保事后能 100% 复现当时为什么放行或拒单。
  - **第三跳**：如果外部实盘券商回执延迟或乱序到达（先收到第 2 笔部分成交、后收到第 1 笔，或者收到重复回执），账本怎么保证最终余额和持仓完全正确？
    - 答：每个券商成交明细用券商全局唯一 `execution_id` 作为账本 `idempotency_key` 彻底防重；下单冻结额按“已成交累计量 <= 委托总量”单调核销，只要单笔成交额正确从 `locked` 结转并累加 `filled_qty`，加法交换律保证了乱序到达不影响最终余额和总成本（注：仅在允许先卖后买/跨多空翻转场景才需要按成交时间戳重算均价）。

- **及格线 / 加分 / 红旗**：
  - 及格：快照+流水双表分离、`Decimal` 定点精度、幂等键防重、行锁防并发超扣。
  - 加分：讲透 PG 下 `SAVEPOINT` 防外层事务 `aborted`、`payload_fingerprint` 校验、锁排序防死锁、下单冻结/部分成交、热点账户分桶、同币种手续费进 WAC 口径与离线对账。
  - 红旗：用 `float` 算钱；只靠 `READ COMMITTED` 下“先查余额再 update”不加锁；把幂等当成“只防前端双击”不处理后端重放与载荷篡改。

---

**Q11.5【实战·L4·安全】设计企业级 Agent 人机协同（HITL）审批与防越权审计平台（单调从严策略引擎、防提示/插件意图注入、Fail-Closed Policy Gate、Transactional Outbox 可靠事件闭环与多层脱敏）。**

> 场景白话：企业里的 Agent 准备执行高危操作（比如发真实交易单、删生产数据、改权限），必须先停下来拉人审批。但这里到处是坑：AI 可能会在提示里“劝系统降低审批级别”，外部聊天插件（比如 Discord/飞书机器人）发来的消息可能夹带伪造字段，人点同意的一瞬间可能刚好过期或者被点两次，审批通过后如果通知队列丢了事件就会永远卡死，而且审批详情里还混着 API Key 和账户敏感信息。这套平台怎么做到“零越权、零漏审、零泄密”？

参考思路：

- **分层架构骨架（策略决策 → 防注入适配 → 事务审批状态机 → Fail-Closed 执行闸门 → Outbox 闭环与脱敏）**：
  1. **单调从严策略解析层（`ApprovalPolicyResolver`）**：将策略配置、AI 风险提示、用户自定义规则按严格偏序合成最终审批要求。
  2. **外部通道净化适配层（`HandoffAdapter`）**：隔离 Discord/飞书/Slack 等外部插件回调与内部领域模型，剥离不可信 metadata，Web 端以 URL Path 作为唯一意图真源。
  3. **强一致审批主状态机与审计存储层**：1 张状态主表（带 `version`）+ 4 张只追加历史表（`inputs` / `evaluations` / `decisions` / `audit_records`），完整留痕每次输入、评估与决策。
  4. **执行前 Fail-Closed 策略闸门（`PolicyGate`）**：所有高危动作执行器调用前的强制拦截点，无有效通过凭证或闸门自身异常一律拒执行。
  5. **可靠事件闭环（Transactional Outbox）与多层脱敏层**：审批落库与发件箱写入同事务提交，后台 Relay 投递外部通知；全链路按分层精确脱敏。

- **五个核心决策点与工程取舍**：
  1. **策略合成的单调从严原则（绝不允许 AI 降级）**：按 `strategy -> ai_hint -> user` 顺序合并三个维度——审批模式（自动/人工/禁止）、确认强度（5 级全序）、超时策略（5 级全序，如放行 < 升级 < 阻断）。合并函数严格取 `max(current, incoming)`：**AI 只能把风险往高了提（比如提示疑似异常需要强确认），永远不能把策略规定的“人工强确认”降级为“自动通过”**。这样即便发生 Prompt Injection 攻破了 LLM，攻击者也突破不了确定性的策略底线。
  2. **跨渠道防意图注入与降级通道强制升级**：聊天软件（如 Discord 文本回复 `APPROVE`）身份弱、易误触且插件容易夹带扩展字段。设计上做到三条铁律：① `HandoffAdapter` 只提取白名单内的 `fact_id` / `handoff_id`，粗暴丢弃外部插件附加的任意 metadata；② Web 审批 API 禁止从 JSON body 读 `action` 覆盖意图，**以 REST URL Path（如 `/approve` vs `/reject`）作为唯一真源**；③ 凡需要强确认的审批单，若来自纯文本聊天指令，一律拒绝直接通过并强制 `ESCALATE` 引导到强鉴权 Web 控制台。
  3. **审批并发状态机：行锁 + 乐观锁 + 终态防重入**：`submit_input()` 和后台 `expire_approval()` 存在天然竞态（用户点击批准的毫秒间，定时任务刚好把它标记为过期）。必须在同一事务内对主表加 `SELECT ... FOR UPDATE`（并配合 `version` CAS 校验），先判 `(approval_id, input_id)` 幂等，再查是否已进入终态（`COMPLETED / EXPIRED / ESCALATED / BLOCKED`）——**所有终态对后续输入和过期任务全部免疫，只追加一条 `IGNORED` 审计记录，绝不改写历史结论**。
  4. **从内存延迟发布升级为 Transactional Outbox（防“库改了、通知丢了”）**：如果在 `commit()` 前发事件，事务回滚会导致“下游收到已批准、库里其实没批”的幽灵越权；如果只在 API 进程内存里攒着等 `commit()` 后发（且 Worker 端没对齐），进程崩溃或重启就会丢事件导致审批单永远悬空。工业级标准解法是 **Transactional Outbox**：在审批主事务里同步把事件插进同库的 `outbox_events` 表，提交即持久化；独立 Relay 协程用 `SELECT ... FOR UPDATE SKIP LOCKED` 轮询投递到消息总线/Discord，消费者按 `event_id` 幂等去重，API 与 Worker 走同一条可靠路径。
  5. **多层脱敏与防误杀的精确边界**：在事件总线 codec、仓储入库、查询视图和日志四层都设递归脱敏，但不能用粗糙的子串黑名单——真实踩坑案例是把 `"account"` 加入敏感词后把审计必须的 `account_id` 全洗成了 `***`，导致排查失明。应改为**结构化字段策略**（显式声明敏感字段集 + 正则值模式识别如 `sk-`/`Bearer`/JWT，辅以精确白名单放行 `account_id`/`approval_id`/`actor_id` 等标识符）。

- **追问链（3 跳）**：
  - **第一跳**：审批单主表要指向 `latest_decision_record_id`（避免列表页查 N+1），但 `decisions` 表又有外键指向主表 `approval_id`，建表迁移时循环外键怎么处理？
    - 答：在 ORM/Alembic 迁移中对次要方向的外键声明 `use_alter=True`，把建表拆成“先建两张表 → 再单独 `ALTER TABLE ADD CONSTRAINT` 补外键”。列表页查询时直接拿到主表的 `latest_decision_record_id` 集合，用一次 `WHERE id IN (...)` 批查消除 N+1，分页配合 `(order_col, approval_id)` Keyset 游标分页保证深翻页不抖动、不丢行。
  - **第二跳**：如果 `PolicyGate` 依赖的审批数据库短暂闪断 3 秒，应该降级放行（Fail-Open）保业务，还是直接拒绝（Fail-Closed）？
    - 答：高危写操作（资金、权限、生产变更）**必须无条件 Fail-Closed**——3 秒抖动让上游重试或稍后执行最多损失一点时效，一次 Fail-Open 放行未审批交易或删库是不可逆事故。只有极低风险的只读/可观测路径才允许配独立的降级策略，且必须打高优告警。
  - **第三跳**：怎么防止“人审批时看到的参数是买 10 股，真正执行时 Agent 或上游把参数改成了买 10,000 股”（审批 TOCTOU 攻击）？
    - 答：把待审批动作的规范化载荷（canonical JSON）算出 `SHA-256` 哈希 `action_digest` 绑定在审批单和审批凭证上；执行器在通过 `PolicyGate` 时，闸门不仅查“审批单是否 `COMPLETED` 且未消费”，还要把即将执行的真实参数重新算一遍 digest，**逐字节核对一致且单次消费（consume-once CAS）**后才放行。

- **及格线 / 加分 / 红旗**：
  - 及格：审批状态机、高危操作执行前校验、审计日志与基础防重入。
  - 加分：提出单调从严策略偏序（防 AI 降级）、URL Path 真源与外部插件剥离、Transactional Outbox 解决 commit 与发事件原子性、审批载荷摘要绑定防 TOCTOU、精确脱敏防误杀标识符。
  - 红旗：把“是否需要审批”完全交给 LLM 自己决定；事务未提交就发通过事件；用 offset 分页 + 循环查明细做审批列表；把 `PolicyGate` 异常 `except Exception: pass` 静默放行。

---

**Q11.6【实战·L4·平台】设计面向高敏后端服务的高吞吐、零阻塞分级背压日志与全链路观测系统（防异步事件循环阻塞、多进程隔离、水位守卫、安全原子归档）。**

> 场景白话：一个用 Python FastAPI（或 Go）写的金融/Agent 后端，既有高频 API 访问日志、也有绝不能丢的安全审计日志和异常堆栈，同时还跑着 SSE 长连接流式接口。线上最怕几件事：磁盘一抖把异步事件循环卡死导致全站雪崩、多 Worker 进程同时写一个日志文件把 JSON 写串行或轮转丢日志、日志里不小心把用户 Cookie/API Key 打出来、或者磁盘写满把整个服务拖垮。怎么设计这套观测与日志底座？

参考思路：

- **分层架构骨架（纯 ASGI/原生请求上下文 → 副本脱敏 → 多进程隔离有界队列 → 分级背压与磁盘守卫 → 安全生命周期归档）**：
  1. **请求上下文传播层**：Python FastAPI 严禁使用 Starlette `BaseHTTPMiddleware`（它内部起 `anyio` 子任务，会破坏 SSE 流式透传、丢弃下游写回 `ContextVar` 的 `actor_id`、还会把业务异常包成 `ExceptionGroup`），必须手写**纯 ASGI 中间件**在最外层透传 `request_id`/`trace_id`，在 `send` 包装器里捕获响应状态码与耗时，并支持在响应阶段回补路由模板（解决入站时 `scope["route"]` 尚未匹配的问题）。
  2. **脱敏与结构化编码层**：按业务语义把日志拆为 5 条独立流（如 `access`、`app`、`audit`、`security`、`error`），进入编码器前对日志记录做浅/深副本 `copy(record)` 再脱敏，避免修改原对象污染并行的控制台/开发调试输出。
  3. **多进程隔离写入层**：多 Worker 进程（如 uvicorn/gunicorn 多进程）严禁共享同一文件句柄竞争轮转，采用**按 `pid` 隔离目录/文件名**的布局，彻底消除跨进程文件锁争抢与行交错。
  4. **有界队列 + 分级背压 + 磁盘水位守卫层**：业务线程/协程只做非阻塞 `put_nowait` 入有界队列（如 `Queue(10000)`），独立后台 IO 线程批量消费刷盘；独立 `DiskGuard` 后台协程/线程定期采样磁盘剩余空间并更新内存原子标志，热路径零系统调用。
  5. **离线安全维护与原子归档层（`LogMaintenanceRuntime`）**：独立周期维护任务，先确认属主进程已退出，再采用 `.tmp` 临时文件压缩 + 原子 `os.replace` 替换，按流分级保留天数清理。

- **五个核心决策点与工程取舍**：
  1. **队列打满时的“分级背压”与防阻塞事件循环取舍**：所有日志一视同仁丢弃会丢安全审计，一视同仁阻塞会把接口拖死。必须按流分级：
     - 可丢流（`access` / 常规 `info`）：队列满时立刻丢弃并递增 `dropped_access_count`，节流输出一条摘要告警，热路径微秒级返回。
     - 关键流（`audit` / `security` / `error`）：绝不静默丢弃。但**真实踩坑警示**：如果降级方案是“在请求协程里同步直写文件 + 每行 `flush()`”，一旦遇到宿主机磁盘卡顿（EBS/NFS 抖动），会直接把整个 asyncio 事件循环冻死！正确改法是把降级直写投递到**独立受限线程池（或异步写 stderr / 专用内存紧急环形缓冲 + 失败熔断告警）**，既保住事件循环不被磁盘拖垮，又尽最大努力保留关键审计。
  2. **多进程日志轮转与防“活进程文件被删”取舍**：传统的 `TimedRotatingFileHandler` 在多进程下同时 rename 会互相覆盖、丢日志。按 `pid` 隔离（结合 UTC 日切 + 20MB 大小切分）彻底解决写冲突；但由此带来一个新问题——清理归档协程怎么知道某个 `pid` 的当前日志已经写完了？解法是在归档前用 `os.kill(pid, 0)`（结合进程启动时间/文件 mtime 防 PID 复用）确认原进程已死，再压缩为 `.gz.tmp` 后原子 `os.replace` 为 `.gz`，即使归档中途断电也不会留下半截损坏的压缩包。
  3. **磁盘水位守卫（`DiskGuard`）的热路径零开销取舍**：绝不能每打一条日志就调 `statvfs` 查磁盘。由后台定时任务每 5–10 秒采样一次磁盘使用率，把状态机（`NORMAL -> WARN -> CRITICAL`）写进无锁原子变量。热路径只读一个布尔/枚举：`WARN` 触发提前压缩与清理，`CRITICAL` 自动停写低优 `access` 日志，给核心业务和审计留出保命空间。
  4. **结构化日志全链路与“入站路由未匹配”取舍**：纯 ASGI 中间件在刚收到请求时，FastAPI 还没做路由分发，此时读 `scope.get("route")` 一定是空的，直接拿原始 `path` 当指标标签会导致高基数爆炸（如 `/orders/12345` 撑爆 Prometheus）。必须在 `await self.app(scope, receive, send)` **完成后**（或 `finally` 里）再去取 `scope.get("route").path` 写入指标和访问日志，同时记录下游鉴权后写进 `ContextVar` 的 `actor_id`。
  5. **周期调度缺口补齐**：归档与过期清理不能只在进程启动时跑一次——长期运行几个月不重启的常驻服务会把磁盘撑爆。必须把 `LogMaintenanceRuntime` 挂进常驻周期调度器（如每 15 分钟巡检），并用文件锁（`flock`）确保同一台机器多副本不会同时压缩同一个历史文件。

- **追问链（3 跳）**：
  - **第一跳**：如果容器部署在 K8s 里，业界主流建议应用直接打 JSON 到 `stdout` 交给节点侧 FluentBit/Vector 采集，为什么还要自建本地多进程分流落盘和归档？
    - 答：要看部署形态。K8s 集群内标准无状态微服务确实应优先 `stdout` + 节点 DaemonSet 采集，避免容器可写层膨胀；但两类场景必须有本地分级落盘能力：① 裸机/单机/边缘部署（无集中日志栈）或高合规本地留痕要求；② 安全审计流要求与普通高频 `access` 流物理隔离且不能因为容器运行时 stdout 管道满而被阻塞/丢行。自建架构的“队列分级背压 + 纯 ASGI 上下文 + 副本脱敏”同样适用于 stdout/OTLP 输出通道。
  - **第二跳**：你用 `os.kill(pid, 0)` 判断老进程是否存活，如果容器重启后新进程刚好复用了同一个 PID，会不会把新进程正在写的日志当成死日志压缩删掉？
    - 答：问到点子上了！单靠 `os.kill(pid, 0)` 在极小概率的 PID 复用（尤其是容器里 PID 号段小）场景下确实可能误判。加固方案很简单：文件名里带上 `pid + process_start_boot_ts`（或进程唯一随机 `instance_id`），归档时同时校验“不是当前活跃实例且 `mtime` 超过静默窗口（如 60s）”，或者把 `flock` 非阻塞尝试加锁作为死活判据——**进程退出内核自动释放 `flock`**，彻底免疫 PID 复用。
  - **第三跳**：异步队列里的日志如果在进程收到 `SIGTERM` 优雅停机时还没来得及刷完，怎么保证最后几条关键报错和审计不丢？
    - 答：注册优雅停机钩子（ASGI `lifespan` shutdown）：先停接入新请求并等在途请求结束，再向日志队列塞入哨兵（sentinel）停止标记，主线程等待后台写盘线程在限定宽限期（如 5s）内排空队列并 `fsync` 关闭文件描述符，最后才退出进程。

- **及格线 / 加分 / 红旗**：
  - 及格：结构化 JSON 日志、异步队列防阻塞、日志脱敏、按大小/时间轮转与清理。
  - 加分：点破 Starlette `BaseHTTPMiddleware` 对 SSE/`ContextVar` 的坑、讲清分级背压与防同步直写冻死事件循环、`flock` 防 PID 复用原子归档、`DiskGuard` 异步采样与入站路由延迟取模板。
  - 红旗：在 async 路由里同步写磁盘且每次 `flush`；多进程共用一个 `RotatingFileHandler`；直接在原 `LogRecord` 上脱敏破坏其他 handler；用原始 URL 路径做监控指标 label。

---

**Q11.7【实战·L4·安全】设计面向异构 Coding Agent（Codex / OMP / Pi / Claude Code）的统一配置分发、密钥零落盘与插件/Hook 供应链治理系统。**

> 场景白话：一个平台同时托管了好几种不同的 Coding Agent，它们各自的配置文件格式五花八门（JSON、TOML、YAML、Markdown Skills、MCP Server 清单、自定义 Hook 脚本）。用户要在控制台上改模型配置、装 Skills/MCP、启用 Hook。这里有三大难题：第一，不能因为支持 4 种 Agent 把控制面代码写成一团浆糊；第二，API Key 绝不能明文落到持久化磁盘或被用户顺手改配置时读回来泄密；第三，Hook 本质是可执行代码，用户审核时看的是合法代码、点确认那一秒如果被人偷偷替换了文件怎么办？

参考思路：

- **分层架构骨架（原生适配器隔离 → 预览/确认双阶段分发 → AST 级脱敏与内存卷注入 → Hook 供应链哈希锚定 → 密钥无感轮换通道）**：
  1. **原生方言纯函数隔离层（`native/{codex,omp,pi,...}`）**：每种 Agent 的配置渲染、路径布局、Schema 校验封装为纯逻辑包，**硬性架构约束：严禁导入 SQLite、HTTP、K8s `client-go`**，只做数据结构变换与单测全覆盖。
  2. **配置下发两阶段状态机（Preview + Confirmed Async Dispatch）**：修改 Skills/MCP 等高影响配置时，先返回渲染后的 diff 预览与内容 `SHA-256` `Confirmation` 令牌；正式提交校验令牌后快速返回 `accepted`，单实例串行异步下发。
  3. **密钥零落盘与语法树级脱敏层**：配置中明文密钥不进普通 ConfigMap 或工作区 PVC；用语法树（如 `yaml.v3` `*yaml.Node`）做精确脱敏后才进持久化数据库，真密钥进 K8s Secret 并以内存卷或 projected 卷（禁 `subPath`）注入。
  4. **插件与 Hook 信任解耦治理层**：把“安装插件（文件落盘）”与“信任并启用可执行 Hook”拆成两个独立权限动作，强制源码哈希审查防 TOCTOU。
  5. **控制面-Worker 运维通道层（NDJSON + Make-Before-Break 轮换）**：控制面通过长连接运维通道下发热配置，支持连接代数隔离与凭证无缝轮换。

- **五个核心决策点与工程取舍**：
  1. **防读后改与异步串行下发（`handedOff = true` 锁移交模式）**：下发配置要跨网络通知 Worker 重载，可能耗时数秒，不能让 HTTP 请求傻等，但也不能同时并发下发两版配置把文件写花。解法是：**请求线程先通过 `WaitLock` 拿到该实例的细粒度互斥锁 → SQLite 双版本 CAS 将配置状态写为 `accepted` → 置 `handedOff = true` 把 `unlock()` 回调的所有权移交给后台下发 goroutine → HTTP 立刻返回 202**。后台下发前把状态标为 `dispatched`；如果中途断连、超时或控制面重启，一律收敛为 `unknown`，**绝不盲目自动重放**旧配置覆盖用户新改动。
  2. **YAML AST 脱敏 vs 正则脱敏 + 禁用 `subPath`**：用正则去脱敏 YAML 极易被多文档（`---`）、重复键覆盖、YAML Anchor/Alias 引用（`&a` / `*a`）绕过。正确做法是直接解析 `yaml.v3` 的 `*yaml.Node` 语法树：**显式拒绝多文档、拒绝同层重复键、拒绝在凭据位使用 Alias**，把 15 个敏感凭据键和 HTTP `headers` 节点精准替换为哨兵占位符（如 `__AGENTPLATFORM_REDACTED__`），真值单独写入 `<id>-omp-models` Secret。挂载到容器时**绝不用 `subPath`**（K8s 里 `subPath` 绑定的是单文件 inode，Secret 更新后容器内永远看不到新值），改用 `projected` 目录挂载；而需要拼合生成的敏感 MCP 配置则只在 `emptyDir: {medium: Memory}`（如 `/run/platform-mcp` tmpfs）里运行期重建，真正做到密钥零落盘。
  3. **Hook 供应链 TOCTOU 防护**：Coding Agent 的 Hook 往往在工具调用前后直接执行 Shell/JS，等价于给沙箱里塞了后门。因此安装插件默认**禁用全部 Hook**；用户发起 `Review` 时，Worker 实时读取 Hook 源码计算 `currentHash` 并返回全文供人审查；用户点击 `trust/enable` 时必须同时传 `confirmed=true + key + currentHash`，Worker 在启用瞬间再次计算文件真实哈希，**哪怕只多了一个空格也直接报 `native-hook-review-stale` 拒绝启用**。
  4. **Go-TS 运维长连接的“连接代数”与半帧撕裂防护**：控制面（Go）与 Worker 运维进程（TS `ops-runtime`）跑 TCP NDJSON 协议（设 4MiB 帧上限防内存炸弹、带 `ProtocolVersion` 协商）。网络抖动重连时最容易踩两个坑：一是旧连接的断连回调晚到，误把刚建好的新连接删了——用单调递增的连接代数 `gen` 严格比对，只清理同代连接；二是写一半超时取消只放弃等待但不关底层 socket，导致残余半帧黏在下一条 JSON 前把整条通道毁掉——用 `context.AfterFunc` 在取消/超时瞬间立即 `detach` 并关闭底层连接强制重连。
  5. **运维密钥的 Make-Before-Break 热轮换**：运维通道密钥存在 `<id>-ipc` 目录投影挂载，Worker 侧 `TokenSource.Watch` 监听目录变更。轮换时**先用新密钥建新连接并完成握手验权，新通道健康后才切换活跃指针并关闭旧连接**（新握手失败则旧通道继续保底不中断）；实例销毁 `Unregister` 时置 `tombstone` 标记，防止异步重连协程把已销毁实例的通道复活。

- **追问链（3 跳）**：
  - **第一跳**：`handedOff = true` 把 `unlock()` 移交给后台 goroutine 后，如果后台 goroutine 发生未捕获的 `panic`，这把实例锁是不是就永久死锁了？怎么兜底？
    - 答：必须有双保险：第一，后台 goroutine 入口第一行就是 `defer unlock()` 再叠加 `defer recover()`（记错误日志并把本次下发标记为 `unknown`/`failed`），注意 Go 的 defer 是后进先出，所以 `defer unlock()` 写在最前面保证即使 `recover` 捕获了 panic 也一定会释放锁；第二，主路径在 `go func()` 之前如果任何步骤提前返回，因 `handedOff` 仍为 `false`，主路径的 `defer` 会立刻释放锁，彻底消除两头漏释放。
  - **第二跳**：如果 MCP Server 本身以命令行参数或环境变量读取密钥，即使配置文件存在内存卷 `/run/platform-mcp` 里，Agent 执行 `ps aux` 或读 `/proc/<pid>/environ` 岂不是也能偷到密钥？
    - 答：非常犀利。两层纵深防线解决：① 最高安全档位采用“宿主机代理模式”（`runhost`），密钥根本不进沙箱，沙箱内只配本地无密钥代理地址，真实鉴权头由宿主机代理在出站时注入；② 若必须沙箱内直连，通过文件描述符（FD）传递或受权限保护的 tmpfs 文件读取（不走命令行和环境变量），并用 Bubblewrap / `hidepid=2` 隔离不同进程间的 `/proc` 可见性。
  - **第三跳**：不同 Agent（Codex、OMP、Claude Code）演进极快，每隔几周就改配置格式，怎么保证适配器架构不腐化？
    - 答：强守“纯函数适配层 + 黄金快照测试（Golden Tests） + 版本能力声明”：每个 `native/<agent>` 包只依赖不可变领域输入、产出目标文件树与能力版本号，升级镜像前自动校验当前工作区能力版本，**禁止静默降级**；变更配置格式只需更新对应纯函数包与黄金测试，不动控制面调度和存储一行业务代码。

- **及格线 / 加分 / 红旗**：
  - 及格：多 Agent 适配器解耦、密钥存 Secret 不明文落业务库、Hook 需要人工确认后启用。
  - 加分：拿出 YAML AST 脱敏拒多文档/Alias、解释 `subPath` 为什么破坏热更新、说明 `emptyDir: Memory` 零落盘、Hook `currentHash` 防 TOCTOU、`handedOff` 锁移交与 `gen` 连接代数防误杀。
  - 红旗：用正则表达式脱敏 YAML/JSON；用 `subPath` 挂 Secret 还以为能热更新；安装第三方插件时自动开启全部 Hook；配置下发超时后无脑重试覆盖用户更新的版本。

---

**Q11.8【实战·L4·架构】设计支持长输出流式回放的 Agent 事件观测推送网关（协商式增量流 + 双层长轮询 vs WebSocket 背压 vs SSE 选型，以及挂起态权限变更隔离）。**

> 场景白话：一个自主 Agent 跑 20 分钟，吐出几万字推理、几百次工具调用和日志。用户既要在网页上实时看打字机一样的流式输出，也可能切走标签页过 5 分钟再回来续看，甚至手机端、桌面端和老客户端同时在看同一个会话。与此同时，管理员可能就在用户挂着长连接等待的时候，把该用户的权限回收了。这套事件存储、流式推送和权限隔离怎么设计？

参考思路：

- **分层架构骨架（事件追加存储 → 协商式增量裁剪 → 双层唤醒与限流网关 → 挂起后重鉴权守卫 → 多端消费协议）**：
  1. **只追加事件日志层（Event Log + Sequence）**：每个会话维护单调递增 `seq`，落盘只存增量片段（`textDelta` / `toolStart` / `toolResult` / `status`），避免每次吐一个 token 就把整段全文快照重写一遍。
  2. **协议协商转换层（`delta=1` vs `delta=0`）**：根据客户端查询参数或能力头动态决定下发格式——新客户端拿 `textDelta` 增量（存储与带宽实测降低 **98.9%**，回放提速 **21.9×**），老客户端在网关层按需在线拼接兼容，不强迫全端同步升级。
  3. **双层长轮询 / 事件推送层**：
     - **内层（Control Plane ↔ Worker）**：控制面维护到每个活跃 Worker 的轻量唤醒通道（按会话复用单条上游连接，避免 100 个前端看同一个会话就建 100 条到 Worker 的连接）。
     - **外层（Client ↔ Control Plane）**：面向浏览器/客户端提供基于游标 `after_seq` 的长轮询或 SSE/WebSocket 推送，配合挂起连接池限流。
  4. **挂起态安全守卫层（`ConversationAuthGuard`）**：把“进门前鉴权”升级为“进门前鉴权 + 唤醒放行前二次重验权限与 Worker 代际”。

- **五个核心决策点与工程取舍**：
  1. **事件存储为何必须增量（Delta）而不是快照（Snapshot）**：如果 Agent 一条消息输出 10,000 字符、分 2,000 次事件吐出，存累计全文快照的总写入量是 $O(N^2)$（约 10MB 写放大），回放时网络和前端解析全被拖死。改成 `textDelta` 增量后写入变为 $O(N)$，存储与传输带宽直接砍掉 **98.9%**、历史回放提速 **21.9×**；同时在消息完成（finalized）时可选归并一条完整块，兼顾实时流低放大与长历史快速加载。
  2. **三种推送协议的务实选型（双层长轮询 vs SSE vs WebSocket）**：
     - **WebSocket（带 Credit 背压）**：适合**双向高频交互**（如终端 PTY Stdin/Stdout 桥接、在线取消指令），但穿过企业代理/LB 维护粘性状态成本高，且浏览器原生 WS API 不方便自定义鉴权头。
     - **SSE（Server-Sent Events）**：适合**纯服务端单向持续推送**（如 LLM 逐 token 吐字），基于标准 HTTP、原生支持 `Last-Event-ID` 断点续传，但在 HTTP/1.1 下受浏览器同域 6 连接上限约束（必须走 HTTP/2）。
     - **双层长轮询（Long Polling + Cursor）**：在控制面需要严格控制单机连接数、频繁做精细权限重验、且前端需要跨代理极强穿透性时极其实用——每次带 `after_seq` 挂起，有新事件立即返回一批合并事件并释放连接，天然自带**客户端消费速率背压**（客户端处理慢就不会发起下一次拉取），配合 `maxParkedEventWaiters=128` 限流即可稳住内存。
  3. **严禁在挂起等待期间持有数据库事务/连接**：这是 SQLite WAL 和 PostgreSQL 连接池最经典的踩坑点。如果在 SQLite 事务里 `select` 等新事件，读事务会死死钉住 WAL 的读水位，导致 checkpoint 彻底卡死、WAL 文件无限膨胀；在 PG 里则会瞬间把连接池打干。铁律是：**查完现有增量立刻关闭事务/归还连接 → 纯内存 channel 挂起等唤醒 → 被唤醒后再新开短事务查增量**。
  4. **挂起态权限变更与 Worker 代际漂移隔离**：假设用户 A 在 10:00:00 合法通过鉴权并进入 30s 长轮询挂起；10:00:05 管理员撤销了 A 的会话权限，或者该工作区被销毁重建成新代际 Worker；10:00:08 产生了一条敏感新事件把 A 唤醒。如果唤醒后直接把事件吐出去，就是严重的**越权信息泄露**！因此必须在**被唤醒准备回包前**强制再跑一遍 `ConversationAuthGuard`，重验用户最新权限以及目标 Worker 的代际（`generation`/`podUID`），任一不符立刻 `403`/`409` 掐断。
  5. **防惊群与慢消费者保护**：100 个观察者同时挂在同一会话上时，新事件到达如果立刻把 100 个连接全唤醒同时冲去查库，会造成读放大。采用**单会话共享内存环形缓存（或单次拉取扇出）+ 批量合并微窗口（如 20–50ms）**，把 100 次查库合成 1 次内存读取；对超出 `maxParkedEventWaiters` 上限的请求返回带 `Retry-After` 的降级短轮询或 `429`，优先保护控制面整体稳定。

- **追问链（3 跳）**：
  - **第一跳**：如果采用 SSE 推送，同样存在“连接建立后 5 分钟内用户权限被回收”的问题，SSE 怎么实现挂起态权限重验？
    - 答：两条防线结合：① 订阅控制面的权限变更/会话撤销事件总线，一旦某用户或会话的权限版本号递增，立刻触发该用户关联的所有活跃 SSE/WS 连接的 `cancel()` 强制断开重连；② SSE 自身也设心跳与周期性重验（例如每 30–60s 或在推敏感事件前过一次本地带短 TTL 的权限缓存校验），避免单靠长连接建连时的一次校验“一张门票看一整天”。
  - **第二跳**：如果一个超长会话跑了 10 万条事件，新打开页面的用户从 `after_seq=0` 开始拉取回放，会不会把浏览器和网关都卡死？
    - 答：增量流只适合“热回放”和实时追尾。超过阈值（如每 500 条事件或每轮 Assistant 消息结束）后台异步生成**消息级折叠快照（compacted message summary）**；新打开页面默认加载最近 N 轮折叠消息 + 从最新 `seq` 订阅实时增量，用户往上翻历史再按游标分段拉取，彻底消除首屏回放雪崩。
  - **第三跳**：双层长轮询里，如果事件刚刚发生在新一次长轮询发起前的 5 毫秒（Lost Wakeup 竞态），客户端是不是要傻等满 30 秒超时？
    - 答：绝对不能靠盲等！标准无竞态写法是**先订阅唤醒信号（或拿到当前内存唤醒版本号 `notifyVer`）→ 再查一次数据库有没有 `seq > after_seq` 的新事件 → 没查到才带着该 `notifyVer` 进入挂起等待**；如果查库期间新事件到了，`notifyVer` 已经变了，挂起函数立刻返回而不是睡死，彻底消灭 Lost Wakeup。

- **及格线 / 加分 / 红旗**：
  - 及格：区分增量与快照、对比长轮询/SSE/WS 适用场景、基于游标 `seq` 断点续传。
  - 加分：指出不在事务内长轮询（保 SQLite WAL checkpoint / PG 连接池）、挂起唤醒后重验权限与 Worker 代际、协议协商兼容老端（`delta=1/0`）、防 Lost Wakeup 的先订阅后查库顺序。
  - 红旗：每次吐 token 都全量重写整条消息；在数据库事务里 sleep 等待推送；只在长连接建连瞬间做一次鉴权，权限回收后长连接还能一直偷看新输出。

---

**Q11.9【实战·L5·架构】架构演进题：把现有“单副本控制面 + SQLite WAL + 单 RKE2 集群”的 Agent Platform 平滑演进为“多副本高可用控制面 + PostgreSQL + 多集群弹性调度”，分阶段怎么拆、哪些地方最容易翻车？**

> 场景白话：你的 Agent Platform 现在跑在一台机器的单副本 Go 控制面 + 本地 SQLite WAL + 单个 RKE2 集群上，几百个实例很稳、运维极轻。现在业务爆发，要求抗单机故障（控制面多副本 HA）、支撑上万并发工作区、跨多地域/多 K8s 集群弹性调度。不能停服推倒重写，怎么分阶段平滑拆解？老架构里那些依赖“单进程内存”的隐性假设，哪几个迁到分布式环境最容易直接翻车？

参考思路：

- **总体演进原则（先拆隐性单机假设，再换存储，最后扩多集群）**：
  - **切忌一上来就直接起 3 个副本换 PG**：单副本架构里大量正确性其实是**隐式靠“进程内互斥锁 + 单一 Reconciler + 本地长连接句柄”保住的**。必须按“可观测与接口抽象 → 存储与分布式锁迁移 → 控制面无状态化与选主 → 多集群联邦调度”四个可灰度、可回滚的阶段推进。

- **四阶段平滑演进路线**：
  - **Phase 1：存储抽离与 SQL 方言收敛（单副本下完成 SQLite → PostgreSQL 切换）**
    - 把现有 `Store` 端口下的 SQL 收口，补齐 PostgreSQL 适配器（保留 SQLite 供本地开发/单机版）。
    - 重点处理方言差异：SQLite 的 `BEGIN IMMEDIATE` 全库写锁 → PG 的 `READ COMMITTED` + 显式行锁 `SELECT ... FOR UPDATE` + `SAVEPOINT`；`INTEGER PRIMARY KEY` / JSON 字段 / 时间戳精度统一对齐；写双写或停机短窗口一次性迁移校验工具，**在依然只有 1 个控制面副本的前提下先切稳 PostgreSQL**，把“换库风险”与“多副本并发风险”彻底拆开。
  - **Phase 2：进程内状态外置与单活组件选主（单集群多副本 HA）**
    - 梳理并消灭所有单机内存依赖（见下方五大翻车重灾区）：
      1. **单一 Reconciler 与 Cron 调度器**：用 K8s `coordination.k8s.io/v1` `Lease`（或 PG Advisory Lock）做 Active-Standby 选主，保证任意时刻全集群只有一个活跃 Reconciler 和 Cron 触发器，切主时带**租约代际 Fencing Token** 写入 DB 校验，防脑裂双写。
      2. **细粒度实例锁（`KeyedLock`）**：单机内存锁拆分为“数据库状态机乐观锁 CAS（`version`）+ 分布式短租约（PG Advisory Lock / Redis Redlock 替代方案更推荐直接用 PG 行锁/租约表）”双层护栏——真正守住状态一致性的是数据库 CAS，分布式锁只用于减少无效并发碰撞。
      3. **长轮询唤醒（`wakeInbox`）与事件推送**：从内存 channel 升级为 PG `LISTEN/NOTIFY`（中小规模）或 Redis Pub/Sub / NATS（大规模）跨副本广播，任何副本写入新事件都能唤醒挂在另一副本上的客户端。
  - **Phase 3：控制面与长连接网关解耦（Worker 运维通道与观测扇出分离）**
    - 把 `workerops`（Go-TS TCP `:4600` 长连接）从控制面 API 进程剥离为独立的有状态连接代理层（或基于一致性哈希分片的 `Edge Gateway`），控制面 API 彻底变成纯无状态副本，通过 RPC/消息总线向持有目标 Worker 长连接的网关节点转发运维指令。
    - 原本 `handedOff = true` 交给本地后台 goroutine 的异步配置下发，演进为**持久化任务表 + `FOR UPDATE SKIP LOCKED` 队列消费**，彻底解决单副本重启任务悬空变 `unknown` 的痛点。
  - **Phase 4：多集群调度与跨集群数据面打通（Cell 单元化架构）**
    - 引入 **Cluster Registry & Placement Scheduler**：给每个工作区/租户持久化绑定 `cluster_id`（一旦创建带 PVC 绑定到某集群，生命周期内严禁跨集群静默漂移；无状态一次性任务可按各集群水位、GPU/CPU 余量、地域延迟动态调度）。
    - 推荐采用 **Cell 单元化**而非让一个中心控制面直连全球 20 个集群的 APIServer：全局一层薄 Router 管租户归属、配额和路由，每个地域/集群内部署自治的 Control Plane Cell（含本地 Gateway + Central Paseo + K8s 集群），单个集群故障爆炸半径严格锁在单 Cell 内。

- **五个最容易翻车的隐性假设（面试官必考）**：
  1. **隐性假设 1：“内存锁 `createMu` / `KeyedLock` 锁住了并发”** → 多副本下副本 A 和副本 B 各自拿各自的进程内存锁，同时调用 K8s API 创建同一个工作区或同时执行 `Release` vs `Resume`，直接造成资源孤儿或状态反转。**解法**：一切状态迁移必须下沉到 PG 唯一约束 + 白名单 `WHERE status = ... AND version = ...` 条件 CAS，K8s 侧利用确定性对象名 + `resourceVersion` 幂等兜底。
  2. **隐性假设 2：“LLM Gateway 内存 `ExecAuth` 令牌表全局唯一”** → 多副本网关下，一次性任务配额限 10 次，打到 3 个副本就能白嫖 30 次；或者控制面只向 1 个网关副本下发了撤销指令，另外 2 个副本还在放行。**解法**：执行令牌状态与配额迁入共享低延迟存储（Redis Lua 原子扣减 + 撤销事件广播订阅），网关本地仅缓存短 TTL 只读元数据或按令牌哈希固定路由。
  3. **隐性假设 3：“`handedOff = true` 后台 goroutine 没跑完只是偶发重启”** → 多副本滚动发版频率高得多，且 HPA 缩容会频繁杀 Pod，如果异步配置下发和 Provision 仍靠进程内存 goroutine 驱动，每次发布都会制造大量 `unknown` 和半拉子状态。**解法**：改用数据库持久化的 Desired State / Generation 驱动（Kubernetes Controller 哲学），任何副本重启后扫表即可无缝接续收敛。
  4. **隐性假设 4：“SQLite 单写者串行隐藏了 PG 下的竞态与死锁”** → SQLite WAL 同一时刻只有一个写事务，很多没加行锁的“先查后改”逻辑在 SQLite 下永远不会撞出 Lost Update；切到 PostgreSQL 多连接并发写后，**藏了半年的 Lost Update、事务 `aborted`、多行锁死锁会在上线第一周集中爆发**。**解法**：切库前必须审计全部写事务，补齐 `SELECT ... FOR UPDATE`、统一锁序与并发压测回归套件。
  5. **隐性假设 5：“一个控制面管多集群的跨网延迟与证书信任”** → 跨地域直连远程集群 APIServer 和 Worker `:4600` 端口极易因公网/专线抖动导致健康检查误判、集体触发故障恢复风暴；且多集群共用同一套 CA 一旦某个边缘集群失陷会危及全网。**解法**：每集群独立签发中间 CA + URI SAN 带入 `cluster_id` 命名空间，优先 Cell 单元化自治，跨集群仅传控制面元数据与摘要。

- **追问链（3 跳）**：
  - **第一跳**：Phase 2 做了 Lease 选主，但老主节点发生长时间 GC 停顿或网络分区（假死），新主节点上位后老主又恢复了，老主手里还在执行一条 `Scale 0` 或 `Purge` 指令打向 K8s APIServer，怎么防止“僵尸主节点（Zombie Leader）”搞破坏？
    - 答：光靠 Lease 租约时间防不住网络延迟和 GC STW，必须引入 **Fencing Token（单调递增的 `epoch/term`）**。写数据库时带 `WHERE leader_epoch <= $epoch` 拒掉老主；写 K8s 资源时把 `epoch` 写进对象 annotation 或由 K8s Admission Webhook / 乐观锁 `resourceVersion` 校验；同时进程自身在租约续期失败时立刻 `cancel` 全局领导上下文并主动退出（fail-fast）。
  - **第二跳**：从单集群扩到多集群后，如果某个集群满载或整体机房故障，常驻工作区（挂了 RWO PVC）怎么容灾？
    - 答：要诚实区分两类容灾成本：一次性任务无状态，调度器秒级切到健康集群即可；常驻工作区绑死本地块存储（RWO PVC），跨集群热迁移成本极高。务实做法是“代码资产归 Git + 周期性异步对象存储快照（只存关键工作区配置/未提交补丁）”，机房级故障时在备用集群基于快照和 Git 重建工作区，把 RTO/RPO 明确写进 SLA，不吹虚无缥缈的跨洲存储双活。
  - **第三跳**：如果公司当前只有 200 个活跃工作区，业务方却要求一步到位直接上 Phase 4 多集群 + 微服务化，你会怎么劝？
    - 答：算投入产出账。单副本控制面 + SQLite WAL 在千级以下规模下运维成本接近零、延迟亚毫秒级，盲目提前拆多集群和微服务会立刻引入分布式事务、脑裂、跨网排障和 3 倍研发运维税。正确姿态是**现在守住清洁接口边界（如 `Store` 接口隔离、纯函数适配器、显式 CAS 状态机），等真实瓶颈指标（如单库写等待 >50ms、单集群 Pod 配额逼近上限、或有明确 SLA 双活合规要求）触发再按 Phase 1→4 逐级点火**。

- **及格线 / 加分 / 红旗**：
  - 及格：知道要换 PostgreSQL、用选主解决多副本 Reconciler 冲突、用消息队列代替内存通信、能拆出分阶段迁移步骤。
  - 加分：精准命中 SQLite 单写者迁移到 PG 会暴露 Lost Update、点出 `KeyedLock`/`handedOff`/`ExecAuth` 等单机隐性假设、给出 Fencing Token 防脑裂、提出 Cell 单元化而非单点大一统控全球。
  - 红旗：建议停服重写；把 SQLite 直接换驱动连 PG 就敢开 3 副本跑；忽略 LLM Gateway 内存配额和 Worker 长连接的分布化问题。

---

## 11.2 结合简历的 Take-home / 白板核心代码设计题

**Q11.10【实战·L4·Go后端】手撕核心并发组件（Go）：实现一个支持 waiter 引用计数取消、绝不缓存历史结果的 `AdmissionSingleflight`，并配套一个支持全局内存上限与读完即释的 HTTP 请求体缓冲包装器。**

> 场景白话：这题来自 `Agent Platform` 两个最吃并发基本功的真实组件。第一个用于准入探测（如同时 50 个请求查同一个 Worker Pod 的桥接就绪状态）：我们希望合并成 1 次探测，但**标准库 `x/sync/singleflight` 有两个硬伤**——如果第 1 个调用方取消了 `ctx`，会连累后面 49 个一起取消（或者传 `Background` 导致 50 个全取消了后台还在白跑）；并且我们绝不缓存历史结果，下一次请求必须拿最新状态。第二个用于网关 `:8082` 入口：要校验 JSON 里的 `model` 必须缓冲请求体，但全局在途字节数不能超上限，且上游 `Transport` 一读完请求体就必须立刻释放配额和切片内存，不能等几十秒的 SSE 响应结束才放。

### 核心设计逻辑与关键坑点

1. **`AdmissionSingleflight` 三个必须守住的不变量**：
   - **所有等待者都取消才取消后台探测**：每个 `flight` 维护 `waiters int` 与后台探测专属的 `cancel context.CancelFunc`。每次调用 `waiters++`；当某调用方 `<-ctx.Done()` 退出时，在锁内 `waiters--`，**仅当 `waiters == 0 && !f.done` 时**才调用 `f.cancel()` 并提前从 map 摘除该 `flight`（防止新来者搭上一班即将被取消的顺风车）。
   - **绝不缓存历史结果**：后台探测 goroutine 结束写入 `val, err` 后，在锁内检查 `m[key] == f` 就立刻 `delete(m, key)`，然后 `close(f.ch)` 唤醒仍在等待的调用方。完成后任何新来的请求都会开启新一轮探测。
   - **防 `panic` 导致等待者永久卡死**：后台 goroutine 必须 `defer recover()`，把 `panic` 转成错误或明确传播，确保 `delete(m, key)` 和 `close(f.ch)` 100% 执行。

2. **`BoundedBodyPool` + `ReleaseOnEOFBody` 三个必须守住的不变量**：
   - **先预留再读体（防 OOM）**：已知 `ContentLength >= 0` 时预留 `ContentLength`（超单请求上限直接 `413`）；未知长度（chunked）时按 `maxSingleBody` 悲观预留，读完后再把多预留的差额退还（或全额绑定直到上传结束），超全局上限直接 `503` 零上游触达。
   - **移交所有权后的精确释放在 `Read` EOF 与 `Close` 之间竞态安全**：`httputil.ReverseProxy` 默认会包装 `req.Body` 且不转发 `Close`，所以在 `RoundTrip` 里直接替换 `req.Body = upload`、`req.GetBody = nil`，并置 `handedOff = true`。`upload` 内部加 `sync.Mutex` 保护 `releaseLocked()`，做到幂等释放——无论是 `Read` 读到 `reader.Len() == 0` 触发释放，还是异常中断时 `Transport` 调用 `Close()` 触发释放，都严格只 `unreserve` 一次，且立即 `reader.Reset(nil)` 切断对底层 `[]byte` 的引用让 GC 回收。
   - **未移交前的 `defer` 兜底**：如果读体报错、JSON 解析失败或模型校验拒绝，还没走到 `RoundTrip`（`!handedOff`），外层 `defer` 负责调 `Close()` 归还全局缓冲额度，杜绝内存配额泄漏。

### 核心 Go 实现骨架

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

### 追问链（2 跳）
- **第一跳**：`AdmissionSingleflight` 里，为什么 `if g.flights[key] == f` 这个指针相等判断不能省？
  - 答：因为当最后一个 waiter 取消时已经提前 `delete(g.flights, key)` 了，此时紧接着可能有一个新请求进来为同一个 `key` 创建了全新的 `f2`。如果老的 `run()` 在 `defer` 里不检查 `g.flights[key] == f` 就直接 `delete(g.flights, key)`，就会把正在跑的 `f2` 从 map 里误删，破坏新一轮的合并去重。
- **第二跳**：`ReadAndReserve` 里为什么已知 `ContentLength >= 0` 时，读完 `io.ReadFull(limited, body)` 还要再探 `extra [1]byte`？
  - 答：校验客户端实际发送的字节数是否超过声明上限或构造畸形流，利用 `http.MaxBytesReader` 在读到多出来的第 1 个字节时精确返回 `*http.MaxBytesError`，确保映射成 `413 Payload Too Large` 而不是静默截断。

- **及格线 / 加分 / 红旗**：
  - 及格：写出基于 map + channel 的 Singleflight 与带锁全局字节计数器。
  - 加分：精准写出 `waiters` 引用计数取消、指针相等校验防误删新航班、chunked 退还差额、`Read` 见 `Len()==0` 即释放切片引用、`handedOff` 所有权边界。
  - 红旗：直接把第一个调用方的 `ctx` 传给后台探测；`Read` 和 `Close` 不加锁或重复 `Unreserve` 导致全局配额减成负数；未在 `releaseLocked` 里清空 `bytes.Reader` 引用导致内存一直拖到上游 SSE 结束。

---

**Q11.11【实战·L4·Go后端】手撕核心状态与锁组件（Go）：实现一个按实例 ID 隔离、带引用计数回收、支持 `TryLock` 与防 `select` 取消误拿锁的 `KeyedLock`，并结合白名单有限状态机完成休眠 `Release` 的 CAS 并发保护。**

> 场景白话：控制面管着几百个容器实例，每个实例的 K8s 建删/扩容/休眠可能耗时几十秒。我们不能用一把全局锁把所有实例串行化，必须按 `containerID` 隔离锁；同时 map 里不能只增不删导致内存泄漏；还需要支持带超时的 `WaitLock`、非阻塞 `TryLock`（给定时 Reconciler 跳过正在操作中的实例用）。更要命的是 Go 里 `select` 两个分支同时就绪时会随机选，万一锁刚好释放且 `ctx` 也刚好取消，绝不能把锁偷偷交给已取消的调用方造成永久死锁。最后把这把锁和 5 态白名单 FSM 拼起来，写出正确的休眠 `Release` 流程。

### 核心设计逻辑与关键坑点

1. **为什么不用 `sync.Mutex` 而用缓冲为 1 的 `chan struct{}` 做实例锁**：
   - `sync.Mutex` 不支持 `select` 监听 `ctx.Done()` 超时取消，也不容易在取消与拿锁竞态时做原子控制；1 缓冲 channel `held := make(chan struct{}, 1)` 天然同时支持 `Lock`（阻塞发送）、`TryLock`（`select + default`）和 `Wait(ctx)`（`select` 监听 `ctx.Done()`）。
2. **`select` 双就绪取消误拿锁的经典坑**：
   - 在 `Wait(ctx)` 里，`case op.held <- struct{}{}:` 和 `case <-ctx.Done():` 同时就绪时，Go 运行时伪随机二选一。如果恰好进了 `op.held <- struct{}{}`，而调用方其实已经超时/取消，**如果不复查 `ctx.Err()`，或者返回错误前忘了 `<-op.held` 释放锁，这个实例就会永久死锁**！正确做法是在拿到 `op.held` 后第一行复检 `if err := ctx.Err(); err != nil { unlock(); return nil, err }`。
3. **引用计数安全回收 map 项（防删错刚新建的锁）**：
   - 必须在 `l.mu` 保护下 `acquire` 时 `refs++`、`release` 时 `refs--`，且仅当 `op.refs == 0 && l.locks[id] == op` 才 `delete`。最关键的顺序是 **`unlock()` 必须先 `<-op.held` 释放锁，再 `release(id, op)` 减引用计数**——否则把计数减到 0 删了 map 项，而持锁者还没放通道，后来的请求会建出一把新锁与老持锁者同时并发进临界区！
4. **休眠 `Release` 的硬顺序与白名单 FSM 单一真源**：
   - 硬顺序：`IPC Unregister`（先摘除运维连接并置 tombstone 防复活）→ `ConditionalRelease` 数据库白名单 CAS（仅允许从白名单状态原子切到 `released`）→ `K8s Scale 0`。
   - **为什么必须先数据库 CAS 再 `Scale 0`**：如果先 `Scale 0`，在写 DB 前的瞬间后台 60s Reconciler 巡检看到 DB 里还是 `running` 但 K8s 副本数是 0，就会“好心”立刻把 Deployment 修回 1，导致休眠失败甚至状态撕裂。

### 核心 Go 实现骨架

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
			<-op.held         // 必须先释放信号量，再减引用计数！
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

// 单一真源白名单：禁止业务层与 SQLite SQL 各写一套状态列表导致脱节
var allowedTransitions = map[Status]map[Status]bool{
	StatusCreating: {StatusRunning: true, StatusFailed: true, StatusDeleting: true},
	StatusRunning:  {StatusReleased: true, StatusFailed: true, StatusDeleting: true},
	StatusFailed:   {StatusCreating: true, StatusReleased: true, StatusDeleting: true},
	StatusReleased: {StatusCreating: true, StatusDeleting: true},
	StatusDeleting: {}, // 终态占位，仅允许 Purge 完成后删除行
}

// ReleasableStatuses 导出给 SQLite ConditionalRelease 生成 WHERE status IN (...)，保证代码与 SQL 同源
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
	Unregister(ctx context.Context, id string) error // 置 tombstone 防异步重连复活
}

type K8sScaler interface {
	ScaleZero(ctx context.Context, id string) error
}

type LifecycleService struct {
	locks  *KeyedLock
	store  Store
	ipc    IPCRegistry
	scaler K8sScaler
	wake   func(id string) // 释放锁后触发定向唤醒，避免等 60s 周期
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

	// Step 1: 先摘除运维通道并置 tombstone，防止旧通道在休眠期间继续收发或自动复活
	if err := s.ipc.Unregister(ctx, id); err != nil {
		return fmt.Errorf("ipc unregister: %w", err)
	}

	// Step 2: 必须先执行数据库白名单 CAS，再 Scale 0，防止 60s Reconciler 把副本修回 1
	if err := s.store.ConditionalRelease(ctx, id, ver, ReleasableStatuses()); err != nil {
		return fmt.Errorf("conditional release cas: %w", err)
	}

	// Step 3: 下发 K8s Scale 0（若此处网络失败，数据库已是 released，Reconciler 会幂等补齐 Scale 0）
	scaleErr := s.scaler.ScaleZero(ctx, id)

	// 严格在释放实例锁后再发定向唤醒信号，防止 Reconciler 醒来 TryLock 撞锁白跑一趟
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

### 追问链（2 跳）
- **第一跳**：如果 `Step 1: IPC Unregister` 成功了，紧接着 `Step 2: ConditionalRelease CAS` 失败了（比如并发状态冲突或 DB 瞬时不可用），Worker 还在跑但运维通道被摘掉了，怎么办？
  - 答：因为 DB 状态仍是 `running`，且 `Scale 0` 还没执行，后台 Reconciler（或在出错分支释放锁后主动 `s.wake(id)`）巡检到“状态为 `running` 但 IPC 未注册”，会调用 `Attach` 重新建立运维通道实现自愈，不会留下长期失联的僵尸 `running` 实例。
- **第二跳**：你在 `unlockFunc` 里加了 `sync.Once`，为什么这在实际工程中特别有用？
  - 答：在涉及锁移交（`handedOff = true`）或提前释放再发 `wake` 的复杂路径里，调用方稍有不慎就可能多调一次 `unlock()`；没有 `sync.Once` 的话，二次 `<-op.held` 会把别人刚拿走的锁直接撬开，或者卡死在空 channel 上，`sync.Once` 把双释放从“毁灭性并发事故”降级为安全无操作。

- **及格线 / 加分 / 红旗**：
  - 及格：按 ID 哈希分锁并带引用计数回收、写出基本状态流转与释放步骤。
  - 加分：精准写出 `select` 双就绪复检 `ctx.Err()`、先 `<-op.held` 再减 `refs`、`sync.Once` 防双释放、白名单单一真源、`IPC -> CAS -> Scale 0` 硬顺序及“先放锁再 `wake`”。
  - 红旗：用 `sync.Map` 存 `sync.Mutex` 永不删除导致 OOM；先 `Scale 0` 再改数据库状态；先 `wake` 再 `unlock` 导致唤醒的 Reconciler 撞上自己持有的锁。

---

**Q11.12【实战·L4·后端】手撕核心事务组件（Python + SQLAlchemy）：实现一个高并发幂等记账函数（唯一键占位 + `SAVEPOINT` 并发建账 + 行级锁防 Lost Update + 显式 `quantize` WAC 计算 + 事务提交后延迟发布钩子）。**

> 场景白话：这题直击 `QuantAgent` 钱包记账模块的核心实现与真实线上加固点。我们需要写一个 `record_trade_fill()` 函数，处理一笔股票/币种成交（含买入/卖出、跨币种手续费）：要求同一次成交并发重试绝不重复扣款（且同 key 换参数要报错）、新账户第一次并发交易在 PostgreSQL 里不把外层事务搞崩、老账户并发修改余额和持仓不发生 Lost Update、买入均价计算带明确舍入精度、并且事件通知必须等数据库 `commit()` 真正落盘之后才发出。

### 核心设计逻辑与关键坑点

1. **五道并发与一致性防线（缺一不可）**：
   - **防线 1（唯一键占位 + 载荷指纹校验）**：在事务最前面插入 `IdempotencyRecord(account_id, idempotency_key, payload_hash)` 并用 `SAVEPOINT`（`session.begin_nested()`）+ `flush()` 抢唯一键。撞 `IntegrityError` 说明已有并发/历史请求占坑：回滚子事务后回读占位行，若 `payload_hash` 不一致立即抛 `IdempotencyConflictError`（防参数被改还静默返回旧成功）；一致则直接返回 `created=False`（幂等命中）。
   - **防线 2（`SAVEPOINT` 并发建账）**：用户首次持有某币种余额或某标的持仓时，两个并发请求可能同时查到 `None` 并同时 `INSERT`。PostgreSQL 中任何 `IntegrityError` 都会把当前事务标记为 `aborted`，所以所有“查不到就建”的插入都必须包在 `with session.begin_nested():` 里，冲突只回滚该子事务，紧接着走 `SELECT ... FOR UPDATE` 拿锁回读。
   - **防线 3（固定锁序 + `SELECT ... FOR UPDATE` 防 Lost Update 与死锁）**：涉及跨币种手续费时可能要锁两行现金（如 `USD` 和 `HKD`），必须按 `sorted({trade_currency, fee_currency})` 字典序依次加行级排他锁，再锁 `positions` 行，彻底消灭 Lost Update 与双向加锁死锁。
   - **防线 4（显式 `Decimal.quantize` 与跨币种 WAC 规则）**：严禁 `float`；金额与均价按 8 位小数显式 `quantize(QUANT_8, rounding=ROUND_HALF_UP)`；手续费独立记一条 `FEE` 分录，仅当 `fee_currency == trade_currency` 时计入买入 WAC，卖出只减持仓量不改 `avg_cost`（清仓归零时可重置 `avg_cost = 0`）。
   - **防线 5（事务后延迟发布钩子）**：通过绑定在当前 `Session` 上的 SQLAlchemy `after_commit` 事件（或调用方持有的延迟队列，在 `commit()` 成功后 flush、`rollback()` 时清空），确保下游 Discord/风控引擎永远只收到已持久化的账本事件（生产级演进可直接同事务写 `outbox_events` 表）。

### 核心 Python + SQLAlchemy 实现骨架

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

    # 5. 注册提交后延迟发布（若改走生产级 Outbox，此处直接 session.add(OutboxEvent(...))）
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

### 追问链（2 跳）
- **第一跳**：第 1 步抢唯一键撞了 `IntegrityError` 立刻去回读 `LedgerIdempotency`，如果拿到这把唯一键的**并发事务 A 此时还没 `commit()`**，当前事务 B 查不到 `existing`（在 PG `READ COMMITTED` 下 `scalar_one()` 会抛 `NoResultFound`），怎么办？
  - 答：这是一个非常经典的数据库底层坑！在 PostgreSQL 里，**唯一索引冲突检测本身会阻塞等待事务 A 结束（提交或回滚）**：如果事务 A 提交了，事务 B 才会收到 `IntegrityError`，此时事务 A 的行已经对 `READ COMMITTED` 的事务 B 可见，回读必能读到；如果事务 A 回滚了，事务 B 甚至不会收到 `IntegrityError` 而是直接插入成功！但如果事务隔离级别被调成了 `REPEATABLE READ`，事务 B 依然看不到 A 新提交的行，就会抛 `NoResultFound`——所以幂等回读必须跑在 `READ COMMITTED` 下，或把 `NoResultFound` 视为可重试竞态。
- **第二跳**：如果 `session.commit()` 成功了，但紧接着 `publisher.flush_after_commit()` 推送消息时进程崩了或下游队列超时，事件就丢了，怎么彻底封死这个窗口？
  - 答：内存 `DeferredEventPublisher` 只解决了“事务回滚不发假事件”，没解决“提交后崩溃丢真事件”。彻底封死的方式就是在上述第 5 步直接把事件作为一行 `OutboxEvent(status='PENDING')` 插进同一个 `session` 随账本一起 `commit()`，由独立 Relay 进程异步投递，把“进程内内存队列”升级为持久化 Transactional Outbox。

- **及格线 / 加分 / 红旗**：
  - 及格：单事务幂等、`Decimal` 计算、`SELECT ... FOR UPDATE` 锁余额与持仓、提交后再发事件。
  - 加分：讲清 PG 下 `SAVEPOINT` 防外层事务 `aborted`、固定字典序锁多币种防死锁、载荷指纹校验防同 key 篡改、明确解释 PG 唯一索引冲突等待与隔离级别的微妙交互、指出内存延迟发布到 Transactional Outbox 的演进。
  - 红旗：裸 `except IntegrityError` 不开 `SAVEPOINT`；改余额不加行锁导致 Lost Update；卖出时重算持仓均价；用 `float` 或不加 `quantize` 直接做除法；在 `commit()` 前直接发外部通知。
