# ch03 · Kubernetes 编排、存储与调优

> 覆盖：Control Loop（电平触发 vs 边沿触发）、List-Watch 与手写 REST Watch、Deployment 策略与 RWO 存储卷、PVC/PV 生命周期、ConfigMap/Secret 热更新与 Projected Volume、OCI Image Volume、NetworkPolicy 累加模型与 Pod Security、单写者控制面与 Reconciler、RKE2/k3s 高密调优、密钥零断连轮换与一线故障排错。
> 简历对应锚点：`Agent Platform`（`lorelum/agent-platform`）基于 RKE2/K8s 的常驻 Worker 与一次性沙箱编排（基座镜像 `950 MiB -> 171 MiB`、单实例独占内存 `560 MiB -> 42–102 MiB`、启动耗时 `-54%`；纯标准库自研 `K8sRESTStore` Watch 客户端；`Recreate` + RWO PVC 休眠/恢复/两阶段清理；单一 Reconciler + `wakeInbox`；`<id>-ipc` 投影卷 make-before-break 热轮换；Ephemeral 累加 NetworkPolicy 校验与无网探针）。
> 答案读法：**加粗句连读就是可背的骨架**；正文按工程师对工程师语域写，通用工程词直接用，领域黑话随用随释；宁可写长讲透，不压缩到失真。
> 术语白话速查：
> - **Level-triggered（电平触发）**：只看“现在状态”和“目标状态”的差值来干活，不管中间错过了多少次通知。
> - **Edge-triggered（边沿触发）**：只在状态发生变化的瞬间触发回调，漏掉一次事件就会永久丢同步。
> - **List-Watch**：先拉全量快照拿到版本号，再按版本号开长连接增量订阅变更，是 K8s 控制器感知集群变化的标准方式。
> - **resourceVersion（RV）**：K8s 给每个对象和集合版本贴的不透明游标，对应底层 etcd 的修订号，用来保证增量订阅不重不漏。
> - **RWO（ReadWriteOnce）**：块存储常见的访问模式，同一时刻只能被**单个节点**挂载读写，跨节点抢盘就会卡死。
> - **Projected Volume（投影卷）**：把多个 Secret、ConfigMap 或 ServiceAccount Token 合并投影进同一个目录挂载，支持 kubelet 原子软链切换实现热更新。
> - **OCI Image Volume**：把普通容器镜像直接当作只读文件系统卷挂载进 Pod，多个 Pod 共享同一份只读镜像层，零拷贝且不占额外磁盘。
> - **Reconciler（调谐器）**：持续对比“数据库里的期望态”和“K8s 集群里的实际态”，发现不一致就执行纠偏动作的后台循环。
> - **Make-before-break（先通后断）**：轮换凭据或切换连接时，先用新密钥建好新连接并验通，再把流量切过去并优雅关掉旧连接，做到零断连。
> - **Additive Model（累加放行模型）**：K8s NetworkPolicy 只要有一条匹配到该 Pod 的策略放行了某个流量，它就放行；后加的规则只能叠加允许，不能覆盖撤销已有放行。
> - **Retain 策略**：PVC 被删后，底层 PV 和真实存储盘不跟着自动销毁，而是进入 `Released` 状态保留数据，防止手滑丢盘。
> - **Orphan Resource（孤儿资源）**：K8s 里还活着、但控制面数据库账本里已经找不到归属记录的 Pod/Deployment/PVC/Secret。

---

## 3.1 八股题（Q3.1–Q3.7）

**Q3.1【八股·L2·云原生】K8s Control Loop / Reconciler 的 Level-triggered（电平触发）和 Edge-triggered（边沿触发）本质区别是什么？为什么 K8s 控制器强依赖电平触发？**

- **人话版**：边沿触发是“听到敲门声才开门”，漏听一声或者开门中途停电就彻底错过；电平触发是“不管听没听到声音，每次醒来都看一眼门外的目标清单和屋里的现状差多少，缺啥补啥”。K8s 是网络会抖、进程会重启的分布式系统，只有电平触发能保证最终一致。
- **主线（照这条线讲）**：
  1. **驱动信号不同：事件流 vs 状态差（Diff）**。边沿触发（Edge-triggered）的逻辑绑定在“某次变更事件”上（例如收到 `UPDATE` 事件就把副本数加 1），强依赖事件不丢失、不乱序、不重复；电平触发（Level-triggered）的逻辑只消费两个完整状态——期望态（Spec / 控制面 DB）与实际态（Status / 集群现状），每次调谐都以幂等方式收敛两者的差集。
  2. **容错模型不同：天然自愈 vs 需要复杂的事件重放**。分布式环境里 Watch 连接随时可能因为网络抖动、APIServer 重启或控制器 OOM 断掉。边沿触发一旦丢事件，状态就永久漂移，必须引入持久化消息队列、消费位点和死信重试；电平触发丢了十条事件也无所谓，只要下一次调谐触发（或定期全量 Resync），读到当前快照就能一把抹平偏差。
  3. **K8s 实际落地是“边沿加速 + 电平兜底”的混合体**。纯轮询（纯电平）实时性差且压垮 APIServer，因此 Informer 用 Watch 事件（边沿）把发生变化的 `namespace/name` 塞进带去重的 Workqueue，用来降低延迟；而 Worker 真正执行 `Reconcile(key)` 时，**严禁直接拿事件里携带的旧对象做增量计算**，必须从本地缓存或真源重新读取最新完整状态再决策。
  4. **电平触发反过来要求所有操作必须幂等**。因为同一个 key 可能因为 Resync、重试或重复唤醒被调谐多次，Reconcile 函数执行一次和执行十次的结果必须等价（比如“确保 Deployment replicas == 1”而不是“replicas += 1”）。
- **补充弹药（追问再掏）**：
  - **项目真实例证**：`Agent Platform` 的单写者控制面正是典型的混合电平触发模型——后台单一 Reconciler 每 60s 全量扫描一次 SQLite 账本与 K8s 现状做电平兜底；同时为了避免用户操作等 60s，专门做了 `wakeInbox` 定向唤醒通道，API 写完 SQLite 状态释放锁后往 `wakeInbox` 投递实例 ID，只作为“立刻醒来跑一次电平对账”的触发器，不传递增量指令，丢唤醒也只会退化到 60s 兜底，不会丢状态。
  - **经典反例（把电平写成边沿）**：很多新手写 Operator 时在 `UpdateFunc(oldObj, newObj)` 里直接调外部 API（比如给第三方发创建请求），一旦 Operator 重启后 Informer 重新 List，或者 `UpdateFunc` 被重复触发，就会造成重复创建或漏删。正确做法是只把变更记录进期望态/队列，由 `Reconcile` 查外部实际状态再决定动作。
  - **Resync 不是重新拉 APIServer**：`client-go` 的 `ResyncPeriod` 只是把本地 Indexer 缓存里的对象重新塞一遍队列，避免控制器业务逻辑漏处理，真正校验缓存新鲜度靠的是 List-Watch 的 RV 推进。
- **及格线 / 加分 / 红旗**：
  - 及格线：讲清边沿看事件、电平看现状差值，指出分布式系统会丢事件所以 K8s 用电平保证最终一致。
  - 加分：点出 K8s 工程上是“Watch 边沿唤醒降低延迟 + Reconcile 电平幂等对账兜底”的结合，并结合自己项目里的定时器 + 唤醒队列架构举例。
  - 红旗：认为 K8s 是纯轮询没有事件驱动，或者认为 Informer 回调里可以直接安全地做不可重入的增量副作用操作。

---

**Q3.2【八股·L3·云原生】K8s 的 List-Watch 机制是怎么工作的？`resourceVersion`、`410 Gone` 和 `allowWatchBookmarks` 各自解决什么问题？**

- **人话版**：List-Watch 就是“先拍一张全家福记下时间戳（RV），再拿着时间戳开长连接听广播”。如果广播停太久、时间戳老到被 etcd 清理掉了，APIServer 就会回 `410 Gone` 逼你重新拍全家福；而 Bookmark 是 APIServer 定期发的“空心跳书签”，用来把游标往前推，防止低频变更的资源一直攥着老游标撞上 410。
- **主线（照这条线讲）**：
  1. **List 建基线，Watch 追增量**：客户端先发起一次 `GET` List，拿到全量对象和集合级 `metadata.resourceVersion`（本质映射 etcd 的 `ModRevision`）；接着带上 `watch=true&resourceVersion=<RV>` 建立 HTTP 长连接（Chunked 传输 JSON 事件流：`ADDED` / `MODIFIED` / `DELETED`），每处理一条事件就更新本地缓存与最新 RV，实现不重不漏的增量同步。
  2. **`resourceVersion` 必须当作不透明字符串（Opaque String）处理**：不要把它解析成整数做加减或跨资源比较。List 时不同参数语义差别极大：不传 RV 走 quorum 读拿 etcd 最新强一致快照；传 `resourceVersion="0"` 允许 APIServer 从 Watch Cache 内存直出，减轻 etcd 压力但可能略微陈旧；带具体 RV 配合 `resourceVersionMatch` 决定精确或下界匹配。
  3. **`410 Gone`（Expired）的触发与恢复机制**：etcd 不会无限保留历史版本，默认周期性执行 compaction（压缩，通常 5 分钟左右），APIServer 内存里的 Watch Cache 也有固定环形窗口大小。一旦客户端断线重连携带的 RV 已经被压缩淘汰，Watch 会返回 `ERROR` 事件（HTTP/Status Code `410 Gone`）。此时客户端必须清空旧游标，**不带旧 RV 重新全量 List**，并用新快照替换本地状态，再从新 RV 重建 Watch。
  4. **`allowWatchBookmarks=true` 解决“静默资源假过期”**：假设你只 Watch 某一个很少修改的 ConfigMap/Secret，它上次改动是一小时前，你的游标一直停留在旧 RV；即使集群里其他资源疯狂写入导致 etcd 压缩往前推进，你这边没收到任何事件，游标就没更新。等 45 分钟后 TCP 连接自然断开重连，拿旧 RV 去 Watch 必吃 `410` 触发昂贵的全量 List。开启 `allowWatchBookmarks=true` 后，APIServer 会在没有真实业务变更时定期下发 `type: BOOKMARK` 的轻量空壳事件，只携带集群最新 RV，客户端静默推进游标即可大幅降低重连 410 概率。
- **补充弹药（追问再掏）**：
  - **项目真实例证**：`Agent Platform` 的纯 Go 标准库 LLM 网关为了守住零第三方依赖（`deps_test.go` 门禁，二进制仅 11 MB），没有引入 `client-go`，而是自研了 `K8sRESTStore`：显式把 RV 当 opaque string 保存、请求带 `allowWatchBookmarks=true`、捕获 `410 Gone` 后立即清游标走无 RV 的 relist 避开 etcd 压缩窗，并在断连期间保留 last-known-good 配置不中断网关路由。
  - **Watch 流不是永久不断的长连接**：kube-apiserver 默认会给每个 Watch 请求加一个随机超时窗口（常见 30–60 分钟，如 `--min-request-timeout` 基础上加抖动），到期会正常返回 EOF。客户端必须把常规 EOF 当成健康事件立刻重连并重置退避，绝不能当故障狂打告警或指数退避到几分钟。
  - **K8s 1.27+ WatchList（Streaming List）演进**：超大集群 List 几万个 Pod 会瞬间撑爆 APIServer 内存，新版本引入 `sendInitialEvents=true` 把 List 也改成流式 Watch 推送，收到带 `k8s.io/initial-events-end: "true"` 的 Bookmark 才算初始化同步完成。
- **及格线 / 加分 / 红旗**：
  - 及格线：讲清 List 拿初始 RV + Watch 增量订阅流程，准确解释 `410 Gone` 源于历史版本被压缩需要清游标重 List，说明 Bookmark 用于推进游标。
  - 加分：指出 RV 必须当不透明字符串、区分 `RV=""` 与 `RV="0"` 的一致性/性能差异、结合 `allowWatchBookmarks` 解释静默资源为何在 APIServer 周期性断连时撞 410。
  - 红旗：把 `410 Gone` 当普通网络超时带原 RV 死循环重试；或把 `BOOKMARK` 事件当成业务对象写进缓存覆写掉真实数据。

---

**Q3.3【八股·L2·云原生】Deployment 的 `RollingUpdate` 和 `Recreate` 策略有什么区别？为什么挂载了 RWO（ReadWriteOnce）PVC 的 Deployment 用 `RollingUpdate` 会出问题？**

