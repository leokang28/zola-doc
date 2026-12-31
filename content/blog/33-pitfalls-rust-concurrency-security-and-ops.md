+++
date = 2026-12-31T13:30:00+08:00
description = "汇总 Rust/Tokio/Tantivy 高并发服务、纵深安全边界、输入炸弹防御、HTTP Keep-Alive、前端控制台与容器运维部署中的真实踩坑与避坑清单"
draft = false
title = "Rust 高并发服务、纵深安全与容器运维避坑录"

[extra]
keywords = "Troubleshooting, Pitfalls, Rust, Tokio, Tantivy, Concurrency, Security, RBAC, DoS, Keep-Alive, Nginx, Docker"
series = "Troubleshooting & Pitfalls"
toc = true
display_published = true

[taxonomies]
tags = [
    "Troubleshooting",
    "Rust",
    "Search Engine",
    "Observability",
    "System Design",
    "Notes",
]
+++

# Rust 高并发服务、纵深安全与容器运维避坑录

底层算法与数据库跑通之后，线上真正会打崩进程、打满连接池、撕开权限边界或让运维脚本静默失效的，往往藏在**并发准入顺序、后台线程生命周期、不可信输入解析、协议超时错配以及部署脚本细节**里。

本文汇总了[生产加固](@/blog/26-hardening-search-and-rag-for-production.md)、[独立服务化与排障](@/blog/29-search-engine-ranking-kernel-standalone-and-observability.md)、[v3 切流](@/blog/30-knowledge-platform-v3-cutover-zero-reembed-and-engine-alignment.md)以及最新一轮全仓深度审计（P0–P3）中复现坐实的并发、安全、前端与部署避坑经验。

---

## 1. Rust / Tokio / Tantivy 并发与 Crash-Safety 深坑

### 1.1 先抢并发槽再读 HTTP Body（Slowloris 打满全站）

- **现象**：7 条核心接口原本先 `try_acquire_owned()` 占住 `search_workers` 或 `control` 并发信号量，再去异步读取客户端 HTTP 请求体。
- **隐患**：攻击者或弱网客户端只需建立少量慢速连接（每几秒发 1 个字节），就能在几秒内把全站搜索与控制槽位占满，正常请求全部返回 `503 Overloaded`。
- **根治（Body-Before-Permit）**：全链路统一改为**先在连接层带超时（`request_timeout_secs`）与严格字节上限（`Limited`）完整读完 Body，再抢并发信号量进入阻塞池**；确保昂贵的业务并发槽只服务已经就绪的有效请求。

### 1.2 Tantivy 孤儿合并线程 × 硬链接 CoW 的目录损坏风险

- **现象**：开启 `wait_merges_on_publish = false` 以降低发布延迟时，`CollectionIndex::writer` 仍使用默认的 `LogMergePolicy`，且提交后直接对外发布并对段目录执行硬链接 CoW 拷贝。
- **根因**：后台合并线程在未汇合的情况下继续向旧目录写入新合并段并删除旧段，与硬链接共享该目录的新代际或只读查询发生并发竞争。
- **根治**：在 `!wait_merges_on_publish` 模式下强制切为 `NoMergePolicy`（杜绝未受控后台合并），同时为 `Writer` 实现 `Drop` 守卫在错误/panic 展开路径等待合并任务彻底收敛。

### 1.3 三类隐蔽并发同步 Bug

