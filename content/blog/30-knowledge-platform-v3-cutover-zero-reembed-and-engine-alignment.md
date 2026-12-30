+++
date = 2026-12-31T01:55:00+08:00
description = "记录知识平台从 RAG 能力补齐、89 万文档零重算 Schema v3 平滑切流，到对齐 search-engine-rs 最新检索内核与双路文档折叠的完整工程实践与实测数据"
draft = false
title = "知识平台 v3 零重算全量切流、RAG 能力补齐与检索引擎内核对齐实践"

[extra]
keywords = "RAG, Knowledge Platform, Schema v3, Zero-Re-Embed, Qdrant, PostgreSQL, SSE Streaming, CRAG, BM25F, Collapse, Facets, Search After, RFC"
series = "Search & RAG Engineering"
toc = true
display_published = true
katex = true

[taxonomies]
tags = [
    "RAG",
    "Search Engine",
    "Architecture",
    "PostgreSQL",
    "Performance",
    "System Design",
    "Notes",
]
+++

# 知识平台 v3 零重算全量切流、RAG 能力补齐与检索引擎内核对齐实践

在[《实时 CDC 数据接入与检索质量优化》](@/blog/27-realtime-cdc-ingestion-and-retrieval-quality-optimization.md)与[《通用 BM25 检索引擎的内核升级、独立服务化与可观测性实践》](@/blog/29-search-engine-ranking-kernel-standalone-and-observability.md)之后，底层的独立共享 `search-engine-rs` 已经具备了 Block-Max WAND、ACL 先验 IDF 隔离、文档折叠（`collapse`）、分面聚合（`facets`）、邻近度重排（`proximity_boost`）、5 种分析器以及无状态 `search_after` 分页等生产级原语。

与此同时，上层的知识平台（`knowledge-platform`）仍面临三组现实挑战：

1. **RAG 核心能力仍有最后几块关键拼图**：真 Token 级 SSE 流式问答、低分检索自修复（CRAG）、Small-to-Big 父章节扩展、富文档多格式解析、元数据局部更新免重算向量，以及自动化忠实度评测飞轮。
2. **全量语料仍停留在 `schema_version = 2`**：5 个线上语料合计近 **89.2 万篇文档、93.4 万向量分块**，在 CPU 推理环境下如果走“重建集合 + 全量重新向量化（Re-Embedding）”，仅 `news` 一个语料就需要数十小时；必须设计出一套**零重算、可断点续跑、单事务原子切流且随时可秒级回滚**的跨代际迁移引擎。
3. **上层检索编排与底层 `search-engine-rs` 新内核尚未完全对齐**：从一条真实的 `cn_themes` 查询（`"量子科技"`）中，我们顺藤摸瓜发现了同文档尾片反超首段定义片、列表项句中硬截断、单文档多块挤占召回预算，以及大语料结构化 `count` 撞预算截断成 `partial` 等真实体验缺陷。

本文完整记录这一轮从 RAG 能力补齐、89 万文档 `v2 → v3` 零重算切流到引擎内核对齐的工程实现、踩坑实录与端到端验收数据。

---

## 1. RAG 核心能力补齐：长文档、真流式、CRAG 与零重算更新

这一轮优先补齐了面向实际业务调用（含 `dx-v2` 新闻增强与交互问答）的高杠杆能力，均保持零外部仓库侵入与零 SQLite 生产依赖：

### 1.1 `DocumentIr` 持久化、Small-to-Big 与富文档入库