- **人话版**：`RollingUpdate` 是“先建新房再拆旧房”，追求零中断；`Recreate` 是“先把旧房全拆了再建新房”，接受短暂中断。但 RWO 块存储盘同一时间只能插在一台机器上，如果旧 Pod 没死还攥着盘，新 Pod 被调度到另一台节点就会因为抢不到盘永久卡死，整个滚动升级僵住。
- **主线（照这条线讲）**：
  1. **两种策略的核心时序差异**：`RollingUpdate`（默认 `maxUnavailable: 25%`, `maxSurge: 25%`）在副本数为 1 时会先起一个新 ReplicaSet 的 Pod（此时总数冲到 2），等新 Pod 过 Readiness 探针变为 Ready 后，才发 `SIGTERM` 销毁旧 Pod；`Recreate` 则是先把旧 ReplicaSet 缩容到 0 并等待旧 Pod 彻底终止释放资源后，才创建新 Pod。
  2. **RWO PVC 与 `RollingUpdate` 冲突的底层链路**：绝大多数云盘（EBS/云硬盘）和本地块存储（如 Longhorn / OpenEBS / LocalPV）都只支持 `ReadWriteOnce`（单节点独占挂载）。当 `replicas=1` 的 Deployment 触发更新时，新 Pod 如果被调度器放到了与旧 Pod 不同的 Node B，Node B 的 kubelet 触发 Attach/Mount 流程会被存储插件（CSI Controller / AttachDetachController）直接拒绝，报 `Multi-Attach error for volume`。
  3. **形成典型死锁**：新 Pod 因为挂载不上卷永远过不了 `ContainerCreating`，永远不会 `Ready`；而 Deployment Controller 因为新 Pod 不 `Ready`，受限于滚动策略永远不会去删旧 Pod；旧 Pod 不死就不触发 Detach，于是形成“新等旧放盘、旧等新就绪”的死锁，直到 `progressDeadlineSeconds`（默认 600s）超时标记发布失败，但新 Pod 仍一直卡在那里。
  4. **哪怕被调度到同一节点也不是安全解**：即便凑巧新旧 Pod 落在同一台 Node，很多应用（如 SQLite、RocksDB、文件锁、Agent 本地工作区状态文件）本身不支持双进程并发读写同一目录，双活期间照样会损坏数据或报锁冲突。因此单副本挂载 RWO PVC 的 Deployment **必须显式设为 `strategy.type: Recreate`**。
- **补充弹药（追问再掏）**：
  - **项目真实例证**：`Agent Platform` 的常驻 Worker 工作区挂了多块 RWO PVC（持久化工作目录、状态与缓存），Deployment 明确强制使用 `Recreate` 策略，并配合控制面在升级前做能力版本校验与串行锁控制，彻底规避双 Pod 抢盘 Pending 死锁。
  - **`maxUnavailable: 1, maxSurge: 0` 能不能替代 `Recreate`？** 在 `replicas=1` 时确实会先删旧再建新，行为接近 `Recreate`；但语义不够直观，一旦有人误改 `replicas` 或默认覆盖策略容易踩坑，不如直接写死 `Recreate` 清晰，而且如果旧 Pod 优雅退出卡住（比如 `terminationGracePeriodSeconds` 很长或进程不吃 `SIGTERM`），两者都需要等待旧 Pod 的 VolumeAttachment 真正清理完。
  - **ReadWriteOncePod（RWOP）的区别**：K8s 1.27 GA 的 `ReadWriteOncePod` 更严格，限定同一时间整个集群里只能被**单个 Pod**挂载，连同节点双 Pod 共享都会被 kubelet 拦住，比 RWO 更适合保护单写者本地状态盘。
- **及格线 / 加分 / 红旗**：
  - 及格线：准确对比先建后删与先删后建，讲清 RWO 只能单节点挂载导致跨节点 `Multi-Attach` 死锁。
  - 加分：补充即使落在同节点也存在应用层单写者文件冲突，区分 RWO 与 RWOP，并提到 `Recreate` 的代价是短暂不可用窗口，需要结合业务容忍度权衡。
  - 红旗：以为把 `RollingUpdate` 的 `ReadinessProbe` 调慢点就能解决，或者混淆 RWO 是“只能单 Pod”而不是“只能单 Node”（单 Pod 是 RWOP）。

---

**Q3.4【八股·L2·云原生】PVC 与 PV 的绑定生命周期是怎样的？`ReclaimPolicy: Retain` 下误删 PVC 后数据还在吗，如何安全恢复并重新挂载？**

- **人话版**：PVC 像租房合同，PV 是真实房子。正常走完 `Available -> Bound`，退租（删 PVC）时如果策略是 `Delete` 房子直接推平，如果是 `Retain` 房子原封不动保留但门牌贴上 `Released` 封条，新租客进不去——必须管理员手工核验数据后撕掉 PV 上记录着旧租客的 `claimRef` 封条，把房子变回 `Available` 才能重新绑定。
- **主线（照这条线讲）**：
  1. **PVC/PV 完整状态机**：动态供给（StorageClass + CSI Provisioner）下，创建 PVC 后系统自动创建对应 PV 并立刻一对一绑定（`Bound`），双方互相写死引用（PVC 指向 `spec.volumeName`，PV 指向 `spec.claimRef` 包含旧 PVC 的 `namespace/name/uid`）；同时 PVC 会挂上 `kubernetes.io/pvc-protection` Finalizer，只要还有 Pod 挂载着它，执行 `kubectl delete pvc` 也只会停留在 `Terminating`，防止拔掉正在运行业务的盘。
  2. **`Retain` 策略下误删 PVC 的表现**：当挂载它的 Pod 全停掉、PVC 真正被删除后，PV 不会触发 CSI 的 `DeleteVolume`，底层云盘/宿主机目录里的真实数据完好无损，但 PV 状态会从 `Bound` 变成 `Released`。
  3. **为什么新 PVC 无法自动绑定 `Released` 状态的 PV**：因为 PV 的 `spec.claimRef` 里还死死锁着已删除旧 PVC 的 `uid`，K8s 的 PersistentVolumeController 出于多租户数据防串租安全考虑，绝不会把别人用过留着旧数据的盘自动分配给任何新 PVC（哪怕新 PVC 同名同命名空间，UID 也不一样）。
  4. **安全恢复并重新挂载的标准步骤**：
     - 第一步：先核对底层卷数据完整性（必要时先打云盘快照/拷贝备份）。
     - 第二步：编辑 PV，**清空 `spec.claimRef`**（或者更安全的做法是直接把 `spec.claimRef` 精准预填为即将新建的恢复 PVC 的 `namespace` 和 `name`，不填 `uid`，防止在变成 `Available` 的瞬间被集群里其他处于 Pending 的无关 PVC 抢绑！）。
     - 第三步：确认 PV 回到 `Available` 后，创建 `spec.volumeName` 显式指向该 PV、且 `storageClassName` / `accessModes` / 容量规格完全匹配的新 PVC，观察两者重新进入 `Bound` 再启动工作负载。
- **补充弹药（追问再掏）**：
  - **高危坑：清空 `claimRef` 后的“瞬时抢绑”风险**：在繁忙多租户集群里，如果直接 `kubectl patch pv <pv> -p '{"spec":{"claimRef":null}}'`，PV 变成 `Available` 的那一毫秒可能被别的同 StorageClass 的 Pending PVC 抢走，造成严重数据泄露！生产最佳实践是把 `claimRef` 改成只含目标 `{namespace, name}`（去掉 `uid` 和 `resourceVersion`），同时在新建 PVC 里写死 `spec.volumeName: <pv-name>` 做双向预绑定。
  - **项目真实例证**：`Agent Platform` 对工作区持久盘严格隔离了 `Provision`（新建）与 `Resume`（恢复）两套代码路径：`Resume` 路径完全没有创建 PVC 的权限，一旦发现绑定卷缺失或规格漂移直接硬阻断，绝不允许控制器“贴心地”顺手建个同名空卷把用户误删后本可找回的现场直接掩盖掉。
  - **怎么给已经创建的 PVC 改策略**：StorageClass 上的 `reclaimPolicy` 只影响**之后新建**的 PV；想保护存量数据盘，必须直接 `patch` 对应的 PV 对象的 `spec.persistentVolumeReclaimPolicy: Retain`。
- **及格线 / 加分 / 红旗**：
  - 及格线：讲清 `Bound -> Released` 状态变化，知道 `Retain` 下数据还在，并且能说出通过清理 PV 的 `claimRef` 让其重新可绑。
  - 加分：点出 `pvc-protection` Finalizer 的保护机制，以及直接置空 `claimRef` 存在“被无关 Pending PVC 抢绑”的竞态隐患，给出预填 `claimRef{namespace, name}` + 指定 `volumeName` 的安全解法。
  - 红旗：以为删了 PVC 只要立刻重建同名 PVC 就会自动连回原来的 `Retain` PV；或以为修改 StorageClass 的 `reclaimPolicy` 能自动生效到历史已创建的 PV 上。

---

**Q3.5【八股·L3·云原生】ConfigMap 和 Secret 挂载到 Pod 后的热更新底层原理是什么？为什么使用 `subPath` 会破坏 kubelet 的原子更新，Projected Volume 又是如何规避这个问题的？**

- **人话版**：kubelet 给配置目录做热更新靠的不是“直接覆盖文件”，而是“建个带时间戳的新目录，然后用一个原子软链接 `..data` 一刀切过去”，防止程序读到写了一半的残缺配置。而 `subPath` 是把容器内单个文件直接 bind-mount 死锁到了旧目录里的具体文件 inode 上，后来 `..data` 换了指向，它根本感应不到；用 Projected Volume 整目录投影挂载就能完整吃透原子切换。
- **主线（照这条线讲）**：
  1. **kubelet 的双层软链原子切换机制**：当你把 ConfigMap/Secret 整目录挂载到容器内 `/etc/config` 时，kubelet 在宿主机目录里实际上维护了三层结构：
     - 真实数据目录：`..2026_12_19_12_00_00.123456/`（存放各 key 的真实文件）
     - 中间指针软链：`..data -> ..2026_12_19_12_00_00.123456/`
     - 用户可见文件名：`app.yaml -> ..data/app.yaml`
     热更新发生时，kubelet 先把新版本所有 key 完整写入新时间戳目录 `..2026_12_19_12_05_00.999/`，建一个临时软链 `..data_tmp` 指向它，然后调用 Linux `rename(2)` 系统调用**原子替换** `..data`，最后清理旧时间戳目录。这样应用读到的要么全是旧版，要么全是新版，绝不会出现“A 字段新版、B 字段旧版”或半截文件内容。
  2. **为什么 `subPath` 会彻底杀死热更新**：Linux 挂载 `subPath`（例如把 Secret 里的 `models.yaml` 单独挂到 `/etc/app/models.yaml`）时，容器运行时在容器启动那一刻会顺着当时的软链解析出最终目标文件（`..2026_12_19_12_00_00.123456/models.yaml`），然后对这个具体文件 inode 做一次 Linux `bind mount`。此后即使 kubelet 建了新时间戳目录并把 `..data` 原子改了指向，甚至删掉了旧目录的目录项，容器里的 bind mount 依然死咬着旧 inode 不放，文件永远停在 Pod 启动时的版本。
  3. **Projected Volume 如何优雅解决多源挂载与热更新**：很多人用 `subPath` 是因为目标目录里既有镜像自带文件、又要拼入多个 Secret/ConfigMap，怕整目录挂载把原有文件盖掉。规范做法是把动态配置文件收敛到独立专用目录，用 **Projected Volume** 把多个 Secret、ConfigMap、DownwardAPI 或 ServiceAccount Token 投影进同一个挂载点（不带 `subPath`）。kubelet 对 Projected Volume 同样走 `..data` 原子切换，既满足多源聚合又保留完整热更新能力。
  4. **热更新延迟与进程侧感知**：kubelet 并不是实时推送，而是按自身的 sync 周期（默认约 1 分钟）加上 ConfigMap/Secret 本地缓存 TTL（watch 缓存模式下通常秒级到几十秒）同步到磁盘；且文件变了之后，**应用进程必须自己重新读文件或 watch 目录**（注意 `inotify` 不要只盯单个文件名，而要关注目录里的 `..data` 移动/重命名事件，或定期按 mtime/content hash 重读）。
- **补充弹药（追问再掏）**：
  - **项目真实例证**：`Agent Platform` 在两个关键路径都严格遵守“禁用 `subPath` + 独立目录 Projected Volume”原则：一是 OMP 模型的真实明文凭据走 `<id>-omp-models` Secret 通过 `projected` 无 `subPath` 挂载到 `/etc/omp-config`；二是 Go-TS 运维通道的通信凭据用 `<id>-ipc` 目录投影挂载，配合 `TokenSource.Watch` 监听更新，从而撑起不停服的 make-before-break 密钥热轮换。
  - **环境变量引用（`envFrom` / `valueFrom`）也不会热更新**：进程环境变量在 `execve` 启动时就固化在进程内存栈里了，只有卷挂载（非 `subPath`）支持 Pod 不重启热更新。
  - **`fsnotify` / `inotify` 踩坑细节**：如果应用只对 `/etc/config/token` 单独加 `IN_MODIFY` 监听，原子换链时旧文件被替换而不是被原地修改，往往收不到 `MODIFY` 事件；正确写法是监听父目录的 `MOVED_TO` / `CREATE`（尤其是 `..data` 变更），或者做低频轮询对比 SHA-256 兜底。
- **及格线 / 加分 / 红旗**：
  - 及格线：说清 `..data` 时间戳目录原子软链切换机制，指出 `subPath` 底层是 bind mount 绑定了旧文件 inode 导致不更新。
  - 加分：点出 `rename(2)` 原子性避免多文件配置撕裂、给出用独立目录 + Projected Volume 的替代方案、补上应用侧 `inotify` 盯目录而非单文件的实战踩坑。
  - 红旗：以为 kubelet 是直接 `write()` 覆盖原文件；或者以为把 `subPath` 换成 `subPathExpr` 就能支持热更新（同样不行）。

---

**Q3.6【八股·L3·安全】K8s `NetworkPolicy` 的累加放行（Additive）模型怎么理解？为什么写“默认拒绝（Default Deny）”规则时要格外小心空选择器和规则叠加？**