| 问题 | 根因 | 根治方案 |
| :--- | :--- | :--- |
| **`collection_worker` 条件变量丢唤醒（Lost Wakeup）** | 生产者在未持有同一 `Mutex` 时调用 `cv.notify_all()`，消费者恰好在检查队列为空之后、进入 `wait()` 之前错过通知导致永久沉睡 | 严格遵循“持锁改状态 + 持锁唤醒”，配合 `wait_timeout(200ms)` 兜底、工作循环外包 `catch_unwind` 以及线程存活监控 |
| **全局 `lifecycle` 锁跨 PG 事务阻塞全站** | 单一全局 `Mutex<()>` 在集合写事务和投影发布期间全程持有，导致一个大集合的写入/重建阻塞所有其他无关集合 | 替换为**按集合名称粒度的 `RwLock<()>` 围栏**，不同集合完全并发隔离；`AliasStore` 同步改为写锁串行 + `RwLock<Arc<BTreeMap>>` 读路径无阻塞 CoW |
| **`SIGHUP` 阻塞信号循环 & 并发热重载竞态** | 信号处理任务在异步事件循环中同步执行文件读取与词典加载，且与 `/api/admin/reload` 缺少串行互斥锁 | 加专用 `reload_lock` 串行化重载，信号循环改为非阻塞合并触发并下放阻塞池；重载失败原子保留旧配置 |

### 1.4 内存无界与多线程预算放大

- **`FilterCache` 仅按条数不按字节逐出**：最高 4,096 条位图在千万文档规模下每集合最高可占 >5.1 GiB 内存；接入 `max_filter_bytes` 实时字节跟踪，按真 LRU 单条平滑逐出（严禁 `if len >= N { clear() }` 悬崖全清）。
- **`parallel_segments` 预算放大与现建 OS 线程**：原实现给每个段独立下发全额 `max_phrase_positions`（放大 $S$ 倍），单段失败不取消兄弟段，且每请求现建 OS 线程（资源紧张遇 `EAGAIN` 直接 panic）；改为共享 `AtomicUsize` 预算 + `AtomicBool` 跨段取消标志，线程创建失败安全回退串行。
- **Hyper Keep-Alive 空闲超时错配与非优雅停机**：
  - 服务端空闲超时（30s）短于客户端连接池空闲超时（90s），导致周期任务踩进半关闭连接报 EOF → 双向对齐（服务端 120s、客户端 `pool_idle_timeout = 20s`），仅对**幂等只读请求**与**带 `idempotency_key` 的写请求**实施断链重试；
  - 服务停机时必须调用 Hyper `graceful_shutdown()` 并在有界宽限期内排空在途 Keep-Alive 连接，禁止直接 `drop` 连接任务强断请求；
  - `gzip_bytes` 压缩超时的 `io::ErrorKind::TimedOut` 必须显式映射为 `SearchFailure::Deadline`，否则会被外层静默吞掉并返回未压缩的 `200 OK`。

---

## 2. 纵深安全边界、输入炸弹与沙箱踩坑

### 2.1 四类经实证复现的远程 DoS 与侧信道漏洞

1. **递归词法器 2 MiB 栈溢出崩溃（`SIGABRT`）**：`UnicodeFold` 词法器用尾递归跳过组合变音符号，向搜索接口发 40,000 个 `\u{0345}` 直接在工作线程 2 MiB 栈上触发 `fatal runtime error: stack overflow` 杀掉整个进程 → 改写为显式迭代 `loop`。
2. **302 字节 XML 参数实体炸弹与深嵌套尖刺**：旧 XML 解析允许 DTD/ENTITY 扩展，仅 302 字节恶意文档即可绕过 `max_text_bytes` 限制，4,000 层嵌套单次解析耗时 604 ms → 显式拦截 DTD/ENTITY 声明并限制最大嵌套深度 `<= 256`。
3. **FST 模糊扩展复杂度攻击**：无长度限制查询词叠加未带状化 $O(m\cdot n)$ 编辑距离与 `prefix_length = 0` 会触发全段 FST 扫描 → 限制单词长度 $\le 64$ 字符、改用 Ukkonen 带状 DP 并加 4,096 词条扫描上限与 deadline 巡检。
4. **客户端伪造 `traceparent` 触发日志放大**：当 `trace_sample_rate = 0`（已关闭追踪）时，任意请求携带 `traceparent: ...-01` 仍强制触发同步 `eprintln!` 输出 JSON Span，且 `ends_with("-01")` 不符合 W3C 位掩码规范（漏掉 `-03` 等）→ 修正为按 `flags & 0x01` 判定且仅在 `sample_rate > 0` 时生效。

