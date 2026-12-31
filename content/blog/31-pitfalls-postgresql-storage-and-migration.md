+++
date = 2026-12-31T13:20:00+08:00
description = "汇总 PostgreSQL 18 存储治理、触发器写放大、TOAST 宽行读取、连接池与百万级数据迁移过程中的真实故障排查与避坑清单"
draft = false
title = "PostgreSQL 存储、并发写放大与百万级数据迁移避坑录"

[extra]
keywords = "Troubleshooting, Pitfalls, PostgreSQL 18, Transition Tables, TOAST, MVCC, N+1, Migration, Backfill, Connection Pool"
series = "Troubleshooting & Pitfalls"
toc = true
display_published = true
katex = true

[taxonomies]
tags = [
    "Troubleshooting",
    "PostgreSQL",
    "Performance",
    "Search Engine",
    "RAG",
    "Notes",
]
+++

# PostgreSQL 存储、并发写放大与百万级数据迁移避坑录

在从单机原型演进到 723 万文档规模的独立检索引擎（`search-engine-rs`）与百万分块知识平台（`knowledge-platform`）的过程中，数据库与持久化层暴露出大量“千级测试集完全正常、百万级实库立刻现形”的工程问题。

本文把此前分散在[架构演进](@/blog/21-search-engine-evolution-from-prototype-to-pg-tantivy.md)、[百万级向量回填](@/blog/23-million-scale-vector-projection-and-backfill.md)、[生产加固](@/blog/26-hardening-search-and-rag-for-production.md)、[独立服务化](@/blog/29-search-engine-ranking-kernel-standalone-and-observability.md)、[v3 零重算切流](@/blog/30-knowledge-platform-v3-cutover-zero-reembed-and-engine-alignment.md)以及最新一轮 723 万行实库深度审计中的存储与迁移踩坑集中抽离，按**现象 → 根因 → 实测解法 → 避坑铁律**整理为后续开发的速查手册。

---

## 1. 行级计数器触发器的 $O(N^2)$ 热行写放大

这是在两套系统中**重复踩中两次**、杀伤力最强的数据库陷阱。

### 1.1 现象与现网实测证据

1. **检索引擎日常批量写入（723 万行实库）**：在 `pg_stat_user_tables` 巡检中发现，全库仅 1 行的汇总表 `collection_meta` 累计发生 **`2,739,643` 次 `UPDATE`**，仅有 10 行的 `collections` 表堆体积膨胀至 **`20 MB`**。
2. **知识平台 88.2 万篇 `news` 单事务 v3 切流**：执行单事务全量导入 `vector_current` 时，导入卡住超过 5 分钟不见进展，仅 5 行的统计表 `vector_generation_counts` 在事务内膨胀到 **`23 MB`**，预计完成时间超过 **2 小时**。

### 1.2 根因机理

两处都挂载了 `AFTER INSERT OR UPDATE OR DELETE ... FOR EACH ROW` 计数器维护触发器：
- 在批量写入 100 行或单事务灌入 88 万行时，行级触发器会对**同一张汇总表的同一行**连续执行 $N$ 次 `UPDATE`；
- 在单事务内，PostgreSQL 的 MVCC 无法由 `autovacuum` 回收尚未提交的死元组，每次 `UPDATE` 都要沿着不断拉长的元组版本链查找并行级加锁，写放大接近 **100×**，大事务场景下直接退化为 $O(N^2)$。

### 1.3 根治方案

针对“在线高频批写”与“离线单事务大灌入”两种场景分别采用最优解法：

| 场景 | 根治方案 | 实测效果 |
| :--- | :--- | :--- |
| **在线日常批量写入**（`search-engine-rs`） | 使用 PostgreSQL 18 **语句级过渡表触发器**（`REFERENCING NEW TABLE AS new_rows OLD TABLE AS old_rows FOR EACH STATEMENT`），在触发器内先按 `collection` `GROUP BY` 汇总增量，再对 `collection_meta` 与 `collections` 各执行 **1 次** `UPDATE` | 100 文档批次的汇总表更新次数从 100 次降至 **1 次**，ACID 计数器不变式完全等价 |
| **离线单事务全量切流**（`knowledge-platform`） | 在同一个迁移事务内先以 $O(1)$ 写入预汇总计数，执行 `ALTER TABLE ... DISABLE TRIGGER` 后以 5,000 行 `UNNEST` 批灌，提交前立刻 `ENABLE TRIGGER`（PG DDL 事务化保证异常回滚自动恢复） | 88.2 万行切流从 **>2 小时压至 18 秒（>400× 提速）**，统计表保持 `8 KB` |

> **连带避坑细节**：在最小权限三角色架构（`migration` / `application` / `backup`）下，新增语句级触发器函数后，必须同步在角色收敛脚本（如 `postgresql-roles.sql`）中按 `to_regprocedure(...) IS NOT NULL` 保留 `GRANT EXECUTE TO search_application`；否则后续重跑初始化或权限收敛脚本会把新触发器函数的执行权收回，导致业务写入直接报权限不足。

---