- **人话版**：K8s 的 NetworkPolicy 没有“优先级”，也没有“显式拒绝（Deny）”规则，它只有“白名单并集”。只要一个 Pod 被任意一条策略选上，未写明的方向就默认全断；但如果同一个命名空间里还有另一条策略也选到了它并放行了外网，两条策略取并集，外网依然是通的——你不能靠多写一条严格策略去把别人已经放开的口子堵上。
- **主线（照这条线讲）**：
  1. **隔离语义（Isolation）的触发条件**：一个 Pod 在 Ingress 或 Egress 方向上，如果**没有任何一条** `NetworkPolicy` 的 `podSelector` 选中它（且 `policyTypes` 包含该方向），那么它在这个方向上就是“未隔离”的——所有流量全部放行。一旦有**至少一条**策略选中它并声明了 `Egress`（或 `Ingress`），该方向立刻进入“白名单隔离态”。
  2. **累加模型（Additive / Union）的本质**：当多条 `NetworkPolicy` 同时匹配同一个 Pod 时，最终生效的允许集合是所有匹配策略规则的**逻辑或（并集）**，不存在“谁覆盖谁”或“Deny 优先于 Allow”。因此，策略只能做加法放行，不能做减法封禁。
  3. **标准 Default Deny 的精确写法陷阱**：
     - 全量默认拒绝入站+出站必须写 `podSelector: {}`（匹配本命名空间所有 Pod），同时**必须显式声明 `policyTypes: ["Ingress", "Egress"]`**，且不写 `ingress:` / `egress:` 字段（或设为空列表 `[]`）。
     - **致命手误**：如果漏写 `policyTypes` 且省略了 `egress:`，K8s 默认只会把 `policyTypes` 推断为 `["Ingress"]`，结果你以为封死了出网，实际上 Egress 方向压根没被隔离，所有 Pod 照样随便访问公网和云厂商元数据接口（`169.254.169.254`）。
     - 另一个常见反例：在 `egress` 规则里写了 `egress: [{}]`（数组里有一个空对象），这在 K8s 语义里代表**允许所有出站流量**，与 `egress: []`（拒绝所有）完全相反！
  4. **CNI 插件落地前提**：`NetworkPolicy` 只是 API 声明，实际执行依赖底层 CNI（如 Calico、Cilium、Canal/kube-router）。如果集群装的是基础 Flannel 这类不支持 NetworkPolicy 的 CNI，创建再多策略也是摆设，不会报任何错，流量照通不误。
- **补充弹药（追问再掏）**：
  - **项目真实例证**：`Agent Platform` 的一次性沙箱（Ephemeral）引擎在准入检查网络隔离时，正是吃透了累加模型：绝不仅查“存在一条 default-deny”，而是拉取该命名空间下全部 `NetworkPolicy`，逐条按 `podSelector` 评估并做并集聚合，只要有任意一条匹配策略放行了未授权 egress 就直接拒发任务；并且额外跑一次无网探针 Pod 实测 CNI 是否真生效，双保险防“空策略”和“假 CNI”。
  - **DNS 放行的最小化写法**：很多业务在 Default Deny Egress 后需要补一条放行 DNS（UDP/TCP 53）的策略；注意要尽量限定到 `kube-system` 命名空间里的 `kube-dns/coredns` Pod，不要笼统放开任意目的地的 53 端口，否则攻击者可以直接用 DNS 隧道向外外泄数据。
  - **AdminNetworkPolicy / CiliumNetworkPolicy**：如果需要真正的“集群级强 Deny 且不可被租户 Namespace 规则绕过”，原生 `NetworkPolicy` 做不到，必须用 K8s `AdminNetworkPolicy`（SIG-Network 新标准）或 CNI 扩展（如 Cilium/Calico 的带优先级 Deny 策略）。
- **及格线 / 加分 / 红旗**：
  - 及格线：说清“无策略全通、有策略白名单、多策略取并集（累加）”，能准确区分 `egress: []` 与 `egress: [{}]`，强调必须写清 `policyTypes`。
  - 加分：指出 CNI 不支持会静默失效、说明无法用一条新策略去撤销另一条策略的放行，并结合准入全量聚合扫描或探针验证举例。
  - 红旗：以为后创建的 `NetworkPolicy` 会覆盖先创建的；或者以为 `NetworkPolicy` 支持类似防火墙的 `action: DENY` 规则排序。

---

**Q3.7【八股·L2·安全】面向不可信负载或隔离沙箱的 Pod Security 基线通常包含哪些硬约束？`automountServiceAccountToken: false`、`readOnlyRootFilesystem`、Drop ALL Caps、非 root、`activeDeadlineSeconds` 各自防的是哪类攻击面？**

- **人话版**：给不可信代码（比如 AI Agent 执行任意命令的沙箱）配 Pod 安全基线，核心思路就一句话：**假设容器里已经被拿了 shell，把能向外提权、横向渗透、持久化落盘、以及赖着不走耗尽资源的每条路都物理焊死**。
- **主线（照这条线讲）**：
  1. **`automountServiceAccountToken: false` — 斩断对 K8s 控制面的横向渗透**：默认情况下 kubelet 会把命名空间 `default` SA 的 JWT Token 挂载进 `/var/run/secrets/kubernetes.io/serviceaccount/token`。一旦沙箱里跑着不受信任的 Agent 工具或恶意依赖，哪怕只是默认 SA，只要集群 RBAC 稍有松懈（甚至能探测 APIServer 版本、同命名空间对象），攻击者就能拿着 Token 直接打 APIServer。禁挂载后容器内根本看不到集群凭据。
  2. **非 root（`runAsNonRoot: true` + `runAsUser` 非 0）+ `allowPrivilegeEscalation: false` — 封堵宿主机提权与挂载篡改**：容器里的 UID 0 在没开 User Namespace 时跟宿主机 root 是同一个 UID，一旦配合文件挂载、内核漏洞或 SUID 二进制，提权半径极大。加上 `allowPrivilegeEscalation: false` 会设置内核 `PR_SET_NO_NEW_PRIVS`，彻底废掉 `sudo`、SUID/SGID 二进制和文件 capabilities 提权路径。
  3. **Drop ALL Capabilities（`capabilities: { drop: ["ALL"] }`）— 砍掉默认给容器的冗余内核特权**：Docker/containerd 默认会给普通容器保留 `CAP_NET_RAW`（可发伪造 ICMP/ARP 包做局域网嗅探/投毒）、`CAP_CHOWN`、`CAP_DAC_OVERRIDE`、`CAP_SETUID` 等十余项特权。全部 Drop 后再按需最小化加回（沙箱通常一项都不加回），大幅压缩内核攻击面。
  4. **`readOnlyRootFilesystem: true` — 堵死篡改二进制与落盘持久化**：根文件系统只读后，攻击者无法替换 `/bin/sh`、篡改系统库或随意往未知目录写恶意脚本；真正需要写的缓存和临时文件只通过显式挂载且带容量上限（`sizeLimit`）的 `emptyDir`（如 `/tmp`）或专用工作卷提供，且能配合 `noexec` 进一步限制执行。
  5. **`activeDeadlineSeconds` — 防止僵尸/死循环任务永久霸占配额与节点资源**：即使应用层超时逻辑失灵、控制面断联或恶意代码屏蔽 `SIGTERM` 死扛，kubelet 到了 `activeDeadlineSeconds` 也会强制终止整个 Pod 并标记失败，是一次性沙箱任务防止资源泄漏和挖矿驻留的最后一道硬兜底。
- **补充弹药（追问再掏）**：
  - **项目真实例证**：`Agent Platform` 在上述经典基线之上还往前走了一大步：常驻高密 Worker Pod 启用了 K8s 1.33+ 的 **`hostUsers: false`**（User Namespace 隔离，把容器内 UID 映射到宿主机非特权高段 UID，从内核层切断逃逸成宿主机 root 的路径）配合 `procMount: Unmasked` 支持容器内无特权运行三层 Bubblewrap（`bwrap`）沙箱；同时一次性任务 Pod 拆为 `inputs` init + 非 root `task` + `collector` 三容器，避免任务进程直接接触输入解包或归档凭据。
  - **Seccomp Profile（`RuntimeDefault`）不可漏**：很多候选人背完上面五条忘了 `seccompProfile.type: RuntimeDefault`。不配 Seccomp 的话，容器能调用几百个冷门 Linux syscall（如 `io_uring`、旧版 BPF/keyctl 相关漏洞常在这里爆出），开启 `RuntimeDefault` 直接拦掉几十个高危系统调用且几乎零业务开销。
  - **Pod Security Admission（PSA）集群级兜底**：光靠业务代码拼接 Pod YAML 容易被漏配，应在隔离沙箱所在的 Namespace 打上 `pod-security.kubernetes.io/enforce: restricted` 标签，由 APIServer 准入层硬拦截不合规 Pod。
- **及格线 / 加分 / 红旗**：
  - 及格线：准确把五个字段各自对应的威胁模型讲清楚，不混为一谈。
  - 加分：补上 `allowPrivilegeEscalation: false`、`seccompProfile: RuntimeDefault`、PSA `restricted` 命名空间强校验，以及 `hostUsers: false`（User Namespace）与 Bubblewrap 内层隔离的组合实践。
  - 红旗：认为开了非 root 就绝对防容器逃逸；或者认为只靠 `readOnlyRootFilesystem` 就能挡住内存马/无文件执行攻击。

---

## 3.2 原理深挖（Q3.8–Q3.13）

**Q3.8【原理·L4·云原生】K8s OCI Image Volume（`image:` 只读卷）零拷贝挂载、InitContainer 拷贝到 emptyDir 和把依赖打进胖镜像这三种分发方式底层差异在哪？为什么 Agent Platform 的基座能从 950 MiB 瘦身到 171 MiB、启动耗时降 54%？**

- **人话版**：把所有 Agent 运行时都塞进“胖镜像”，就像为了用一把螺丝刀每次都搬整座五金店；用 `InitContainer` 拷到 `emptyDir` 虽然解耦了镜像，但每次起 Pod 都要做一遍实打实的磁盘拷贝，既慢又把同一份二进制在节点磁盘上复制 N 份；而 OCI Image Volume 直接利用 containerd 的快照挂载机制，把工具镜像的只读层原封不动挂进目标目录，零拷贝、多 Pod 共享 page cache，基座瘦身和启动提速自然就来了。
- **主线（照这条线讲）**：
  1. **胖镜像（Monolithic Image）的本质痛点**：把 OS 基座、Node/Python/Go 工具链、Codex/OMP/Pi 等多套 Agent 运行时全打在一个镜像里，体积轻松冲到 1 GiB 上下。任何一个 Agent 插件升小版本都要重构建并重新分发整张大镜像，节点拉取慢、层缓存命中率低，且所有 Pod 不管用不用都得背全套依赖，攻击面和内存页占用一起膨胀。
  2. **`InitContainer` + `emptyDir` 拷贝模式的底层开销**：虽然把“基座镜像”和“Agent 资产镜像”解耦成了两个独立镜像，但运行时多了一个完整容器生命周期（创建 Init 容器沙箱 -> 挂载其 rootfs -> 执行 `cp -a` 把几十上百 MiB 二进制和 `node_modules` 逐文件写进 `emptyDir` -> 销毁 Init 容器 -> 再起主容器）。这带来了三笔硬成本：每次冷启动多出 1 次容器调度/启停开销、实打实的磁盘读写 I/O（尤其是成千上万个小文件的 Node 生态目录，inode 与元数据写入极慢），以及节点上开 20 个 Pod 就在本地盘里存了 20 份一模一样的物理副本（内存里也难以共享同一份文件的 page cache）。
  3. **OCI Image Volume（K8s 1.31 Alpha / 1.33 Beta `ImageVolume`）的零拷贝底层机制**：它允许在 Pod `spec.volumes` 里直接声明 `image: { reference: <oci-ref>, pullPolicy: IfNotPresent }`。kubelet 直接让容器运行时（containerd/CRI-O）复用已拉取到本地的 OCI 镜像快照（如 OverlayFS 只读视图），**直接 `mount` 为主容器的一个只读目录**。整个过程没有 InitContainer 启动开销，没有字节级文件拷贝，宿主机磁盘上不管跑多少个 Pod 永远只有一份镜像层，更重要的是 Linux 内核对同一份只读底层文件的二进制和共享库可以直接**复用同一份物理内存 Page Cache**，连带压低了单实例常驻内存。
  4. **拆解 Agent Platform 的实测收益来源**：`Agent Platform` 在 RKE2 集群中把“基座镜像 + Agent 资产 + 多租户常驻进程模型”一起做了架构收敛：
     - **基座从 `950 MiB -> 171 MiB`**：把沉重的特定 Agent 工具链与依赖剥离出基础镜像，基座只留精简 Linux 环境 + Go `worker-bridge` 等极轻组件；OMP 资产通过 OCI Image Volume 只读零拷贝挂载，Pi 拆独立执行镜像。
     - **启动耗时 `-54%`**：省掉了大镜像解压/拉取耗时，并消除了 InitContainer 拷贝海量小文件的冷启动瓶颈（对比 Codex 仍用 `init-copy` 与 OMP 用 OCI Image Volume，小文件密集型运行时收益尤为明显）。
     - **单实例独占内存 `560 MiB -> 42–102 MiB`**：配合“单中心代理 Central Paseo + 轻量 Go `worker-bridge`”把重型常驻组件抽离到共享中心侧，再叠加只读镜像层共享 Page Cache，把每个工作区 Pod 的独占常驻内存砍掉了 80% 以上。