- **单文档上限与可插拔富文档解析**：将单篇文档文本上限从 `128 KiB` / `192` 分块提升至 **`768 KiB` / `248` 分块**；新增插件化 `ParserRegistry`（支持 Markdown、HTML、CSV/TSV 及纯 Rust `flate2` `FlateDecode` PDF 文本流提取）与 `POST /v1/corpora/{corpus}/documents/{id}/rich` 入口，统一规范化为不可变 `DocumentIr`（`doc-ir-v1`）后进入标准乐观锁入库流程。
- **Small-to-Big `parent_section` 上下文扩展**：新增 `context_mode = "parent_section"`，命中分块后从持久化 `DocumentIr`（或实时确定性解析）向上扩展至所属完整逻辑章节（预算 `2400` 字符并在裁剪边缘自动吸附至换行或词边界），既保持检索阶段的细粒度精准匹配，又为生成阶段提供完整上下文。
- **`PATCH /metadata` 局部更新与 `embed_text_sha256` 零重算快路径**：新增 `PATCH /v1/corpora/{corpus}/documents/{id}/metadata` 端点；同时在 Qdrant 点载荷中持久化 `embed_text_sha256 = sha256(space.document_text(chunk))`。当业务仅更新标签、来源或 ACL 导致版本递增时，投影器先批量读取旧版本已存向量并比对 `embed_text_sha256`，命中即直接复用原向量重签新版本 UUIDv8，**零 TEI 编码调用**（通过指标 `kp_vector_zero_reembed_chunks_total` 观测）。

### 1.2 真 Token 级 SSE 流式问答与有界 CRAG 自修复

- **三阶段真 Token 级 SSE（`/v2/corpora/{corpus}/answers:stream`）**：此前流式接口采用“全量生成完毕后再按 48 字切片下发”的缓冲模式，首字延迟高。本轮接入上游 Anthropic 协议 `stream: true`，实现增量 JSON 字符串状态机实时抽取 `"answer"` 字段解码文本并逐 Token 推送 `event: delta`（附 `X-Accel-Buffering: no` 禁用反向代理缓冲）；若完整 JSON 校验未通过引用/方面规则触发 1 次有界修复，则先发 `event: reset` 清空草稿再流式推送修复结果；交付前强制执行权威修订复核并发送 `event: validation (verified: true)` 与 `event: done`。
- **有界 CRAG 低分自修复**：请求可选开启 `crag.enabled = true`，当初检命中数不足或 Top-1 重排分低于门槛时，最多执行 **1 次**有界改写重试（优先 LLM 精简改写，异常自动回退确定性规则精简，并同步放宽窄时间窗），严格通过 **Keep-Better 守卫**——仅当重试结果严格更优时才替换返回。线上对冗长口语查询实测，Top-1 重排分从 **`0.410`** 跃升至 **`4.540`**（`improved: true`）。
- **多层缓存与评测飞轮**：为跨语料联邦检索（`POST /v2/search:federated`）补齐基于参与语料 `(published_revision, active_generation)` 的真 LRU + SingleFlight + 瞬态快照冲突重试；为 `TeiEmbedder` 补齐 Query 向量 TTL-LRU + SingleFlight；新增 `scripts/eval-flywheel.mjs` 接入 `scripts/ci-quality-gate.sh`，将离线忠实度裁判与基线回归拦截纳入 CI 自动化门禁。

---

## 2. 89 万文档 `v2 → v3` 零重算全量切流（RFC-0009 实战）

升级 `schema_version = 3` 可解锁服务端 BM25 Pre-filter ACL（`sys_tenant_id` / `sys_acl_principals`）、租户隔离词频统计以及声明式类型化 `attributes` 与完整 `semantic_schema` 算子。为了做到**不花几十小时 CPU 重算向量、不中断上游新闻采集、随时可秒级回滚**，我们设计并落地了 `migrate-schema-v3` 迁移引擎（完整协议已沉淀为独立规范 `RFC-0009`）。

### 2.1 零重算迁移流水线设计

核心原则为 **Freeze & Backup → Dry-Run → Idempotent Migrate + Zero-Re-Embed Transfer → 100% Parity Verify → Single-Transaction PG Cutover → Switch**：