## 2. TOAST 宽行误读、N+1 查询与 `fetch_all` 内存炸弹

### 2.1 批量写入纯 `Put`/`Delete` 误拖大字段 `source_json`

- **现象**：在 723 万行实库中对 `write_collection_batch` 的前置查重 SQL 做 `EXPLAIN (ANALYZE, BUFFERS)`，发现单批仅做存在性与版本号校验，却带回了整列 `source_json`（TOAST 存储）。
- **实测对比**：
  - 带 `source_json`：`width = 1012 B`，延迟 **`5.12 ms`**；
  - 去除 `source_json`：`width = 86 B`，延迟 **`2.15 ms`**（行宽缩小 **11.8×**，延迟下降超过一半）。
- **根治**：将前置元数据查询收敛为纯行内标量（`id, version, deleted, storage_bytes`），仅当批次中真正包含局部更新 `Patch` 操作时，再按 `patch_ids` 单独二次补水 `source_json`（带字节上限保护），并把大 JSON 合并与分词下放到 Tokio `spawn_blocking` 阻塞池，避免阻塞数据库异步运行时。

### 2.2 `mget` 先 `fetch_all` 再控预算的内存风险

- **现象**：批量主键读取接口 `documents:mget`（单次最多 200 个 ID）使用 `sqlx::query(...).fetch_all()` 将整批记录一次性读入内存后，再循环检查 4 MiB 响应体积预算，并在 DB 异步运行时同步执行 `serde_json::from_str`。
- **隐患**：若单文档接近最大体积，200 条记录全部读完再丢弃会在堆上瞬时拉出数百 MB 乃至 GB 级尖刺，同时阻塞异步 I/O 线程。
- **根治**：在独立读连接上改为流式 `.fetch()` 边读边累加响应字节预算，超预算立即 `drop(stream)` 终止拉取；仅保留原始字节直到释放 DB 连接后再在阻塞池完成 JSON 解码。

### 2.3 隐蔽的循环 N+1 查询

两处真实 N+1 案例：
1. **`collection_list` 元数据列表**：`limit = 100` 时先查 100 个集合名，再循环 100 次逐个查集合详情，占用稀缺的 `control` 并发槽；合并为单条 `WHERE name > $1 AND ($2 OR name = ANY($3)) ORDER BY name LIMIT $4` 后，10 集合现网实测仅 **`2.6 ms`**。
2. **向量回填逐条查权威头**：早期回填每处理 1 篇文档发 1 次 HTTP `GET` 查版本头，叠加任务库 `synchronous = FULL` 和首版本多余删旧点请求，直接把端到端回填吞吐腰斩；改为批量 `mget` + 首版本跳过旧点清理 + 状态库 WAL `synchronous = NORMAL` 后吞吐直接翻倍。

---

## 3. 缺失索引、冷启动长事务与强校验和下的在线迁移

### 3.1 写锁内的全表扫描与冷启动长事务

- **缺失覆盖索引**：在独占写事务的清理/增量路径中，`documents(seen_run)`、`query_changes(revision)` 与 `collection_changes(collection, revision)` 缺少对应索引，退化为全表扫描。补齐 `CREATE INDEX CONCURRENTLY` 后，`documents(seen_run)` 在实库 `EXPLAIN (ANALYZE, BUFFERS)` 中直接命中 **`Index Only Scan`（`0.026 ms`）**。
- **冷启动长事务阻塞 `VACUUM`**：服务冷启动校验本地 Tantivy 投影目录期间，原本在同一个 PG `REPEATABLE READ` 事务内同步执行磁盘 `self.load()`，导致数据库长事务挂起、阻碍 `autovacuum` 推进并触发事务超时。将磁盘索引加载移出 PG 事务，并在导出/备份/恢复会话中显式配置 `SET LOCAL statement_timeout` 与 `idle_in_transaction_session_timeout` 后彻底消除。
- **不可变 `schema_checksum` 约束下的无感在线优化**：当引擎启动强校验 `001_initial.sql` 的 SHA-256 哈希时，直接修改初始化 SQL 会破坏既有生产库与所有历史备份的启动兼容性。正确做法是保持 `001_initial.sql` 字节不动，将增量索引与语句级触发器收敛为独立的、幂等可逆的在线迁移脚本（`deploy/postgresql-optimize-v1.sql`），用 `CREATE INDEX CONCURRENTLY` 在线建索引，既零停机又完全保留旧备份可读性。

### 3.2 忽略可空列三值逻辑与连接池隐蔽故障