- **补充弹药（追问再掏）**：
  - **为什么 `Agent Platform` 里 Codex 还留着 `init-copy`，而 OMP 用了 OCI Image Volume？** 这恰恰体现了工程务实——不是所有资产都天然适配只读挂载：如果某个 Agent 运行时在启动期会往自己的安装目录里写锁文件、临时配置或原地 patch，纯只读 Image Volume 会直接 `EROFS`（Read-only file system）报错，此时 `init-copy` 到可写 `emptyDir`（或给写入路径单独挂可写覆盖层）就是合理的过渡或分类治理手段；在 `resident-agents.json` 里把挂载方式声明为单一真源，按运行时特性分治。
  - **OCI Image Volume 的现实限制**：目前 Image Volume 严格是**只读**的，且依赖 containerd 2.0+ / CRI-O 对应版本及 K8s 开启 `ImageVolume` feature gate（RKE2 较新版本可直接启用）；同时注意如果镜像里包含大量碎片层，OverlayFS 挂载层数过多仍有轻微元数据开销，打包资产镜像时应压平成 1–2 层纯净只读产物。
  - **对比节点本地 HostPath 共享**：有人会问为什么不用 DaemonSet 提前同步文件到宿主机再用 `hostPath` 挂载？因为 `hostPath` 缺乏镜像签名校验、多版本并存管理极痛苦（旧 Pod 用 v1 新 Pod 用 v2 会打架）、且绕开了 K8s 原生的镜像拉取凭据（`imagePullSecrets`）与垃圾回收体系；OCI Image Volume 原生继承了整个 OCI 分发和版本隔离生态。
- **及格线 / 加分 / 红旗**：
  - 及格线：讲清三种方案在镜像体积、启动拷贝开销、磁盘副本数三个维度的区别，说明 OCI Image Volume 是直接只读挂载镜像层免去了拷贝。
  - 加分：能进一步解释只读层共享 Linux Page Cache 对高密内存的贡献，区分何时适合 OCI Image Volume 何时需要 `init-copy`（只读 vs 写入诉求），并清晰拆解 `950 MiB -> 171 MiB`、内存 `560 -> 42–102 MiB`、启动 `-54%` 各自对应的归因（不把所有功劳瞎归给一个点）。
  - 红旗：说成 OCI Image Volume 支持容器内直接修改写回镜像；或者把内存从 560 MiB 降到 42–102 MiB 全部错误归因于 Image Volume 而忽略了 Central Paseo + 轻量 Go `worker-bridge` 的进程拆解。

---

**Q3.9【原理·L4·Go后端】如果因为“零外部依赖”等约束不能用 `client-go` Informer，自己手写 K8s REST List-Watch 客户端，有哪些必须跨过的暗坑？**

- **人话版**：手写 K8s REST Watch 写个能跑通的 demo 只需要 50 行 Go 代码，但放生产跑过一周必踩四个深坑：一小时后 Pod 的 SA Token 过期全线 401、单对象路径不让 Watch 必须切集合路径加 `fieldSelector`、遇到 `410 Gone` 带老游标死循环、以及每 45 分钟 APIServer 正常掐断连接被当成故障触发雪崩或清空好配置。
- **主线（照这条线讲）**：
  1. **坑一：Projected ServiceAccount Token 会定时轮换，启动读一次必在 1 小时后 401**。现代 K8s 默认注入的是带过期时间的 Bound Projected Token（默认 TTL 通常 1 小时，kubelet 在约 80% 生命周期时自动通过软链刷新 `/var/run/secrets/kubernetes.io/serviceaccount/token`）。手写客户端如果只在初始化时把 token 读进内存字符串复用，跑不到两小时重连 Watch 就会永久 401。正确做法是每次建连/发请求前（或按短缓存 TTL）重新从磁盘读取最新 token 文件，并用最新 `Authorization: Bearer` 头发起请求。
  2. **坑二：单对象 GET 路径 vs 集合路径 Watch + `fieldSelector` 的语义割裂**。假设你只关心某一个特定 ConfigMap（比如 `gateway-routes`），全量 List 整个 Namespace 既浪费带宽又需要过宽的 RBAC 列表权限；但如果直接对单对象 URL `/api/v1/namespaces/{ns}/configmaps/{name}?watch=true` 发起 Watch，新版本 K8s 已经弃用或行为受限，而且单对象 GET 拿到的是对象自身 RV。标准安全写法是：**Relist 用单对象 `GET /configmaps/{name}`** 精准拿到最新内容与 RV，而 **Watch 走集合路径 `/configmaps?watch=true&fieldSelector=metadata.name={name}&resourceVersion={rv}&allowWatchBookmarks=true`**，同时把 `DELETED` 事件映射为配置清除或保护性降级。
  3. **坑三：`410 Gone` 压缩窗口与不透明 RV 的游标清理**。很多手写循环习惯在 `defer` 或重连里始终带着内存里上一次的 `lastRV`。一旦 Watch 返回 HTTP 410 或流内 `{"type":"ERROR","object":{"code":410}}`，如果不断开清空 `lastRV` 直接重连，就会陷入每秒狂刷 APIServer 的 410 死循环。必须专门识别 410 错误，**立即清空本地 RV 游标，执行一次不带 `resourceVersion` 的无条件 Relist**，拿全新快照的 RV 重新进入 Watch，彻底避开 etcd 压缩窗。
  4. **坑四：45 分钟常规 EOF 的退避重置 + 故障期 Last-Known-Good 降级**。APIServer 会按配置（常见 30–60 分钟）主动关闭健康 Watch 连接，此时 Go 的 `json.Decoder` 会读到干净的 `io.EOF`。如果把 EOF 和真实网络断连混为一谈，退避时间越拉越长，配置热更新延迟会恶化到几分钟；反之，如果是真正连不上 APIServer，绝不能把内存里正在服务的路由表清空！必须做到：**正常跑过一段健康窗口（或收到有效事件/Bookmark）的 EOF 立即重置退避基准**，真出错才走带抖动的指数退避，并且在整个失联修复期间严格保留 **last-known-good** 内存快照继续对外服务。
- **补充弹药（追问再掏）**：
  - **项目真实例证**：`Agent Platform` 的零依赖 Go LLM Gateway（`deps_test.go` 守门禁止引入任何第三方模块）里的 `K8sRESTStore` 完整实现了以上四条：每次请求动态重读 projected SA token、单对象 GET relist + 集合路径 `fieldSelector` watch、opaque RV + `allowWatchBookmarks=true`、410 清游标无 RV relist、健康断连退避回基，以及故障期保住 last-known-good 状态，支撑起 5,000 并发 SSE 期间配置热更新零断连。
  - **HTTP Transport 超时与流式读取暗坑**：Go `http.Client.Timeout` 会作用于整个请求生命周期（包括读取 Response Body），如果给 Watch 客户端设置了 `Timeout: 30s`，长连接每 30 秒必被自己强杀！必须保持 `http.Client.Timeout = 0`，只配 `DialContext` 超时、`TLSHandshakeTimeout`、`ResponseHeaderTimeout`，而流式读超时交给 `context.WithCancel` + 服务端 Bookmark/心跳来驱动；并且注意每条事件读完前别忘了 `resp.Body.Close()` 防 TCP 连接和 goroutine 泄漏。
  - **TLS 根证书同样可能轮换**：除了 SA token，集群 CA 证书（`ca.crt`）在长周期运行中也可能更新，在重连重建 `http.Transport` 或自定义 `tls.Config` 时最好也能感知根证书重载。
- **及格线 / 加分 / 红旗**：
  - 及格线：至少讲清 SA token 动态重读、410 清游标无 RV relist、以及 `http.Client.Timeout` 不能设死/常规 EOF 重连这几个核心工程坑。
  - 加分：讲透“单对象 GET relist + 集合路径 `fieldSelector` watch”的组合、`allowWatchBookmarks` 防静默资源撞 410、健康断连退避回基与 last-known-good 兜底，并直接挂钩 `K8sRESTStore` 实践。
  - 红旗：手写 Watch 却给 `http.Client` 设全局 10s Timeout；或者把 SA token 在 `init()` 里读一次存成全局变量；或者连不上 APIServer 时直接清空本地配置让流量全 503。

---

**Q3.10【原理·L4·架构】为什么工作区控制面必须坚持“单写者控制面 + 单一 Reconciler”，而不是让多个控制器或 API Handler 并发去改同一个 Pod/Deployment？叠加定向唤醒（`wakeInbox`）是怎么在不引入竞态的前提下消除 60 秒轮询延迟的？**

- **人话版**：管一个工作区就像管一台手术，如果主刀医生（API Handler）、护士长（定时巡检）和麻醉师（故障恢复）互相不打招呼同时去拧同一个阀门，前脚刚把工作区缩容休眠，后脚巡检拿着 2 秒前的旧快照又把它拉起来了。把所有 K8s 变更收口到“单写者控制面 + 单一 Reconciler + 实例级细粒度锁”，再配一个只管敲门不管传参的 `wakeInbox`，就能做到既绝不打架又毫秒级响应。
- **主线（照这条线讲）**：
  1. **多写者并发改同一资源的必然灾难（写偏序与状态撕裂）**：工作区生命周期横跨本地数据库（SQLite 账本状态）和远端 K8s 对象（Deployment/PVC/Secret）两套没有分布式事务的系统。如果 API Handler 直接去调 K8s `Scale(0)`，而旁路 Reconciler 同时拿着 500ms 前读到的 `status=running` 去调 `Scale(1)`，哪怕两边 K8s 调用都成功，结果却完全取决于网络包谁后到达 APIServer——这就是典型的跨存储竞态（ABA / 幽灵复活）。
  2. **“单写者 + 单一 Reconciler + 实例级引用计数锁”的并发模型**：
     - 同一时间集群里只跑一个控制面写者，杜绝多副本脑裂抢写 K8s 与 SQLite。
     - 针对每个工作区实例维护细粒度的内存信号量锁（带引用计数，用完即回收防内存泄漏），提供三种原语：API 写操作用带超时等待的 `wait(30s)` 保证同一实例上的升级/发布/休眠严格串行；后台 Reconciler 用非阻塞的 `tryLock`，发现该实例正被用户 API 操作占着就直接跳过，绝不硬抢也不卡死整个巡检循环。
  3. **硬状态先落地（DB CAS 先于 K8s 副作用）**：比如执行休眠（Release）时，强制顺序是 `IPC Unregister -> ConditionalRelease CAS(SQLite 改 released) -> K8s Scale 0`。即便 Scale 0 刚做完 Reconciler 马上进来，它读到 DB 里已经是 `released`，就会认同 `replicas=0` 是合法的期望态，绝不会反向拉起。
  4. **`wakeInbox` 定向唤醒如何做到“低延迟 + 零竞态”**：
     - 后台 Reconciler 正常每 60s 跑一轮全量对账保底，但如果用户刚创建工作区或触发配置变更，让用户干等 60s 体验极差。
     - 控制面维护一个有界/去重的 `wakeInbox` 通道（按实例 ID 合并重复信号）。API 完成 DB 状态推进后，**必须先释放实例锁，再往 `wakeInbox` 投递该实例 ID**。
     - **为什么必须“先解锁再投递”？** 如果持锁期间就投递唤醒，Reconciler 毫秒级醒来去执行 `tryLock` 必然拿锁失败直接跳过本次唤醒，结果白唤醒一场又得干等 60s！先释放锁再唤醒，就能确保 Reconciler 醒来第一时间拿到 `tryLock` 完成精确收敛，同时 `wakeInbox` 只传 ID 不传状态，依然保持纯正的电平触发安全性。
- **补充弹药（追问再掏）**：
  - **项目真实例证**：`Agent Platform` 的控制面就是这套设计的完整落地——单一 Reconciler（60s 补偿）+ 实例细粒度引用计数信号量锁（`lock` / `wait(30s)` / `tryLock`）+ 释放锁后再投递 `wakeInbox`；此外在 Skills/MCP 异步配置下发场景，更进一步采用 `WaitLock` + SQLite 双版本 CAS 受理后，通过 `handedOff = true` 把 `unlock()` 所有权安全移交给后台异步 goroutine，既让 HTTP 请求毫秒级返回 `accepted`，又保证同一实例的后台下发严格串行不重入。
  - **为什么不直接用 K8s `resourceVersion` 乐观锁解决多写者冲突？** `resourceVersion` 乐观锁只能挡住“对同一个 K8s 对象的并发修改”，挡不住“DB 里刚改成 `released`，但旧请求已经发出对 K8s 的 `Scale(1)`”这种跨系统两步操作撕裂，也挡不住针对 PVC + Deployment + Secret 三个关联对象的组合操作乱序。
  - **防 `wakeInbox` 写满阻塞主路径**：往 `wakeInbox` 投递必须用非阻塞写入（或带去重 map + `select { case ch <- struct{}{}: default: }`），哪怕唤醒队列饱和也不能卡死 API Handler，最坏退化到 60s 周期兜底。
- **及格线 / 加分 / 红旗**：
  - 及格线：说清多写者并发改同一 K8s 资源和 DB 账本会产生竞态/幽灵拉起，说明实例级锁 + 单一 Reconciler 如何串行化收敛。
  - 加分：讲透“先释放实例锁再投递 `wakeInbox`”防止 `tryLock` 扑空的细节、API `wait` vs Reconciler `tryLock` 的分工，以及非阻塞去重唤醒避免反压主线程。
  - 红旗：觉得把 Reconciler 周期从 60s 调成 1s 就能代替唤醒机制（会把 APIServer 和 DB 打爆）；或者在持有实例锁期间同步塞入唤醒队列并等待 Reconciler 完成（直接死锁）。

---

**Q3.11【原理·L4·平台】在有状态 Agent 工作区做“休眠（Scale to 0）—恢复（Resume）—彻底清理（Purge）”全生命周期时，如何从机制上杜绝“卷丢了自动建空卷覆盖原数据”和“并发/漂移下的误删事故”？**