1. **源集合严格只读**：旧 `v2` 全文集合与旧 `v2` Qdrant 集合全程只读不改一字；切流前先落盘 `platform.toml.v2.bak` 与 `platform-db` 全量 `pg_dump --clean --if-exists`（`457 MB`）。停服冻结写入期间，独立上游 `news-feed-service` 持续在 `news_feed` Outbox 中持久缓冲新快讯。
2. **高吞吐批量读取与跨页原子打包**：并行调用 `source.versions`（`mget`）与 `target.heads`（`mget`），在阻塞线程池批量分词切块，并跨页累积待提交变更打包为 `<= 450` ops / `<= 3 MiB` 的原子 `documents:batch`（携带确定性 `idempotency_key`，整批异常自动降级逐文档提交）。
3. **4 路并发跨集合 Qdrant 零重算搬运**：当新旧代次共享完全相同的 `EmbeddingSpace` 时，通过 `Semaphore(4) + JoinSet` 从旧 `v2` Qdrant 集合按 `document_id` 批量 Scroll（512 点/页）读取既有 384 维浮点向量，按块序号精确对齐后重签新代次 UUIDv8、`ChunkReference`、`embed_text_sha256` 与 ACL 载荷，按 64 点/批强同步写入新 `v3` Qdrant 集合；仅对缺失块回退 TEI 编码。

### 2.2 百万级真实迁移中踩出的 3 个硬核工程坑

| 现场遇到的问题 | 根因定位 | 工程解法与实测收益 |
| :--- | :--- | :--- |
| **1. `news` 迁移跑满 60 秒即报 `410 CursorExpired`** | `search-engine-rs` 有状态分页游标的 `cursor_ttl_secs = 60s` 是自创建起的**绝对 TTL** 而非滑动续期；88 万篇文档绝不可能在 60 秒内扫完 | 从 `platform-db` 的 `vector_current` 导出 882,845 条活跃 ID 清单，新增 `--document-ids-file` + 确定性 `--shard INDEX/TOTAL` 无游标分片批量 `mget` 模式；双分片实测 **~511 docs/s**，约 27 分钟全量搬完 |
| **2. 持续高负载 2 分钟后偶发 `search service is unavailable`** | `Http::call` 此前仅对 `GET/HEAD` 自动重试陈旧 Keep-Alive 连接 EOF；高并发下 `POST /documents:mget` 与 `POST /points/scroll` 恰好撞上服务端空闲断链且未重试 | 严格区分幂等只读 `POST`（`/documents:mget`、`/search`、`/points/scroll`、`/points/query`）与非幂等写：为幂等只读 `POST` 增加首跳零退避即刻重连 + 指数退避重试，为带 `idempotency_key` 的 `/documents:batch` 增加 4 次退避重试；实测自动平滑渡过多次 `503` 与 socket EOF，最终 **0 失败** |
| **3. 88.2 万篇 `news` 单事务 PG 切流卡住超过 5 分钟** | `vector_current` 上挂载了 `AFTER INSERT FOR EACH ROW` 触发器 `vector_current_counts_sync_trg`；单事务批量插入 88.2 万行时，触发器对 `vector_generation_counts` 的**同一行**执行 88.2 万次 `UPDATE`，未提交死元组无法回收，5 行表胀到 **`23 MB`**，退化为 $O(N^2)$（预估耗时 **>2 小时**） | 改为在单事务内先以 $O(1)$ 写入预汇总的 `vector_generation_counts`，事务内 `ALTER TABLE vector_current DISABLE TRIGGER vector_current_counts_sync_trg`，5,000 行 `UNNEST` 批量导入后立即 `ENABLE TRIGGER` 再提交（PG DDL 事务化保证回滚自动还原）；`news` 切流从 **>2 小时压到 18 秒（>400x 提速）**，`vector_generation_counts` 保持 `8 KB` |

### 2.3 全部 5 语料全量 v3 切流实测成绩单