### 2.2 权限间接层、中文脱敏与快照/沙箱陷阱

- **别名间接层 RBAC 越权**：在别名解析前做授权或允许低权限别名指向高权限集合，可实现跨集合越权；必须在 `ddl_lock` 下禁止别名与集合同名/链式嵌套，并严格对**解析后的真实目标集合**执行授权与令牌 `expires_at_ms` 复核。
- **中文文本上的正则 `\b` 脱敏失效**：在 Unicode 正则引擎中汉字属于 `\w`，导致“身份证110101…”、“联系alice@example.com”等紧贴中文的敏感信息不存在 `\b` 边界而被静默放行 → 放弃 `\b`，统一改用显式 ASCII 非字母数字边界断言。
- **只读副本快照路径穿越**：`sync_segment_snapshot` 若仅判断相对路径，清单中的 `./../escaped.txt` 或符号链接即可写穿副本目录 → 逐组件强制校验 `Component::Normal` + `O_NOFOLLOW` + 64 KiB 流式 SHA-256 校验与临时文件原子替换。
- **PDF 沙箱与 `bwrap` 两处隐蔽故障**：
  - `try_wait()` 已回收子进程后仍调 `killpg(child.id())`，存在 PID 复用误杀同机进程组风险 → 仅在未退出分支执行 `terminate`；
  - `setrlimit` 未先 `getrlimit` 截断在低 hard limit 容器下报 `EPERM`；
  - `backup_dir` 位于 `data_dir` 内时 `bwrap` 先 `--remount-ro data_dir` 再屏蔽子目录触发 `EROFS` → 对挂载屏蔽路径做父子去重并跳过 `/tmp`；
  - `restore-postgres` 复用生产配置时若不强制关闭 `snapshot_export_dir` 且 `wait_merges_on_publish = true`，会把历史备份覆盖到线上 HA 快照目录导致只读副本回滚。

---

## 3. 前端控制台、Nginx 反向代理与容器运维踩坑

### 3.1 内置前端控制台的五类真实坑

| 踩坑点 | 根因与危害 | 修复方案 |
| :--- | :--- | :--- |
| **Firefox 样式全丢** | CSP 写了 `style-src 'unsafe-inline'` 漏了 `'self'`，同源 `/style.css` 被浏览器拦截 | 显式写 `style-src 'self' 'unsafe-inline'` |
| **未登录态持续制造 `401` 日志风暴** | 页面未登录时每 2.5s 轮询 `/api/me`；登录遇非 401 错误（如非 ASCII 令牌）未清脏 `accessToken` 引发永久 15s 失败轮询 | 展示登录页即停轮询；校验令牌仅允许可见 ASCII；失败时清空未生效令牌；切后台（`document.hidden`）暂停轮询 |
| **登出残留管理员 DOM & 跨会话竞态** | `reset()` 漏清备份状态/KPI/指标面板 DOM，写操作缺 `authEpoch` 校验，旧会话慢响应会覆盖新会话界面 | 登出/401 全量清零管理员节点与控件锁，所有异步写操作校验 `epoch === authEpoch` + `AbortController` + `reqSeq` |
| **指标键名漂移 & 解析器隐患** | 前端 `OP_LABELS` 4 个键名与后端 `metrics.rs` 漂移；Prometheus 解析未处理可选时间戳/`+Inf`/转义引号；`setInterval` 强杀慢请求 | 建立自动化 1:1 键名对齐校验；用标准正则解析行尾时间戳与转义；改非重叠递归 `setTimeout` |
| **64 位修订号被序列化成字符串** | `parseJSON` 将 $> 2^{53}$ 的 `i64` 转为字符串保精度，后续 `JSON.stringify` 直接发出带引号字符串触发后端 `400` | 涉及 64 位整型的写请求一律经 `BigInt` + 自定义 `encodeJSON` 序列化为原生 JSON 整型 |