- **人话版**：有状态工作区最可怕的两种事故，一种是“数据盘明明丢了，恢复代码却太勤快，顺手建了个同名空盘让用户以为数据全没了（还把排查现场毁了）”，另一种是“删资源时只按名字删，结果名字被复用或漂移，一刀把别人正在跑的盘给剁了”。解法靠三条铁律：**创建与恢复物理分道、删前两阶段验明正身、销毁状态先落盘兜底补尾**。
- **主线（照这条线讲）**：
  1. **防自动建空卷：`Provision`（新建）与 `Resume`（恢复）代码路径与权限严隔离**。很多平台喜欢用一个大而全的 `EnsureWorkspace()` 函数同时处理新建和恢复，发现 PVC 不存在就 `CreatePVC`。一旦底层 PVC 因运维误操作或集群异常丢失，用户点“恢复”，`EnsureWorkspace` 就会静默建一个崭新的空 PVC 挂上去，不仅掩盖了严重数据故障，还可能让用户往空盘写入新数据覆盖掉可恢复的业务状态。正确做法是**彻底拆离 `Provision` 和 `Resume`**：`Resume` 路径里压根不持有创建 PVC 和签发新身份凭据的能力，它只做只读核验（目标 PVC 必须存在且状态正常、关键 Spec 无非法漂移、升级时校验能力版本禁止静默降级），缺卷立刻硬阻断报错并告警。
  2. **防休眠幽灵复活：`Release` 必须遵守硬顺序**。休眠动作严格执行 `IPC Unregister（置 tombstone 断运维通道防复活） -> SQLite ConditionalRelease CAS（把期望态原子改为 released） -> K8s Deployment Scale 0`。如果顺序反过来先 Scale 0 再改 DB，中间只要碰上 Reconciler 巡检或延迟回调，就会立刻把副本数修回 1。
  3. **防误删他人/漂移资源：`Purge`（彻底清理）采用“两阶段归属核验 + 瞬态 `deleting` 幂等补尾”**。
     - **第一阶段（全量 Get 验身）**：删除 Deployment、PVC、Secret 等关联资源前，绝不直接按拼出来的名字盲目 `Delete`！必须先全部 `Get` 一遍，逐个强校验三个不可伪造的归属标签：`managed-by`、`container-id`、`worker` 是否与待删工作区完全一致。只要任意一个资源标签对不上（比如手工重建过或存在命名碰撞），立即中止清理并告警，拒绝越界删除。
     - **第二阶段（瞬态落库 + 幂等删除）**：先把 SQLite 状态原子推进到瞬态 `deleting`（防止用户此时并发触发 Resume 或配置下发），再按顺序删 K8s 资源；中途哪怕控制面崩溃、网络中断导致删了一半，重启后 Reconciler 看到 `deleting` 状态可以安全幂等地把剩余资源补删干净（`404 NotFound` 视为已删），直到全清完才落终态或清理记录。
- **补充弹药（追问再掏）**：
  - **项目真实例证**：这整套机制都直接来自 `Agent Platform` 的真实生产设计——`Provision` vs `Resume` 严格隔离、升级校验能力版本禁止静默降级、`Release` 硬顺序 `IPC Unregister -> ConditionalRelease CAS -> Scale 0`、`Purge` 先全量 Get 验 `managed-by`/`container-id`/`worker` 三标签再 Delete 并走 `deleting` 瞬态幂等补尾。
  - **为什么 `IPC Unregister` 要置 `tombstone`？** 休眠过程中旧的常驻 Worker 在收到 `SIGTERM` 到彻底退出之间可能还有几秒存活窗口，如果它的密钥轮换/断线重连协程刚好触发重连，没有 `tombstone` 标记就可能把刚注销的旧实例重新注册回控制面内存路由表里变成僵尸连接。
  - **K8s OwnerReferences 能不能替代两阶段标签校验？** 不能完全替代：首先跨命名空间或跨集群级资源不能设 OwnerReference；其次如果希望休眠（删 Deployment 或 Scale 0）甚至重建 Deployment 时 **PVC 绝对不能被级联误删**，就不能轻易把 PVC 的 OwnerReference 挂到 Deployment 上；用显式归属三标签 + 两阶段核验可控性高得多。
- **及格线 / 加分 / 红旗**：
  - 及格线：讲清为什么新建与恢复不能复用同一套 `CreateIfNotExists` 逻辑，以及删除前要校验标签归属、引入 `deleting` 中间态保证可重试。
  - 加分：准确列出 `Release` 三步硬顺序及倒序后果、解释 `tombstone` 防休眠窗口期连接复活、说明为何不能盲目依赖 K8s OwnerReference 级联删 PVC。
  - 红旗：主张写一个通用 `EnsureAll` 函数自动补齐所有缺失 PVC；或者按名字直接 `Delete` 不做 Get 标签核验；或者删完 K8s 资源才把 DB 改成 `deleting`。

---

**Q3.12【原理·L3·安全】为什么一次性沙箱 Pod 准入前检查网络隔离时，不能只验证“命名空间里存在一条 default-deny `NetworkPolicy`”，而必须全量扫描该命名空间下所有匹配目标 Pod 的策略，甚至再补一个无网探针 Pod？**

- **人话版**：只查“有没有一条 default-deny 策略”，就像只查大门上挂没挂锁，却不看旁边是不是有人新砸了三扇没上锁的窗户，也不试一下锁芯是不是塑料假的。K8s 的 NetworkPolicy 是并集叠加模型，而且 CNI 没生效时策略压根是张废纸，所以必须“静态全量算并集 + 动态探针实测”双管齐下。
- **主线（照这条线讲）**：
  1. **静态误判一：累加（Additive）放行让单条 Default-Deny 形同虚设**。假设命名空间里确实有你部署的 `default-deny-all` 策略，但平台其他团队、Helm Chart 或某次排障临时往同一个命名空间里塞了一条 `podSelector: {}` 且放行 `egress: [{}]` 或放行某个大网段（如 `0.0.0.0/0`）的策略。按照 K8s 并集语义，两条策略叠加后你的沙箱 Pod 依然畅通无阻。如果准入只查“存在 default-deny”，就会在完全暴露的情况下误判为安全放行。
  2. **静态误判二：语义边界与选择器匹配容易漏算**。策略里的 `podSelector` 可能是标签集合匹配（`matchLabels` / `matchExpressions`），`policyTypes` 可能漏写了 `Egress`，或者某些放行规则只允许到特定 CIDR/Namespace 但意外囊括了内网管理面（如控制面端口、metadata IP、云内网）。因此准入校验必须拉取命名空间**全部** `NetworkPolicy`，代入待创建沙箱 Pod 的完整 Labels 集合逐条求值：先确认至少一条策略有效覆盖了 `Egress` 隔离，再把所有命中该 Pod 的策略做并集展开，确保最终允许集合严格落在预期白名单（例如空集或仅允许受控网关 IP:Port）之内。
  3. **动态盲区：API 层面策略全对，不代表内核/CNI 真拦住了流量**。常见生产翻车包括：集群 CNI（如简单 Flannel）压根不实现 NetworkPolicy 控制器；Calico/Cilium 的节点 DaemonSet（`calico-node` / `cilium-agent`）挂了或 iptables/eBPF 规则同步卡死；或者某些云厂商集群没开启 NetworkPolicy 开关。APIServer 会照常接受并存储 `NetworkPolicy` YAML，静态扫描 100% 绿灯，但数据面裸奔。
  4. **无网探针 Pod（Runtime Network Probe）兜底闭环**：在集群接入初始化或关键周期检查时，往该沙箱命名空间起一个带同样沙箱标签的极轻探针 Pod，主动尝试连接外部/内网禁止端点（如外网不可达测试端口或受保护控制面探测地址），**必须验证连接确实被丢包/超时拒绝（fail-closed）**，才能给该命名空间发放沙箱准入通行证。
- **补充弹药（追问再掏）**：
  - **项目真实例证**：`Agent Platform` 的一次性任务（Ephemeral）执行引擎正是用这套双层机制守住沙箱边界：准入前累加核验命名空间下全部匹配 `NetworkPolicy` 确认 default-deny 未被旁路策略打穿，并辅以无网探针 Pod 实测 CNI 真实拦截能力，防止“配置看起来安全、实际全网裸奔”的静默失效。
  - **注意区分“DNS 解析失败”与“直连 IP 被拒”**：写无网探针时，不要只测 `curl https://example.com` 失败就以为断网了——有可能只是 DNS 被拦了但直连 IP（比如打内网某服务的 IP:Port）依然能通！探针必须直接测 TCP/UDP 原始 IP 建连（以及云元数据地址 `169.254.169.254` 等高危目标），且超时时间要设短可控。
  - **命名空间隔离最佳实践**：为了降低静态扫描复杂度和被无关业务策略误伤的概率，不可信沙箱最好独占独立 Namespace，并通过 RBAC 严格限制普通用户往该 Namespace 写 `NetworkPolicy`。
- **及格线 / 加分 / 红旗**：
  - 及格线：指出并集累加模型下其他策略可能打穿 default-deny，以及 CNI 不支持/故障会导致静态策略失效，说明需要全量扫描 + 实际连通性验证。
  - 加分：点出探针不能只靠域名测试而要测直连 IP、明确准入需要把目标 Pod 的完整 Labels 代入全部策略做并集校验、并提出独占 Namespace + RBAC 管控的治理建议。
  - 红旗：认为查到命名空间里有 `default-deny` 对象就 100% 安全；或者把探针做成访问一个真会挂的公网域名，公网波动反而导致误判“隔离成功”。

---

**Q3.13【原理·L3·云原生】RKE2 和 k3s 这类轻量化 K8s 发行版在架构上有什么差异？在做高密 Agent Pod 部署时，怎么拆解并优化 Pod 从创建到 Ready 的全链路耗时？**

- **人话版**：k3s 是为边缘和极低资源极致瘦身的单二进制发行版（默认嵌入 SQLite、打包常用组件进一个进程），而 RKE2 是面向生产安全合规的“企业级轻量化”（保留静态 Pod 跑控制面、原生内置 etcd、默认启用强安全基线与 FIPS/CIS 友好配置）。优化高密 Pod 启动耗时，必须沿着 `调度 -> 拉镜像 -> 卷挂载 -> 沙箱与容器初始化 -> 探针就绪` 五段逐个掐表，通常大头都死在镜像体积、RWO 卷挂载和冗余 InitContainer 上。
- **主线（照这条线讲）**：
  1. **RKE2 vs k3s 的核心架构差异**：
     - **进程模型与控制面托管**：k3s 把 `kube-apiserver`、`controller-manager`、`scheduler`、`kubelet`、`kube-proxy` 全部编译进单个 Go 二进制进程内运行，内存开销极小，默认用嵌入式 SQLite（可选外接 DB 或嵌入式 etcd），默认带 Flannel CNI 和 Traefik；RKE2（Rancher Government / Enterprise 级）走“k3s 的运维体验 + 标准 K8s 的安全架构”，控制面组件依然以 kubelet 托管的**静态 Pod**（容器化隔离）运行，数据存储强制走标准 **etcd**，默认 CNI 是 **Canal（Flannel + Calico NetworkPolicy）**，开箱即支持 `NetworkPolicy` 和更高强度的 CIS 安全基线。
     - **为何自托管 Agent 平台更偏爱 RKE2**：Agent 沙箱强依赖 `NetworkPolicy` 硬隔离、较新内核/containerd 特性（如 `hostUsers: false` 和 OCI Image Volume）以及稳定的 etcd 集群状态，RKE2 在单机/中小集群运维极简的同时保留了完整生产级安全边界，省去了给 k3s 魔改替换 CNI 和加固静态控制面的麻烦。
  2. **Pod 从创建到 Ready 的五段全链路耗时拆解（排查与优化框架）**：
     - **段 1：调度与准入（`PodScheduled`）**：通常几十毫秒。若慢，查 APIServer/Scheduler 排队、反亲和性/拓扑分布算力瓶颈、或外部 Validating/Mutating Webhook 超时。
     - **段 2：镜像拉取与解压（`Pulling -> Pulled`）**：最常见的头号杀手。优化抓手：基座/资产分离瘦身（如 `950 MiB -> 171 MiB`）、节点预热常驻基础镜像、`imagePullPolicy: IfNotPresent` 避免重复校验、同机房私有 Registry + 镜像分层合理化（稳定层在下、变动层在上）、必要时上惰性拉取（Stargz / Nydus）。
     - **段 3：存储卷准备与网络分配（`ContainerCreating`）**：RWO 云盘跨节点 Attach/Detach 往往吃掉 5–30 秒（旧 Pod 未彻底退出更会卡死）；CNI IPAM 池耗尽或大量 iptables 规则同步慢也会拖慢建沙箱。优化抓手：无状态临时盘全用本地 `emptyDir` / 内存盘 `emptyDir: {medium: Memory}`；热路径资产改 OCI Image Volume 零拷贝挂载；高密节点换 eBPF/Cilium 或 IPVS 减少规则规模，并调大节点 `maxPods` 与 Pod CIDR 掩码。
     - **段 4：InitContainer 与主进程冷启动（`Initialized -> Started`）**：消掉大体积文件拷贝类 InitContainer；压缩应用自身冷启动（Go 编译型静态二进制毫秒启动 vs 重型 Node/Python 进程；或把重型共享守护进程外提为单中心代理）。
     - **段 5：探针延迟（`Ready`）**：很多人随手配 `initialDelaySeconds: 10, periodSeconds: 10`，明明进程 200ms 就起来了，白白多等 10 秒才切流量！改为 `startupProbe` + 低 `initialDelaySeconds`（0–1s）+ 细粒度 `periodSeconds`（1–2s），立省数秒。