| 语料 | 旧 v2 集合 → 新 v3 集合 | 激活代际 & 配方 | 迁移并校验文档数 | 零重算复用向量数 | TEI 回退数 | 失败 / 错配 |
| :--- | :--- | :--- | ---: | ---: | ---: | :---: |
| `default` | `knowledge_local` → `knowledge_local_v3` | `e5-v3` (`chunks-v1`) | `2` | `15` | `0` | `0 / 0` |
| `cn_themes` | `knowledge_cn_themes` → `knowledge_cn_themes_v3` | `e5-v3` (`chunks-v3-ir`) | `391` | `1,011` *(后原地重切为 `1,039`)* | `0` | `0 / 0` |
| `opengl` | `knowledge_opengl` → `knowledge_opengl_v3` | `e5-md-v3` (`chunks-v2-md`) | `1,607` | `9,412` | `0` | `0 / 0` |
| `cn_theme_members` | `knowledge_cn_theme_members` → `knowledge_cn_theme_members_v3` | `e5-v3` (`chunks-v1`) | `7,055` | `7,055` | `0` | `0 / 0` |
| `news` | `knowledge_news` → `knowledge_news_v3` | `e5-v3` (`chunks-v1`) | **`882,845`** | **`916,355`** | **`0`** | **`0 / 0`** |

服务切至 v3 重启后，6 秒内即通过 `/health/ready`；`news_sync` CDC 自动从 `after_seq=13923 → 13941` 追平停服期间积压的 18 条新快讯并完成向量投影，Qdrant `v3_news` 迅速收敛至 `green`（`916,369` 点 100% HNSW 索引完成），全部旧 v2 集合与备份完整保留。

---

## 3. 由一条真实查询引发的引擎内核对齐与精调

全量切流完成后，在检查 `POST /v2/corpora/cn_themes/search`（查询 `"量子科技"`、`profile = "hybrid-v2"`、`limit = 5`）时，观察到一个非常有意思的现象：

1. **前 3 条全是同一篇概念文档 `cls80073 (量子科技)` 的 3 个分块**；
2. **排第 1 的是长度最短、开头被截断的尾片 `:2`**（`"通信产品及相关信息技术服务..."`，335 字），而包含概念定义与别名（`"量子计算、量子通信、量子芯片"`）的首片 `:0`（495 字）反而排在第 3；
3. 第 4、5 条混入了与量子毫无关系、仅靠“科技”二字沾边的 `英伟达概念`（重排分 `-3.08`）与 `金融科技`（重排分 `-3.09`）。

### 3.1 根因分析与“零包袱”架构取舍

深入比对 `knowledge-platform` 与独立 `search-engine-rs` 最新内核能力后，我们把问题拆成了四个正交层次，避免任何破坏性的 Schema 污染：