### 3.2 部署脚本、Nginx 与容器运行时收口

1. **命令行暴露数据库密文**：`docker compose exec -e PGPASSWORD=...` 与 `run -e SEARCH_ENGINE_DATABASE_URL=...` 会把明文密码写进宿主机 `/proc/<pid>/cmdline` → 改为仅传 `-e PGPASSWORD`（不带 `=value`），由子进程 `env` 字典透传密文；角色创建 SQL 改用 stdin 参数化防引号注入并收敛旋转后的密码。
2. **先创建后 `chmod 0600` 的 TOCTOU 竞态**：用普通 `open("w")` 建凭据文件再 `chmod 0600` 会留下默认 umask `0644` 暴露窗口且断电可能截断 → 统一改为 `tempfile.mkstemp`（原生原子 `0600`）+ `fsync` + `os.replace`。
3. **异步 `SIGHUP` 静默吞掉配置错误**：`standalone.py reload` 仅发 `kill -HUP` 对坏配置也会返回退出码 `0` → 改调同步 `POST /api/admin/reload` 并校验 `HTTP 200` 与 `err_code == 0`，失败非零退出。
4. **Nginx 假 Keep-Alive 与超时过短**：`proxy_pass http://127.0.0.1:1028` 配 `Connection ""` 但未定义 `upstream { keepalive 32; }` 时，Nginx 仍对上游逐请求新建 TCP 短连接；同时 `proxy_read_timeout 35s` 短于大批量写/备份耗时 → 显式定义 `upstream search_engine_origin { server ...; keepalive 32; }`、补齐 HSTS/`X-Forwarded-*`/Gzip 并将读超时调至 `120s`。
5. **容器最小权限与僵尸进程收割**：裸 `ENTRYPOINT` 跑业务进程为 PID 1 无法可靠回收 `pg_dump`/沙箱子进程，且默认携带冗余 Linux Capabilities → 在 `compose.yaml` 为引擎补齐 `init: true`、`cap_drop: [ALL]`、`security_opt: [no-new-privileges:true]` 与 `pids_limit: 256`。

---

## 4. 后续开发避坑 Check-list（并发、安全与运维 8 条铁律）

1. **HTTP 准入坚持 Body-Before-Permit**：先限时限长读完请求体，再抢占业务并发信号量，绝不让慢速网络占用核心计算/控制槽位。
2. **后台线程与文件系统快照严禁隐式共享可变目录**：任何 CoW 硬链接或快照导出前，必须保证后台合并/写线程已停用或已汇合，`Drop` 路径也要收尾。
3. **条件变量与锁域守住两条底线**：永远持锁 `notify` 并配 `wait_timeout`；绝不把跨网络/跨磁盘的重操作锁在全局单一 `Mutex` 里。
4. **任何面向不可信输入的解析器都必须有“深度 + 体积 + 时间 + 迭代”四重上限**：递归改循环、禁 XML 外部/参数实体、限制编辑距离与 FST 扫描步数、不让客户端 Header 绕过服务端采样开关。
5. **所有间接层（别名、代理、重定向）都必须先解析最终目标再鉴权**：绝不在别名字符串上直接做 RBAC 放行，防止同名阴影或链式越权。
6. **缓存容量按字节而非仅按条数设限**：位图与文档缓存必须统计真实内存字节并采用真 LRU 单条平滑逐出，避免 OOM 与悬崖全清。
7. **敏感凭据永不进命令行 `argv`，永不非原子落盘**：脚本间传密走子进程 `env` 或文件描述符，落盘走 `mkstemp(0600) + fsync + replace`，运维重载必须有同步成功回执。
8. **HTTP Keep-Alive 永远成对配置**：服务端空闲超时 > 代理/客户端池空闲超时，停机调用 `graceful_shutdown()`，Nginx 上游复用必须配 `upstream { keepalive }`。