- **补充弹药（追问再掏）**：
  - **项目真实例证**：`Agent Platform` 在 RKE2 上做了两次极具代表性的启动优化：
    1. 常驻 Worker 通过“基座/资产分离 + OCI Image Volume 零拷贝挂载 + 抽离 Central Paseo 中心代理 + Go 轻量 `worker-bridge`”，把基座镜像从 `950 MiB -> 171 MiB`，单实例内存从 `560 MiB -> 42–102 MiB`，启动耗时直接降了 **54%**。
    2. 一次性任务侧针对 Pi 执行镜像剥离打包与预置依赖、优化初始化与清理并发，把 Pi 启动耗时从 **29s 压到 8s**，清理期并发提速 **7.6–11×**。
  - **高密部署的 kubelet / 内核必调参数**：单节点跑上百个 Agent Pod 时，默认 Linux/kubelet 上限很容易撞墙——重点核查 `kubelet --max-pods`（默认 110）、`fs.inotify.max_user_instances` / `max_user_watches`（海量文件监听极易报 `too many open files`）、`pid.max` / `podPidsLimit`、以及 `net.ipv4.ip_local_port_range` 与 conntrack 表大小。
- **及格线 / 加分 / 红旗**：
  - 及格线：准确对比 k3s（单进程极简、默认 SQLite/Flannel）和 RKE2（静态 Pod 控制面、etcd、默认带 NetworkPolicy 的 Canal、安全合规），能按调度/拉镜/挂卷/初始化/探针五段拆解启动耗时。
  - 加分：拿出具体的量化优化闭环（镜像瘦身、OCI Image Volume、探针参数压缩、`inotify`/conntrack 等高密宿主机调优），说明为什么 RKE2 契合安全沙箱平台。
  - 红旗：以为 k3s 默认支持 NetworkPolicy 隔离（纯 Flannel 默认不执行，除非显式启用其内置 kube-router 策略控制器或换 CNI）；或者优化启动耗时只知道喊“加机器加 CPU”，不会按 Pod Condition 时间戳定位瓶颈段。

---

## 3.3 品味与判断（Q3.14–Q3.16）

**Q3.14【品味·L4·架构】在自托管 Agent 平台里管理每个用户的持久化工作区，应该用原生 Deployment + PVC、StatefulSet，还是自己写自定义 CRD + Operator？怎么权衡？**

> 场景白话：每个用户的工作区是一个独立有状态的常驻容器（带独立数据盘、独立模型配置、独立镜像版本、能单独休眠归零也能单独升级），不是那种“一模一样扩 10 个副本凑成一个分布式集群”的中间件。选型一旦选错，后面改起来极其痛苦。

参考思路：
1. **为什么“每工作区独立单副本 Deployment（`Recreate`）+ 独立 PVC”往往是自托管平台的最优甜点**：
   - **异构独立演化能力最强**：每个工作区挂着不同的用户数据盘、不同的 Agent 插件/能力版本、不同的模型 Secret，用户 A 升级镜像或休眠归零完全不影响用户 B。用“1 工作区 = 1 Deployment (`replicas: 0|1`, `Recreate`) + N PVC + Secret”模型，K8s 原生免费替你兜底了节点故障重启、Pod 自愈和简单休眠（改 `replicas=0` 即可，无需自己手搓 Pod 生命周期看护）。
   - **认知与运维成本最低**：不用往集群里安装 CRD、维护 `kubebuilder`/conversion webhook、也不用处理集群管理员拒绝授予 ClusterRole 修改 CRD 的权限壁垒，在用户自托管的 RKE2/k3s 集群上开箱即用。
2. **为什么 StatefulSet 反而是“看似专业、实则别扭”的错配**：
   - **StatefulSet 解决的是“同构多副本有序集群”（如 etcd、Kafka、ZK）的问题**：所有副本共享同一套 PodTemplate 和 `volumeClaimTemplates`，按 `0, 1, 2...` 序号扩缩容。
   - **如果把所有用户塞进一个 StatefulSet**：用户 2 号要休眠，你不可能只缩掉 `pod-2` 而留着 `pod-3`！用户 1 号要升级 Codex 插件，也没法单独滚动 `pod-1`。
   - **如果改成“1 工作区 = 1 个单副本 StatefulSet”**：你失去了 StatefulSet 唯一擅长的有序多副本价值，却平白背上了 `volumeClaimTemplates` **创建后几乎不可变**（扩容或增减挂载盘极难迁移）的枷锁，还不如直接用 Deployment (`Recreate`) + 控制面显式管理独立 PVC 来得干净可控。
3. **什么时候才真正值得上自定义 CRD + Operator？**
   - 当平台演进为**纯声明式 GitOps / 多团队通过 `kubectl apply` 管理工作区**（K8s API 本身就是你的对外产品 API），或者需要承接大规模多集群声明式联邦、复杂自定义调度/自动伸缩控制器生态（如 KEDA / Kubeflow Notebook Controller）时，CRD + Operator 的收益才盖过维护成本。
   - 反之，如果平台本来就有自己的业务控制面（SQLite/PG 存用户、审批、配额、审计、凭证脱敏、前端控制台），硬上 CRD 反而制造了**双真源（DB 与 etcd 互相同步）**的同步地狱：谁覆盖谁？Webhook 挂了怎么办？CRD schema 升级怎么兼容老实例？`Agent Platform` 选择原生 Deployment (`Recreate`) + 独立 PVC + 控制面单写者账本，正是踩准了“单一真源、低运维门槛、异构独立演进”的工程品味。

- **追问链**：
  1. *追问 1*：既然 `replicas` 只有 0 和 1，那干嘛不连 Deployment 都不要，控制面直接创建裸 Pod + PVC？
     - *答法*：裸 Pod 遇到节点宕机、kubelet 驱逐（Eviction）或 OOM 宿主机回收后不会自动重建，必须由你自己的控制面全天候盯着 Pod Watch 做自愈重拉；一旦控制面临时升级停机 30 秒，节点恰好驱逐了一批工作区，恢复就全停摆。留一层单副本 Deployment，相当于把“同期望态下的故障自愈”白嫖给成熟的 `kube-controller-manager`，而控制面只需管更高层的业务状态机（创建/休眠/升级/清理）。
  2. *追问 2*：如果未来真的要让用户按需把工作区从单副本扩展到“1 主工作区 + N 个并行子任务执行器”，现有模型会崩吗？
     - *答法*：不会。常驻工作区依然是单副本 Deployment（守住有状态主盘），突发并行子任务走无状态或只读共享的一次性 Pod/Job（像 `Agent Platform` 已拆出的 Ephemeral 执行引擎 + 只读/读写工具池），动静分离比硬把有状态工作区扩多副本健康得多。
- **及格线 / 加分 / 红旗**：
  - 及格线：能指出工作区是“每用户异构独立状态”而非“同构有序集群”，排除多用户共享单个 StatefulSet，比较出 Deployment+PVC 与 CRD+Operator 的复杂度差异。
  - 加分：点出“单副本 StatefulSet 受限于 `volumeClaimTemplates` 不可变”、“已有业务 DB 时强上 CRD 会制造双真源同步地狱”、以及相比裸 Pod 保留 Deployment 的自愈价值。
  - 红旗：一听到“有状态”就条件反射喊必须用 StatefulSet；或者觉得做平台不写个 CRD Operator 就显得不够云原生高级。

---

**Q3.15【品味·L4·架构】面向中小规模团队的自托管控制面，单副本部署够用吗？要不要为了所谓的“高可用”硬上多副本 + Leader Election？收益和隐性代价怎么算？**

> 场景白话：控制面平时只负责“建工作区、改配置、发休眠、做 60s 巡检”，数据面（已经跑起来的 Worker 和独立 LLM Gateway）并不因为控制面重启 5 秒就断网。这时候架构评审上有人提出“单副本有单点故障，必须上 3 副本 + K8s Lease Leader Election + 外置 PostgreSQL”，你怎么回怼或权衡？

参考思路：
1. **先分清“控制面短暂不可用”和“数据面中断”的真实爆炸半径**：
   - 在架构解耦得当的平台里（如 `Agent Platform`），**控制面不是数据面流量必经路径**：已运行的常驻 Worker、独立的零依赖 LLM 网关（本地缓存路由与 last-known-good 降级）在控制面重启的 5–15 秒内完全不受影响，用户对话和模型调用照常跑。
   - 真正受影响的仅仅是这十几秒内的“新建/休眠/修改配置”管控 API，而 K8s Deployment 自身能在几秒内拉起新副本，对中小团队自托管场景而言，年化可用性轻松做到 99.9%+。
2. **硬上“多副本 + Leader Election + 外置 DB”的真实隐性代价**：
   - **部署门槛翻倍**：原本单二进制 + 嵌入式 SQLite WAL + 1 块 PVC 的极简自托管交付，瞬间膨胀成必须运维高可用 PostgreSQL（主从/Patroni/备份/连接池）+ 多副本控制面。
   - **脑裂与租约抖动的新故障源**：Leader Election（K8s `Lease` 锁）不是银弹——遇到 GC STW、网络分区或节点时钟抖动导致续租超时，新 Leader 已经上位，老 Leader 在发现失锁退出前的几百毫秒内依然可能发出带有副作用的 K8s 写请求（除非全链路引入 Fencing Token 单调代际校验，但 K8s 原生 API 并不替你校验自定义 Fencing Token）。**很多中小系统引入多副本 Leader Election 后，真实可用性反而比单副本更低**（因为自己写出了脑裂和切主状态撕裂 Bug）。
   - **内存态机制全面复杂化**：像单机细粒度实例锁、内存 `wakeInbox`、本地长轮询等待队列、以及 `handedOff = true` 后台异步下发锁交接，一旦改成多副本无状态 API 接收请求，就必须全套重写为分布式锁 + 跨节点 RPC 转发或消息队列。
3. **清晰的演进分界线（什么时候该切多副本）**：
   - **留在单副本的甜点区**：自托管/私有化部署、百级以内并发工作区、控制面写入 QPS 不高（< 100 WPS）、且控制面崩溃恢复时间（RTO < 15s）业务可接受；重点应把精力花在**状态机幂等崩溃恢复**（比如 `deleting` 补尾、配置下发断连记 `unknown` 不盲目重放、SQLite 定时备份）上，而不是堆多副本。
   - **必须切多副本 + 外置 PG 的触发信号**：(1) 商业化 SaaS 签署了硬性 SLA（要求管控 API 零升级停机窗口）；(2) 多地域/千级以上工作区导致单机 CPU/SQLite 写锁成为真实瓶颈；(3) 业务把高吞吐数据面强耦合进了控制面且无法拆分。即便演进，也建议**把“无状态读/接入网关”与“单活状态协调器（或按租户分片）”分开扩展**，不要一锅端做全活多写。

- **追问链**：
  1. *追问 1*：那单副本控制面做版本升级（滚动发布）时，如果用了 SQLite PVC，怎么避免升级期间双副本同时挂载写坏 SQLite？
     - *答法*：与 Worker 同理，单副本带 RWO PVC 的控制面 Deployment 必须配 `strategy.type: Recreate`（以及 `ReadWriteOncePod` 若集群支持），同时进程启动前对 SQLite 配合进程退出优雅排空（Graceful Shutdown：停接新写请求 -> 等在途事务和短临界区完成 -> `checkpoint` + 关闭 DB -> 退出），确保旧进程完全释放文件锁后新进程才接管。
  2. *追问 2*：单副本所在节点突然彻底断电宕机（Node `NotReady`），K8s 默认要等 5 分钟（`pod-eviction-timeout`）才驱逐重建，这 5 分钟怎么压短？
     - *答法*：可以通过给控制面 Pod 配置更紧的 `tolerationSeconds`（针对 `node.kubernetes.io/unreachable` 和 `not-ready` 设为例如 30–60s），并结合节点级 Fencing / 存储插件支持快速 Force Detach，把极端硬件宕机 RTO 从 5 分钟压到 1 分钟内——前提是确保存储层不会双写。
- **及格线 / 加分 / 红旗**：
  - 及格线：能区分控制面和数据面影响半径，讲清盲目上多副本会带来外置 DB 运维、分布式锁复杂度和脑裂风险，不是副本越多越稳。
  - 加分：提出 Leader Election 切主瞬间的 Fencing Token 难题、给出清晰的演进量化边界（何时留单副本、何时迁 PG/分片），并指出单副本高可靠的核心在于**崩溃可恢复的状态机设计**和 `Recreate` 优雅关停。
  - 红旗：教条式回答“生产环境绝不能单副本，必须至少 3 副本”；或者完全忽略 SQLite 在多副本挂载下的锁崩溃问题。

---

**Q3.16【品味·L3·平台】集群中检测到了脱离控制面账本的“孤儿 K8s 资源”（Deployment / PVC / Secret），Reconciler 应该自动垃圾回收（GC）还是仅打标审计？**

> 场景白话：控制面 Reconciler 每 60 秒扫一遍集群里带有 `managed-by=agent-platform` 的资源，结果发现有个 Deployment 和一块装着用户代码数据的 PVC，在 SQLite 数据库里压根查不到记录。此时自动顺手删掉最省事，还是千万不能删、只能打标签报警？

参考思路：
1. **核心判断：有状态/不可逆资产（尤其是 PVC 和活跃工作区）严禁 Reconciler 自动 GC，默认“仅打标审计 + 告警 + 人工/显式审批清理”**。
   - **最致命的灾难场景——“账本回滚导致全集群大屠杀”**：假设运维误操作把控制面 SQLite/PG 恢复到了 2 小时前的备份，或者某次数据库迁移/查询 Bug 导致控制面漏查了一批正常租户记录。如果 Reconciler 具备“凡是 DB 里查不到的带标资源一律自动 `Delete`”的权限，短短 60 秒内，Reconciler 就会把过去两小时新建的所有正常用户工作区和持久化数据盘全部删得一干二净，把一个可恢复的 DB 小事故放大成不可逆的 P0 删库删盘灾难！
   - **次致命场景——“跨存储创建窗口期误杀”**：并发创建工作区时，哪怕是几秒内先建好了 Secret/PVC、DB 事务还没提交或正在重试补偿，如果自动 GC 刚好扫过且没有极严密的租约/宽限期保护，就会直接把刚生下来的合法资源腰斩。