- **是否同文档出 3 条符合预期？** 是的：检索粒度为 chunk，且全库真正相关的只有 `cls80073` 这一篇（Rerank `+7.54 / +6.92 / +6.70` vs 第 4 名 `-3.08` 断崖跌超 10 个 logit）。在 RAG 给 LLM 喂证据时，召回全部 3 块才能覆盖完整成分股；若需要“按板块去重展示”，调用方传 `"diversify_context": true` 即可。
- **如何根治尾片 `:2` 反超首片 `:0` 而不留包袱？** 我们对比了“通过 `schema:extend` 给引擎追加 `is_lead` 字段做 `field_boost`”与“平台融合选优层 3% 平手区首片优先”两个方案：前者会在 5 个存量集合留下永久不可删字段且导致 88 万旧文档新旧字段不对称，还可能在长文档里把泛泛引言顶到正文答案前面；最终选择**零包袱方案**：在 `dedup.rs` 中对同文档落在最高分 **3% 平手带**（$\text{score} \ge 0.97 \cdot \text{top}$）内的分块，按 `start_byte` 升序就地重排回原槽位——不改跨文档顺序、不伤长文档正文强匹配、零 Schema 负担。
- **如何把双路文档折叠下推到引擎，防止长文档挤爆 20 槽召回池？** 对接 `search-engine-rs` 原生 `collapse: { field: "document_id", max_per_group }` 与 Qdrant `v1.20.3` 原生 `/points/query/groups`。当 `diversify_context = true` 时双路默认下推 `max_per_group = 3`：既把 15+ 块长文档的召回占坑压低 80%，又让 2~3 块概念卡的首片 `:0` 完整进入 3% 平手区优选。
- **为什么 `cn_themes` 保留 `operator = "any"` 而不是全局硬切 `operator = "all"`？** 我们在 `Bm25Policy` 中完整透传了 `operator`、`common_terms_cutoff`、`minimum_should_match`、`ignore_punctuation_terms`、`proximity_boost`、`synonyms`、`fuzzy`、`prefix`；但同时注意到下游 `dx-v2-news-enricher` 会向 `cn_themes` 发送 15 字以上的长新闻标题——若全局设为 `operator = "all"` 会要求长标题中全部低频词同时出现而导致 BM25 零召回。因此对 `cn_themes` 采用 **`chunks-v3-ir` 列表项边界切块 + `operator = "any"` + `proximity_boost` + `ignore_punctuation_terms` + `rerank.min_score = -1.0`**，既彻底清除 `-3.08` 噪音和句中腰斩，又 100% 保护长新闻句召回。

### 3.2 对齐 `search-engine-rs` 底座演进能力与实测抓出的 2 个隐藏 Bug

本轮同步补齐了其余 3 项底座对齐能力：
1. **放开 5 种分词器语言白名单**：从硬编码 `chinese | english` 扩展为对齐线上已启用的 `chinese | chinese_search | english | code | unicode_fold`；
2. **无状态 `search_after` 分页**：`list_heads` 与 `enumerate_bound` 优先使用 `sa:<next_search_after>` 无状态令牌翻页（兼容旧游标），彻底告别 60s 游标 TTL；
3. **`PlanOperation::Count` 引擎级精确计数下推**：`<= 100` 篇单次 `facets(terms: document_id)` + 单次 `heads()` 验活返回精确数；`> 100` 篇采用 `collapse(document_id, 1) + sort(_id asc) + return_fields: ["document_id"] + search_after`（零正文传输）+ 批量 `heads()` 验活，在百毫秒级产出上千篇精确去重计数。

而在最后一步**现网实测**时，坚持“不凭单测过关就收工”的纪律直接抓出了 2 个真实生产 Bug：
- **装饰器漏转发默认 Trait 方法**：单测里直接测 `Bm25Provider` 一切正常，但线上 `Platform.store` 外包了一层写日志装饰器 `TrackedSearch`；新增的 `count_bound`、`default_bm25`、`search_bound_with_options` 都有默认实现，编译零报错却在生产路径被默认方法悄悄吞掉。补齐转发后立刻生效。
- **Facet 线协议字段名偏差**：`search-engine-rs` 的 terms facet bucket 键名为 `key`（`{"key":"...","count":14}`）而非 `value`，在真实联调 `/v2/corpora/news/queries` 时第一时间触发 `502` 暴露并立刻修正且补齐线协议回归单测。

---

## 4. 全链路端到端实测基线汇总（CPU 单机现网实测）

全部改动通过严格 `clippy -D warnings`、182 项单元测试、全部集成测试、零 SQLite 依赖检查、离线裁判与飞轮自检后，在现网 5 个 v3 语料上测得最终基线如下：