- **SQL 三值逻辑 `UnexpectedNullError`**：`file_snapshot` 对可空列 `pending_revision`/`pending_run` 做 `AND` 判等并解码为非 `Option<bool>`，任一列为 `NULL` 即抛解码错误；必须显式包裹 `COALESCE(..., false)`。
- **事务中止态 `25P02` 污染会话**：`Context::run_stage` 捕获 `sqlx::Error` 后未使读事务句柄失效，导致复用同一连接执行后续 SQL 时持续报 PostgreSQL `25P02 (current transaction is aborted)`。捕获 SQL 错误必须立即失效并丢弃脏事务。
- **只读连接池治理与写锁探活误杀**：跨网段或长空闲下缺少 `min_connections`、`idle_timeout`、`max_lifetime` 与 `test_before_acquire(true)` 会踩中静默断链；写锁所有权监控误将单次瞬态断链直接判为“丢失锁”而自杀，补齐写探活与新连接复核后消除误杀。
- **SQLx 连接串与 TLS 绕过细节**：
  - 容器内 Unix Socket URL 若写成 `postgresql://user:pw@/db?host=/var/run/postgresql`（缺 host 占位），会触发 SQLx URL 解析失败，须显式写 `@localhost/db?host=/var/run/postgresql&port=5432`；
  - `sqlx` 的 `get_host()` 保留 IPv6 方括号 `"[::1]"`，既导致回环 IPv6 误触发 `verify-full`，又让传给 `pg_dump` 的 `PGHOST` 解析失败；同时需要拦截 `host=/sock&hostaddr=<remote>` 绕过本地 TLS 强制校验的组合。

---

## 4. 百万级离线扫描、任务队列与文件系统踩坑

这部分经验集中沉淀自百万级向量回填与 v3 零重算切流：

| 问题现象 | 根因 | 根治与避坑思路 |
| :--- | :--- | :--- |
| **全量扫描 60 秒即报 `410 CursorExpired`** | 在线搜索游标采用绝对 TTL（默认 60s）以防拖住旧代际回收，不可能撑过数小时离线遍历 | **绝不把离线全量枚举绑在在线短游标上**；改用离线只读快照清单、无状态 `search_after` 令牌，或基于权威库导出 ID 清单做确定性分片 `--shard INDEX/TOTAL` + 批量 `mget` |
| **心跳续租与业务提交共享本地队列死锁** | 定时心跳续租与业务提交争抢同一条单连接公平队列，队列满时互相等待连超时计时器都被饿死 | 租约心跳与业务写通道**物理隔离**；一旦检测到 Fencing Token 失效立刻中止在途尝试 |
| **嵌入式状态库阻塞水平扩容与跨存储断层** | 应用层残留本地 SQLite 承接队列与账本，既靠单文件写锁锁死多副本部署，又在 PITR 时与 PG/向量库割裂 | 权威数据、Outbox、导入队列与投影账本统一收口至同一 PostgreSQL，用 `FOR UPDATE SKIP LOCKED` 实现无状态多副本消费，并在 CI 检查依赖树与二进制符号表防止回流 |
| **跨文件系统 `/tmp` 导致原子替换退化** | 临时快照文件落在 `/tmp`，与数据目录分处不同挂载点，导致 `rename()` 报 `EXDEV` 或退化为慢拷贝 | 所有影子索引与临时快照一律落在**目标数据目录同级隐藏暂存区**，确保原子 `rename` 与统一空间配额 |
| **百万级队列领取退化为全表扫描** | 队列领取 SQL 缺少 `(state, available_at, priority)` 复合覆盖索引 | 任何状态机轮询表在建表期即核对 `WHERE + ORDER BY` 覆盖索引并用 `EXPLAIN ANALYZE` 实测 |

---

## 5. 后续开发避坑 Check-list（存储与迁移 8 条铁律）

1. **批量写表严禁挂 `FOR EACH ROW` 跨表汇总触发器**：日常写一律改用 `FOR EACH STATEMENT` 过渡表触发器；单事务十万级以上离线大灌入采用事务内预汇总 + 临时禁用/恢复触发器。
2. **元数据/探针/查重 SQL 严禁触碰 TOAST 大字段**：列表、版本比对与聚合只读行内标量列，大 JSON/正文仅在真正需要合并或返回的分支按需补水。
3. **批量读接口一律流式控预算**：严禁先 `fetch_all` 全量入内存再判响应体积，大对象编解码一律下放阻塞线程池，不占据异步 I/O 运行时。
4. **不在数据库事务内做慢磁盘或远程 I/O**：磁盘索引加载、哈希校验、远端 RPC 必须移出长事务，所有只读导出与后台任务显式设置 `SET LOCAL statement_timeout` 与 `idle_in_transaction_session_timeout`。
5. **离线扫描与在线分页解耦**：在线强一致游标只服务短周期交互翻页，离线回填/迁移一律走无状态 `search_after` 或权威 ID 分片批量读取。
6. **变更触发器或新函数必须联动权限脚本**：任何最小权限角色体系中，新增数据库函数都要同步更新角色收敛脚本的 `GRANT EXECUTE`，避免重跑初始化后线上静默失权。
7. **临时文件与目标目录同卷**：需要崩溃安全原子替换的文件（索引清单、快照、凭据）必须落盘于同挂载点、先 `fsync` 文件再 `rename` 并 `fsync` 父目录。
8. **每次 SQL 改动交付前实测 `EXPLAIN (ANALYZE, BUFFERS)`**：不在小样本测试库凭直觉判断索引生效，必须核对真实执行计划、返回行宽与缓冲区命中。