2. **推荐的分级治理设计（以 `Agent Platform` 为蓝本）**：
   - **默认动作（安全底线）**：Reconciler 发现无主资源后，不执行任何破坏性删除，仅通过 Patch 给对象打上明确的审计标签（如 `agentplatform.io/orphan=true` 及发现时间戳），暴露 Prometheus 指标并触发告警，在控制台单独列进“孤儿资源巡检清单”，由管理员核对后再触发显式清理。
   - **可按资源危害等级做差异化（如果后期集群规模变大不得不自动清）**：
     - **绝不自动删**：PVC / PV（直接承载不可再生用户数据）。
     - **带多重熔断才考虑自动清**：纯无状态、可随时重建且无数据价值的短命临时资源（如已终止超过 24 小时的一次性 Ephemeral Pod/Job），即便做自动回收也必须叠加三重安全阀：(a) 必须满足足够长的宽限期（如 `creationTimestamp` 或 `orphan-since` 超过 24h）；(b) **熔断上限（Circuit Breaker）**：单轮发现孤儿比例超过总实例数的 10%（或绝对数 > N）时立即判定为控制面账本异常，全局熔断停删并拉响最高级告警；(c) 删除前仍走完整标签归属核验。

- **追问链**：
  1. *追问 1*：只打标不自动删，那遇到前面提到的“创建到一半崩溃留下的垃圾 Secret”怎么办？时间久了集群里不会堆满垃圾吗？
     - *答法*：正常创建失败的清理不是靠盲目孤儿 GC，而是靠**精准的同步补偿 + 瞬态状态机补尾**——比如 `Agent Platform` 在创建 OMP Secret 后如果后续步骤失败，`cleanupOMPSecret` 会在 `context.WithoutCancel` + 10s 超时下**先查 DB 确认确实无该行记录后再精准删除该特定 Secret**；而用户显式删除走 `deleting` 瞬态由 Reconciler 幂等补尾。这两条链路已经消化了 99% 的正常异常残留，真正沦为“未知孤儿”的是极低频的极端故障（如集群手改/DB 回滚），交给打标审计完全不会堆积失控。
  2. *追问 2*：如果运维手工在控制台确认要删某个孤儿，怎么防止他在点确认的瞬间，这个资源其实已经被人工修复回 DB 了？
     - *答法*：手动清理入口依然走实例锁 + 再次核对 DB 无归属记录 + K8s 对象当前仍带有 `orphan=true` 标签且 UID 未变（带 `Preconditions: {UID, ResourceVersion}` 传给 K8s Delete API），防止 TOCTOU 误删。
- **及格线 / 加分 / 红旗**：
  - 及格线：明确反对无脑自动删除孤儿资源（尤其是 PVC），举出“数据库回滚/查询故障导致 Reconciler 误删全量正常业务”这一核心反例。
  - 加分：区分“精准补偿/deleting 补尾”与“无主孤儿审计”，给出“打标 `orphan=true` + 分级治理 + 比例熔断器 + 宽限期 + Delete Preconditions UID 校验”的完整生产方案。
  - 红旗：觉得“既然叫 Reconciler 就必须把一切多余资源删干净才叫强一致”；完全没想到 DB 备份回滚或 Bug 会触发雪崩级误删。

---

## 3.4 工程实战与场景排错（Q3.17–Q3.19）

**Q3.17【实战·L4·云原生】请设计一套面向多租户/多实例常驻 Worker 的 K8s 密钥热轮换方案：要求控制面更新 Secret 后，运行中的连接做到零断连平滑切换（make-before-break），并且不把旧凭据或未就绪连接误切为主链路。**

> 场景白话：控制面和每个常驻 Worker 之间有一条常驻运维长连接（例如 TCP NDJSON 通道），靠共享密钥认证。安全合规或日常维护要求定期轮换密钥，既不能重启 Worker Pod（会打断用户正在跑的 Agent 任务），也不能粗暴“先改密码再断连重连”（会造成几十秒业务黑洞，且 kubelet 同步 Secret 到 Pod 磁盘需要十几秒到一分钟，控制面和 Worker 看到新密钥的时刻天然不同步）。

参考思路：
1. **底层载体设计：Projected Volume 无 `subPath` 挂载，吃透原子软链更新**
   - 每个 Worker 分配独立 Secret（如 `<id>-ipc`），通过 **Projected Volume 整目录挂载**进 Worker 容器的专用只读目录（绝不用 `subPath` 和环境变量），保证 kubelet 通过 `..data` 原子软链切换推送新密钥，不会读到半截文件。
   - **支持双密钥过渡窗口（Overlap Window）**：如果协议是双向校验，Secret 或服务端验签侧支持同时持有 `current` 和 `previous`（或带版本号/keyID）两把密钥，解决“控制面已经改完 Secret，但 kubelet 还没同步到 Worker 磁盘”的时间差，期间旧连接与正在重连的旧密钥不中断。
2. **监听与感知设计：目录 Watch + 哈希防抖（`TokenSource.Watch`）**
   - Worker 侧（或负责连接管理的组件）监听挂载目录的 `..data` 变更事件（辅以低频轮询兜底），读取最新 token 并计算内容摘要（SHA-256），确认内容相对当前生效密钥真的发生变化后，再触发轮换回调，避免 kubelet 周期性重复事件引发无意义重连风暴。
3. **核心切换协议：Make-before-break（先通后断）+ 连接代数 `gen` 隔离**
   - **第一步（后台建新链）**：收到新密钥通知后，**绝不立刻关闭当前活跃连接**！而是在后台用新密钥发起一条全新的并行连接，走完完整的 TLS/协议握手（如 `ProtocolVersion` 校验 + 认证通过）。
   - **第二步（失败保底）**：如果新连接握手失败（比如网络抖动、新 Secret 还没被对端感知、或写错了格式），直接丢弃这条未就绪连接并按退避重试，**旧的活跃连接全程毫发无损继续承接业务**，彻底杜绝“把未就绪连接切为主链路导致全断”。
   - **第三步（原子切主与代际防误伤）**：只有新连接完全握手成功就绪后，给它分配单调递增的连接代数 `gen = prevGen + 1`，在锁保护下原子替换活跃连接指针（如 `frameEngine` 的当前通道），新发的帧全走 `gen` 新链；此时再对旧连接（`gen - 1`）执行优雅关闭（排空在途帧或发 EOF）。
   - **第四步（防旧链断连回调误杀新链）**：旧连接关闭后会异步触发它的 `onDisconnect` / 清理协程，必须严格比对 `if engine.activeGen != myGen { return }`，**只允许当前活跃代数清理主状态**，防止延迟到达的旧链断连事件把刚刚切上去的健康新链给误摘了！
4. **帧完整性与休眠防复活闭环**
   - **防半帧撕裂**：如果某次写操作超时或被 `context` 取消，底层 TCP 缓冲区可能已经发出半条 NDJSON 帧，绝不能在原连接上继续发下一条消息！借助 `context.AfterFunc` 在取消瞬间立刻 `detach` 并关闭该代连接，强制重连恢复帧边界。
   - **防休眠期轮换触发“僵尸复活”**：当工作区触发休眠/销毁执行 `Unregister` 时，在连接注册表里给该实例打上 **`tombstone`（墓碑）**，此后哪怕旧 Pod 在退出前夕触发密钥轮换重试建连，注册表见到 `tombstone` 直接拒收，杜绝已休眠实例的幽灵复活。

- **追问链**：
  1. *追问 1*：在“新连接已切主、旧连接正在优雅关闭”的那几百毫秒里，如果控制面刚从旧连接发出去一个请求，但响应还没回来，业务上怎么不丢结果？
     - *答法*：控制面侧维护按 `requestID` 索引的在途回调表，切换活跃发送连接时，仅把**新的出站请求**路由到新 `gen` 连接；旧连接先半关/停止发新帧，但它的读协程继续把已发出的在途响应读完（设短排空超时，例如 5s）再彻底 `Close`，或者对幂等读请求支持重发、对非幂等下发请求断连归为 `unknown` 不盲目重放。
  2. *追问 2*：怎么验证旧密钥在轮换完成后真的彻底失效了，防止因为 Bug 一直停留在双密钥共存状态？
     - *答法*：把轮换拆成清晰的两阶段状态机：Phase 1 写入新密钥（新旧双认可），记录每个实例汇报的已生效 `keyVersion`/`gen` 指标；待确认该实例已切到新 `gen`（或超过最大 kubelet 同步宽限期如 3 分钟）后，Phase 2 自动回收旧密钥并收紧只认新密钥，同时监控旧密钥命中计数归零。
- **及格线 / 加分 / 红旗**：
  - 及格线：提出用非 `subPath` 挂载 Secret 实现不重启更新，说明“先用新密钥建新连接握手成功再切流量、关旧连接”的 make-before-break 思路，并考虑到 kubelet 同步延迟。
  - 加分：引入连接代数 `gen` 防止旧连接关闭回调误伤新连接、引入 `tombstone` 防止休眠窗口重连复活、说明 `context.AfterFunc` 写超时立即 `detach` 防半帧撕裂（完整还原 `Agent Platform` 的 Go-TS `frameEngine` + `<id>-ipc` 实践）。
  - 红旗：更新 Secret 后直接 `kubectl rollout restart` 重启 Pod 算“热轮换”；或者收到文件变更就先 `conn.Close()` 再重连；或者用 `subPath` 挂载单文件以为能热更新。

---

**Q3.18【排错·L3·云原生】线上更新一个挂载了 RWO 数据盘的常驻 Worker Deployment 后，新 Pod 长期卡在 `ContainerCreating`，Events 报 `Multi-Attach error for volume "pvc-xxx" Volume is already exclusively attached to one node and can't be attached to another`，同时旧 Pod 处于 `Terminating` 迟迟不退出。怎么快速定位与止血？**

- **故障现象**：更新 Deployment 镜像后，旧 Pod 停在 `Terminating` 超时不动，新 Pod 被调度到另一节点并卡死在 `ContainerCreating`，`kubectl describe pod <new-pod>` 报 `Multi-Attach error for volume "pvc-xxx"`。

- **排查链路**：
  - **第 0 步（先定性并看两个核心对象状态）**：
    - 执行 `kubectl get pod -o wide` 确认新旧 Pod 是否落在不同节点、旧 Pod 卡在 `Terminating` 多久；
    - 执行 `kubectl get deployment <name> -o jsonpath='{.spec.strategy}'` 检查发布策略（是不是错配成了 `RollingUpdate` 而非 `Recreate`！）；
    - 执行 `kubectl get volumeattachment | grep <pv-name>` 查底层 CSI 当前究竟把卷附着（Attached）在哪个节点、是否卡在 `DeletionTimestamp` 等待 Detach。
  - **第 1 层（查旧 Pod 为什么 `Terminating` 退不掉 — 最常见根因）**：
    - 执行 `kubectl describe pod <old-pod>` 看 Events 和 `Finalizers`，再看容器日志 `kubectl logs <old-pod> --previous` 或当前日志。
    - **判据与分支**：
      1. *进程不处理 `SIGTERM`（常见 PID 1 吞信号、shell 脚本起子进程未 `exec`、或死锁在长轮询/等待 I/O）*：旧 Pod 必须硬等完 `terminationGracePeriodSeconds`（如果被设成了 300s 甚至更长就会卡几分钟）才吃 `SIGKILL`。
      2. *容器进程卡在内核不可中断睡眠态 `D`（Uninterruptible Sleep）*：登录旧节点 `ps aux | grep <pid>` 查进程状态为 `D`（常见底层 NFS/块存储链路卡顿或内核 Bug），此时连 `SIGKILL` 都杀不死，kubelet 无法卸载挂载点，VolumeAttachment 永远不释放。
      3. *旧节点本身 `NotReady` / 失联*：节点宕机断网，kubelet 没法回报 Pod 已死，K8s 出于防脑裂不敢单方面从活节点强制摘盘（默认等 6 分钟 Force Detach 窗口，前提是确认旧节点真不可达或 CSI 支持）。
      4. *Pod 挂了自定义 Finalizer 未清理*：卡在第三方控制器没移除 Finalizer。
  - **第 2 层（查 CSI VolumeAttachment 为什么没 Detach）**：
    - 如果旧 Pod 实际上已经彻底消失，但新 Pod 仍报 `Multi-Attach`，查 `kubectl describe volumeattachment <va-name>` 和 CSI Controller / 节点 `csi-nodeplugin` 日志：可能是云厂商 OpenAPI 限流、节点 `umount` 报 `target is busy`（宿主机残留进程或残留挂载命名空间占着目录）。
  - **止血顺序（先保数据绝对安全，严禁一上来就 `--force --grace-period=0`！）**：
    1. **严禁直接无脑 `kubectl delete pod <old-pod> --force --grace-period=0`**：当旧节点还活着且旧容器进程还在往 RWO 盘写数据时，强制从 APIServer 抹掉 Pod 对象并不会杀死节点上的真实进程！一旦触发强行 Detach/Attach 到新节点，双节点并发写同一块块存储文件系统（ext4/xfs）会**瞬间把文件系统元数据写烂丢光数据**！
    2. **安全止血路径**：
       - 若旧节点在线：先检查旧容器业务是否安全停写，登录旧节点（或通过诊断工具）确认旧容器进程已真正终止且 `mount | grep <pv>` 已卸载；若只是 `terminationGracePeriodSeconds` 过长且确认无写盘，发 `SIGKILL` 结束容器主进程，kubelet 会立刻走完正常清理并自动触发安全 Detach，新 Pod 几秒内自动挂盘启动。
       - 若旧节点已彻底死机断电（物理确认已下电/隔离网络，不可能再写盘）：再删除旧节点/清理旧 Pod 与卡死的 `VolumeAttachment`，让 CSI 接管重新 Attach 到新节点。
  - **根治措施**：
    1. 挂载 RWO PVC 的单副本 Deployment **强制改用 `strategy.type: Recreate`**（若 K8s 1.27+ 且 CSI 支持，叠加 `ReadWriteOncePod` 访问模式）。
    2. 修复容器内 PID 1 信号处理（用 `tini` / `dumb-init` 或 Go 主进程正确捕获 `SIGTERM` + 优雅排空 + 设合理的 `terminationGracePeriodSeconds`，例如 30s），杜绝进程死扛不退出。
    3. 对于有状态的持久化目录，必要时加节点亲和性（软亲和优先调度回原节点，减少跨节点 Detach/Attach 耗时）。