| 验证场景 / 接口 | 改造前 | 改造后（冷 / 热延迟） | 压缩体积（gzip / 原文） | 实测验收结果 |
| :--- | :--- | :---: | :---: | :--- |
| `cn_themes` `量子科技`（`hybrid-v2`, `diversify=false`） | `#1` 为被截断尾片 `:2`，`:0` 排 `#3` | `166.3 ms` / **`3.7 ms`** | `7.0 KB / 21.8 KB` (`-68%`) | **`#1` 为首片 `:0`**，`:1`/`:2` 均整行起于 `- 公司名`，零断句 |
| `cn_themes` `量子科技`（`hybrid-v2`, `diversify=true`） | `cls80073` 保留截断尾片 `:2` | `64.6 ms` / **`5.0 ms`** | `8.6 KB / 21.9 KB` (`-61%`) | BM25 `collapse` + Qdrant `query/groups` 双路折叠，**`#1` 为首片 `:0`** + 4 个不同板块 |
| `cn_themes` `量子科技`（`hybrid-rerank-v2`, `min_score=-1.0`） | 混入 `-3.08` 无关板块 | `2,227.2 ms` / **`4.1 ms`** | `3.9 KB / 13.5 KB` (`-71%`) | 无关噪音 **100% 清除**，仅返回 `cls80073` 3 块高相关分片 |
| 长新闻句安全回归（`dx-v2-news-enricher`） | — | `2,195.2 ms` | — | `"中科院发布新一代超导量子计算机原型机并推动商业化落地"` → `#1 超导 (+1.64)`、`#2 量子科技 (+1.28)` |
| `news` 混合重排检索（88.2 万篇） | v2 无法做原生扩展过滤 | `1,759.5 ms` / **`4.3 ms`** | `4.4 KB / 10.9 KB` (`-59%`) | `published_at >= 2026-12-30` 原生范围过滤 3/3 精确命中 |
| `opengl` Small-to-Big `parent_section` | 仅对称字符窗口 | `1,477.9 ms` / **`4.0 ms`** | `2.8 KB / 9.0 KB` (`-69%`) | 命中分块 `582 → 882` 字符完整逻辑章节扩展 |
| 联邦多语料检索（3 语料并发） | 无缓存 | `2,616.8 ms` / **`4.3 ms`** | `4.2 KB / 11.2 KB` (`-63%`) | 快照 LRU + SingleFlight 命中 |
| 真 Token 级 SSE 流式问答（`opengl`） | 全量缓冲后伪流式 | **`1,836.5 ms`** | SSE (`X-Accel-Buffering: no`) | 渐进推送 `86` 个 delta，`validation.verified = true` |
| `news` 结构化计数（`published_at >= 2026-12-30`） | `partial / at_least / 200`（撞预算） | **`405.2 ms`** | — | `outcome = complete`、**`relation = exact`**、精确 **`491`** 篇（`pages = 6`） |
| `default` 小范围结构化计数（`<= 100` 篇） | 逐页扫 chunk payload | **`6.5 ms`** | — | 单次 `facets` 快路径（`pages = 1`），`relation = exact` |
| 88.2 万篇 `news` 单事务 PG 切流 | 按行触发器膨胀预计 >2 小时 | **`18 s`** | `vector_generation_counts` 保持 `8 KB` | `>400x` 提速，触发器状态 `O` 自动恢复，5 语料 HNSW 全部 `healthy` |

---

## 5. 规范沉淀与收尾

随着这一大轮架构与协议升级落地，`knowledge-platform/docs/` 已同步完成全量文档刷新：
- 新建语言无关、完全自洽的 **`RFC-0009`（可逆跨代际 Schema 迁移、零重算跨集合向量搬运与单事务原子切流协议）**；
- 同步更新 `RFC-0001`–`RFC-0008`、顶层 `architecture.md`、`deployment-architecture-spec.md` 与两份运维/压测 Runbook，确保线上真实运行态、代码契约、OpenAPI 3.1 与标准规范完全一一对应。

回顾整轮改造，最有价值的三条经验并非某个算法名词，而是非常朴素的工程纪律：**同编码空间搬运绝不重算、大事务批量写绝不踩单行触发器 $O(N^2)$ 陷阱、以及每一条新路径都必须穿过真实生产封装层做端到端实测验收**。