- **及格线 / 加分 / 红旗**：
  - 及格线：能查 Deployment 策略（`RollingUpdate` vs `Recreate`）、查旧 Pod `Terminating` 原因（`SIGTERM` 未处理/节点失联）以及 `VolumeAttachment` 状态，给出先确保旧进程退出再恢复的方案。
  - 加分：严厉警告为什么**不能在旧节点仍存活时直接 `--force --grace-period=0` 删 Pod**（会导致双节点同时写同一 ext4/xfs 块设备直接毁盘），并给出查 `D` 态进程、`mount` 占用与 `tini`/优雅关停的完整闭环。
  - 红旗：止血第一步就张口来“直接 `kubectl delete pod --force --grace-period=0` 删掉旧 Pod 就好了”——这是运维面试里的直接红牌项。

---

**Q3.19【排错·L3·平台】控制面对一个常驻工作区执行休眠（Release）操作，日志显示 `Scale to 0` 返回成功，Pod 也确实销毁了，但不到一分钟，Deployment 的 `replicas` 又莫名其妙被拉回 `1`，Pod 自己重新拉了起来。请给出完整排查链路与根因。**

- **故障现象**：调用休眠接口返回 200，K8s Deployment 确实经历过 `replicas: 1 -> 0` 且 Pod 终止；大约 10–60 秒后，Deployment `replicas` 自动变回 `1`，新 Pod 被重建拉起。

- **排查链路**：
  - **第 0 步（精准捉凶：谁改了 Deployment 的 `replicas`？）**：
    - 立刻查看 Deployment 的 `managedFields`：`kubectl get deploy <name> -o yaml` 盯紧 `metadata.managedFields` 里修改 `spec.replicas` 的 `manager`（字段管理器名）和 `time` 时间戳；
    - 如果集群开了 APIServer Audit Log，按 `objectRef.name=<deploy>` + `verb in (patch, update)` 直接拉出把 `replicas` 改成 1 的真实调用者（User/ServiceAccount、SourceIP、UserAgent）。
    - **判据**：第一时间把“外部组件改的”和“自家控制面改的”一刀切开！
  - **第 1 层（分支 A：外部声明式组件反向覆盖）**：
    - 若 `manager` 是 `argocd-application-controller` / `flux` / `kustomize-controller` / `helm`：说明该工作区 Deployment 被纳入了 GitOps 自动同步（Self-Heal），Git 仓库里写死了 `replicas: 1`，控制面手工 Scale 0 在下一个同步周期立刻被 GitOps 覆写回来。
    - 若 `manager` 是 `kube-controller-manager`（HPA）或 `keda-operator`：检查命名空间下有没有针对该 Deployment 的 HPA（`minReplicas: 1`）或 ScaledObject，HPA 不会允许副本低于 `minReplicas`。
  - **第 2 层（分支 B：自家控制面 Reconciler 反向“纠偏” — 结合 60 秒周期的高度特征）**：
    - 注意题干关键时间特征：“**不到一分钟**”，正好吻合控制面 Reconciler 60 秒周期补偿循环！
    - 查控制面数据库（如 SQLite）里该工作区当前的期望状态字段 `status` / `desired_state`，同时拉控制面日志 grep 该工作区 `container_id`。
    - **典型根因 1（休眠顺序写反导致的竞态/半失败）**：Release 代码先调了 K8s `Scale(0)`，后改 DB 状态为 `released`——如果改 DB 这一步因并发锁/CAS 条件不满足/网络超时/进程重启失败，DB 里依然停在 `running`，下一个 60s Reconciler 醒来看到“DB 期望 `running`，K8s 实际 `0`”，就会忠实地执行电平纠偏把它拉回 `1`！
    - **典型根因 2（缺少实例锁导致的并发读旧快照覆盖）**：Reconciler 在休眠开始前 200ms 已经从 DB 读出了 `status=running` 的快照（未持实例锁），此时 API 完成休眠把 DB 改成 `released` 并 Scale 0，紧接着 Reconciler 拿着手里的旧快照把 K8s `Scale(1)` 写回去了。
    - **典型根因 3（多副本控制面或残留旧进程脑裂 / 僵尸重连触发唤醒）**：集群里意外跑了两个控制面实例（如部署时用了 `RollingUpdate` 导致新旧控制面共存），或者 Worker 退出前通过旧运维通道发心跳/回调错误地把状态翻回 `running`（缺少 `Unregister` `tombstone` 保护）。
  - **止血与根治顺序**：
    1. **止血**：先确认真相（DB 状态 vs K8s 状态）；若是外部 GitOps/HPA 误管，立刻解绑或加 `ignoreDifferences`；若是控制面 DB 状态未推进，通过受控运维入口把 DB 期望态修正为 `released` 并触发一次同步。
    2. **根治**（对照 `Agent Platform` 生产级铁律）：
       - 强制 `Release` 硬顺序：**`IPC Unregister（置 tombstone） -> SQLite ConditionalRelease CAS（先把 DB 原子改成 released） -> K8s Scale 0`**，DB 没改成功绝不碰 K8s。
       - API 写路径与 Reconciler 共享实例级细粒度锁（API `wait`，Reconciler `tryLock`），且 Reconciler 拿到锁后**必须在锁内重新读 DB 最新状态**再做决策，严禁拿锁外旧快照调 K8s。
       - 控制面自身坚持单写者（`Recreate`），隔离外部 GitOps 对动态工作区资源的管理范围。

- **及格线 / 加分 / 红旗**：
  - 及格线：知道先通过 `managedFields` / Audit Log 定位是谁把 `replicas` 改回 1，并能想到两类核心嫌疑人：外部控制器（HPA/GitOps）和自家 Reconciler 与 DB 状态不一致。
  - 加分：敏锐捕捉到“不到一分钟”对应 60s Reconciler 周期，精准推导出 `Scale 0` 与 `DB CAS` 倒序竞态、无实例锁的锁外旧快照覆盖，以及 `IPC Unregister` 缺 `tombstone` 三类深水根因，并给出 `Unregister -> CAS -> Scale 0` 的铁律。
  - 红旗：不查 `managedFields`/日志，瞎猜“是不是 K8s Deployment 自己坏了自动把 0 改成 1”（K8s Deployment Controller 绝不会擅自修改 `spec.replicas`）。

---

## 3.5 开放加餐（Q3.20）

**Q3.20【开放·L5·架构】假设当前的 Agent 平台从单集群 RKE2 + 单副本控制面，演进到多集群、多地域、支持突发潮汐算力的弹性调度平台，你会先动哪三层？每层怎么保证不把现有简单性和强一致性玩坏？**

> 场景白话：这题不是考你背多集群全家桶（Karmada/Istio/Cilium ClusterMesh），而是考你能不能把单集群里最值钱的几条设计哲学——“单一写者收敛”“数据面与控制面解耦”“强安全隔离”——无损扩展到多集群，而不是一口气引入十个中间件把系统改瘫。

讨论框架：
1. **第一层先动：集群抽象与控制面分片（Control Plane Federation / Cell-based Architecture）—— 守住“单工作区单写者”底线**
   - **怎么动**：不要把所有集群塞进一个巨型多活控制面里做跨洲分布式锁，而是把“全局路由/账号目录”与“**Cell 级（按集群/地域切分）工作区控制面**”拆开：
     - 全局层（薄控制面，PG 主从/多地域只读副本）：只管用户租户归属、工作区元数据路由表（`workspace_id -> cell_id`）、配额与统一认证。
     - Cell 层（每个 RKE2/EKS 集群内依然保持轻量的单写者 Reconciler + 本地账本，或者按 `cell_id` 强绑定的单活分片）：继续负责该集群内所有工作区的生命周期、实例锁、`wakeInbox` 和本地 K8s 调谐。
   - **为什么不玩坏**：每个工作区在任何时刻都归属且仅归属一个 Cell 的单一写者，原有单集群的强一致状态机（`Provision`/`Resume` 隔离、两阶段 `Purge`、`Release` CAS）**一行核心语义都不用重写**，故障域也天然隔离在单个 Cell 内，不会一处集群 APIServer 抽风拖垮全网。
2. **第二层动：数据面接入与身份联邦（Zero-Trust Edge Routing & Multi-Cluster Gateway）—— 延续“控制面不进数据面”原则**
   - **怎么动**：
     - 边缘统一入口按 `workspace_id` / JWT 里的 `cell_id` 做七层就近路由到对应地域的 Central Proxy / LLM Gateway，跨地域不再回源中心节点转发流式 SSE/WebSocket。
     - 把现有的单集群双 CA + SPIFFE URI SAN 体系升级为带 **Trust Domain（如 `spiffe://cell-us-west.example.internal/worker/<podUID>`）的联邦信任根**，各 Cell 独立签发短生命周期证书，防止一个边缘算力集群沦陷后凭据横向通吃全网所有集群。
     - LLM 网关继续保持零依赖就近部署在各地域，通过只读配置分发（或区域缓存）保住 last-known-good 自治能力，单地域断网不影响本地已运行任务的降级与收尾。
3. **第三层动：算力形态分层与弹性调度（Stateful Residency vs Stateless Bursting）—— 区分“有状态常驻”和“无状态潮汐”**
   - **怎么动**：不要幻想把带着几十 GB RWO 数据盘的有状态工作区在多地域之间秒级漂移（块存储跨地域复制延迟和一致性代价极高），而要沿着现有架构把算力硬切两类：
     - **有状态常驻工作区（Home Cell 粘性）**：绑定在离用户最近的固定 Cell（配合云盘快照跨区异步灾备，只有整地域灾难时才做显式迁移恢复，遵守 `Provision` vs `Resume` 铁律不自动建空盘）。
     - **无状态突发潮汐算力（Ephemeral Runs / 工具沙箱 / 批处理推理）**：天然无 RWO 盘绑定，通过全局调度器按各集群实时水位、Spot/竞价实例价格和镜像预热状态跨集群派发，结合 Karpenter/Cluster Autoscaler 节点池秒级弹出 + 预热 OCI Image Volume 资产镜像，波峰吃完立刻缩容回零。
   - **观测与容量护栏**：多集群最怕“盲调导致雪崩”，必须先上齐跨 Cell 的统一背压信号（如 `429 + Unclaimed` 语义透传给全局调度器快速重路由到空闲 Cell，但一旦已被某 Cell Claimed 落盘就严禁跨集群重放，守住 Exactly-Once 底线）。

- **追问链**：
  1. *追问 1*：如果用户从亚洲出差到了北美，他的有状态工作区绑在亚洲 Cell，访问延迟变高或者亚洲集群要下线维护，怎么做跨集群迁移？
     - *答法*：走显式、可审计的“冻结迁移工作流”而不是透明漂移：源 Cell 执行 `Release` 休眠确保无写盘 -> 对 PVC 做一致性快照/增量同步（如 Velero/CSI Snapshot + 对象存储中转）到目标 Cell 并校验摘要 -> 目标 Cell 按 `Provision-from-Snapshot` 挂载并验证 -> 原子切换全局路由表 `workspace_id -> new_cell_id` -> 观察窗口期过后再由源 Cell 走两阶段 `Purge`。
  2. *追问 2*：全局路由表和 Cell 本地账本之间出现状态短暂不一致（比如全局以为在 `running`，Cell 已经 `failed`）怎么收敛？
     - *答法*：明确**真相所有权**：`workspace_id -> cell_id` 归属权以全局层为准，工作区运行态明细以所属 Cell 为唯一真源；全局层只做轻量异步状态投影（供列表页展示），任何关键写操作（Resume/Release/Run）一律直达目标 Cell 并在 Cell 侧以实时状态机为准执行 CAS 校验，杜绝拿全局陈旧投影做决策。
- **及格线 / 加分 / 红旗**：
  - 及格线：能按控制面分片、数据面路由/安全、有状态与无状态算力分层三个维度拆解，避免用跨地域强一致分布式锁硬撑。
  - 加分：提出 Cell-based 架构复用现有单写者强一致状态机、把 SPIFFE 扩展到多 Trust Domain 限制爆炸半径、区分 Home Cell 粘性与无状态 Ephemeral 潮汐调度，并把 `Unclaimed` 重路由与 `Claimed` 禁跨集群重放无缝衔接起来。
  - 红旗：上来就说“把 RWO 全换成跨地域 NFS/CephFS 让所有工作区全球随便飘”；或者提议做一个全球跨洲强一致 etcd/多活控制面集群。
