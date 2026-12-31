+++
date = 2026-12-31T13:25:00+08:00
description = "汇总 BM25/BM25F 词法检索、Block-Max WAND 剪枝数值精度、分页不变式冲突、中文分词与 RAG 混合召回精排中的真实踩坑与避坑清单"
draft = false
title = "全文检索、Block-Max WAND 与 RAG 召回排序避坑录"

[extra]
keywords = "Troubleshooting, Pitfalls, BM25F, Block-Max WAND, Tantivy, Pagination, Facets, RAG, Rerank, HNSW, Temporal Search"
series = "Troubleshooting & Pitfalls"
toc = true
display_published = true
katex = true

[taxonomies]
tags = [
    "Troubleshooting",
    "Search Engine",
    "RAG",
    "Performance",
    "Benchmark",
    "Notes",
]
+++

# 全文检索、Block-Max WAND 与 RAG 召回排序避坑录

检索引擎与 RAG 排序链路上的 Bug 有一个共同特点：**系统全程返回 `HTTP 200`，日志没有任何报错，但召回率悄悄滑坡、翻页静默丢数据、或者核心优化根本是死代码**。这类问题单靠肉眼读代码极难察觉，往往要靠对抗复现、逐位对照（bit-for-bit oracle）和盲测 Holdout 集才能抓出来。

本文系统收拢了[引擎演进](@/blog/21-search-engine-evolution-from-prototype-to-pg-tantivy.md)、[语义规划与时效检索](@/blog/24-semantic-planning-temporal-retrieval-and-citation.md)、[生产加固](@/blog/26-hardening-search-and-rag-for-production.md)、[检索质量实战优化](@/blog/27-realtime-cdc-ingestion-and-retrieval-quality-optimization.md)、[v3 引擎对齐](@/blog/30-knowledge-platform-v3-cutover-zero-reembed-and-engine-alignment.md)以及最新一轮 `search-engine-rs` 深度审计中坐实的检索与排序深坑。

---

## 1. Block-Max WAND 与 BM25F 的隐蔽数值与分支陷阱

### 1.1 `f32` 上界累加吸收 ULP，破坏 WAND 剪枝单调性

- **现象**：多词查询开启 Block-Max WAND 时，极端权重组合下块级上界之和可能**略低于**真实精确得分（实测 `100.0_f32 + 0.00007_f32` 在 `f32` 下产生吸收误差），导致本该进入 Top-K 的文档被提前剪掉。
- **根因**：`f32` 仅有 24 位有效尾数，多个大权与小权词项上界反复以 `f32` 相加时，小项被舍入吞噬；此外 `TunedBm25` 在 WAND 路径与穷举路径的乘法结合序不同（`(idf * tf_part) * boost` vs `idf * (tf_part * boost)`），会引入 1-ULP 偏差并在紧并列时翻序。
- **解法**：
  1. WAND 上界累加全程使用 **`f64`**，并在比较堆门槛时使用安全下界退让；
  2. 统一 WAND 路径与穷举路径的浮点乘法结合序，通过“穷举 vs WAND Top-K 逐位一致”回归测试锁定；
  3. 叠加时间衰减（`recency_decay`）时严格约束衰减因子落在 $(0, 1]$，确保 $\text{BM25}(d)\cdot\text{decay}(t_d) \le \text{BM25}_{\text{block\_max}}$，绝不引入 $>1$ 的无界放大系数破坏上界不变性。

### 1.2 单字块跳越沦为死代码 & `track_total_hits` 隐式绕过剪枝

- **死代码陷阱**：在 WAND 调度分支中，原本先判断 `min_should_match == scorers.len()`（合取 Fast Path 1），再判断 `scorers.len() == 1`（单字 128-doc 块跳越 Fast Path 2）。然而当 `scorers.len() == 1` 且 `min_should_match == 1` 时恒满足前者，导致精心编写的单字块跳越**从未被执行**（复现 600 文档单字查询：`evaluated_docs = 600, wand_skips = 0`）！调换分支顺序并预计算索引数组（消除每文档堆分配与排序）后，单字块跳越立刻生效。
- **总命中统计绕过剪枝**：开启 `track_total_hits = true` 会迫使引擎扫完整个倒排链以精确计数，完全绕过 Block-Max WAND；RAG 召回仅需 Top-K，默认传 `track_total_hits = false` 可直接在数百万文档上获得 **2× 以上**加速。

### 1.3 朴素多字段加权导致的“跨字段 IDF 重复计分”

- **现象**：在早期用 `BooleanQuery(Should)` 线性叠加 `title` 与 `body` 的 BM25 分数时，仅命中 1 个词但在标题和正文都出现的文档，总分反超了在正文中完整命中全部 2 个查询词的真相关文档。
- **解法**：改用标准 **Robertson-Zaragoza BM25F**——先对同一查询词跨字段按权重 $w_f$ 和长度归一化 $b_f$ 合并有效词频 $\tilde{tf}_{d,t}$，再**仅施加一次**凹饱和与跨字段共享 IDF（Shared DF），既消除重复计分，又避免“正文高频词因标题罕见而被赋予虚假高 IDF”。

### 1.4 过滤空查询“零分黑洞”与四类数值/词法边界崩溃

| 踩坑现象 | 根因 | 根治方案 |
| :--- | :--- | :--- |
| **过滤浏览下 `recency_decay` 完全失效** | 空查询（`query = ""`）仅靠过滤器召回时，底层词法分为 `0.0`，乘以任何时间衰减系数仍是 `0.0` | 纯过滤浏览构造 `ConstScoreQuery(1.0)` 作为基线分，恢复有效衰减排序（实测时间衰减后最新文档稳居 `#1`） |
| **直方图分面遇 `i64::MIN` 直接 panic** | `facets.rs` 对时间戳或负整数做分桶对齐乘法时发生 `i64` 有符号溢出 | 分桶边界与区间运算切换为 `i128` 算术，区间过滤使用精确 `int_ge_f64`/`int_lt_f64` 转换，统计指标过滤非有限值 |
| **`ChineseSearch` 高亮触发无符号下溢 panic** | 细粒度中文搜索分词会吐出重叠且起始偏移非单调的子词（如 `"第一百零一个"`），切片计算 `span.start - cursor` 溢出崩溃 | 使用 `saturating_sub` 并在渲染前对高亮区间按偏移排序与重叠合并 |
| **`term_boosts` 英文复数/变形词静默失效** | `term_boosts` 仅做 `to_lowercase()`，未经过字段对应的语言词干化或 Unicode 折叠（如 `"batteries"` 查不到索引词干 `"batteri"`） | 规划期按目标字段分析器同步规范化/词干化 `term_boosts` 键名 |
| **原型期 0 分 / `NaN` / `log(0)` 崩溃** | 空文档词数为 0 引发 `0/0 = NaN`；单文档 $N=\text{df}=1$ 时原生 $\text{IDF}=0$ 若粗暴过滤 `score <= 0` 会误杀唯一真命中；删文未清归零词项触发 `log(0)` | 显式区分“命中判定”与“排序分”；采用平滑 BM25；拒绝非有限浮点；词频归零即清统计键 |

---

## 2. 分页不变式冲突：`collapse` / `proximity_boost` × `search_after`

这是本次深度审计中极具代表性的**契约语义冲突**——代码没报错，但结果在数学上已经错了。

### 2.1 复现结果

1. **`collapse` + `search_after`（复活已折叠文档）**：组 `G1` 有 `d1(score=10)`、`d2(score=8)`、`d3(score=5)`，按 `max_per_group = 1` 折叠后第 1 页返回 `d1` 和更低分组。用无状态 `search_after` 拉第 2 页时，服务端没有任何“第一页已经见过 `G1`”的状态记忆，比截断点更低的 `d3` 于是被当作 `G1` 的新代表**堂而皇之地复活在第 2 页**。
2. **`proximity_boost` + `search_after`（静默丢弃一半文档）**：`proximity_boost` 是只作用于头部有界窗口的二阶段重排。第 1 页末尾文档经邻近度提权后分数被抬高，第 2 页拿这个被抬高后的分数做一阶段截断，直接跳过大量未进入重排窗但原本排在后面的合法匹配文档（复现 40 篇匹配文档**静默丢失 20 篇**）。

### 2.2 避坑原则

不要试图给无状态翻页硬打“近似补丁”——当算法本身依赖**跨页全局状态**（组去重历史）或**局部非单调重排**（仅重排前 $W$ 条）时，它与无状态键集分页（keyset pagination）在数学上互斥。正确设计是**在查询规划层显式拒绝 `collapse` / `proximity_boost` 与 `search_after`（以及非 `_score DESC` 排序）的冲突组合（返回 `HTTP 400`），并在响应中主动停发 `next_search_after` / `next_cursor` 令牌**。

---

## 3. RAG 混合召回、时效过滤与精排踩坑实录

从 90 万+中文资讯与多版本技术手册的实战调优及 Unseen Holdout 盲测中，沉淀出六类高频业务级深坑：

### 3.1 口语问句的 BM25 “IDF 反转陷阱”
- **现象**：用户问“有没有什么关于某主题的新闻”，结果数月前一篇标题里恰好带“新闻”二字的无关旧文顽固霸占第 1。
- **根因**：正式新闻稿正文里极少出现“有没有”“请问”“新闻”这类口语词或容器元词，导致它们的文档频率极低、IDF 权重反超真正的核心主题词。
- **避坑**：**切忌维护脆弱的手工口语黑名单**（硬删“新闻”会误伤“假新闻治理”“新闻出版政策”）；正途是借助 Cross-Encoder 精排兜底、LLM 规划提纯或中长期演进至 Learned Sparse（SPLADE / BGE-M3 Sparse）。

### 3.2 显式历史日期的三个教科书级边界坑
1. **绝对日期被相对词反杀**：问句“按 2021 年 7 月 28 日某部消息，**最近一天**有多少条河流超警？”同时含绝对日期与相对词；先匹配相对词会误算成“今天前 1 天”直接错杀 → **显式绝对日期优先级必须永远高于相对时间词**。
2. **48 小时宽窗拖入前一日收盘**：为兼容时区设 `[-12h, +36h)` 会把前一日 15:00 收评拖入窗口并抢走第 1 → 精确日窗收紧为 **28 小时 `[-2h, +26h)`**（空结果自动回退全库）。
3. **年月是“报告期”而非“发布日”**：“2026 年 11 月合并营收”在 12 月 8 日才披露，对 `YYYY年M月` 下推硬发布窗会直接误杀财报 → **仅精确到日触发 28h 优先窗，年月/年份只抑制时间衰减不设硬截止窗**。

### 3.3 隐蔽破坏排序一致性的四类编排缺陷
- **自适应扩窗偷看 `limit` 破坏前缀单调性**：扩窗达标阈值写成 `target_docs = input.budgets.limit` 后，`limit=5` 停在 7 天窗、`limit=20` 扩到 30 天窗，导致两者的 Top-5 序列不一致 → 扩窗达标阈值必须固定为与 `limit` 无关的常量，并把 **`limit=5` vs `limit=20` 前缀单调性审计**写进自动化评测门禁。
- **同文档多块被转载去重误杀**：新闻去重用 `max(title_jaccard, text_jaccard)`，同一篇长新闻拆出的两个分块标题完全相同（`title_jaccard = 1.0`），第 2 块直接被当成“媒体转载”丢掉 → **同 `document_id` 内仅比正文 shingle 相似度**。
- **尾片因更短反超首片定义片**：在概念卡语料中，同文档尾片 `:2` 因字数短在长度归一化下反超含核心定义的首片 `:0`。不靠 `schema:extend` 加永久包袱字段，而在融合选优层对同文档落入 **3% 平手带**（$\text{score} \ge 0.97\cdot\text{top}$）的分块按 `start_byte` 升序就地重排，零 Schema 负担根治。
- **向量库两处隐蔽边界**：HNSW 巡检对低于 `indexing_threshold`（如 10,000 点）的小集合，`indexed_vectors_count` 恒为 `0`（向量库有意走精确暴力扫），机械判 `unindexed_ratio > 0.2` 会持续误报退化；另外部分向量库数值过滤在底层存在双精度浮点截断，对 64 位微秒时间戳/高精度整数必须做精确 int64 或高低位拆解过滤。

### 3.4 CPU 精排批处理悬崖与联调抓出的“装饰器吞方法”
- **CPU Reranker 批处理悬崖**：对本地 `bge-reranker-base` 梯度压测发现，候选数从 8 增到 10 时耗时反从 **`1,390 ms`** 暴涨至 **`15,478 ms`**（缓存溢出与批拆）；同时选择性跳过门控（Selective Rerank Gate）初版误拿 `evidence[1]` 算分差，被同文档第 2 块拉低分差致跳过率不足 10%，改为比对**下一个不同文档**的分差后，盲测跳过率立刻升至 **51.2%**，且仅送 Top-8 进精排、保留第 9–20 名保住 `Recall@20`。
- **单测全绿但线上失效的两类封装 Bug**：
  1. **装饰器漏转发带默认实现的 Trait 方法**：线上 `Platform.store` 外包了一层日志装饰器 `TrackedSearch`，新加的 Trait 方法带有默认实现导致编译零报错，单测直测底层全过、线上全被默认方法静默吞掉；
  2. **线协议字段名偏差**：`search-engine-rs` terms facet 返回键名为 `key` 而非 `value`，直到真实端到端联调 `/v2/corpora/news/queries` 才报 `502` 暴露。

---

## 4. 后续开发避坑 Check-list（检索与排序 8 条铁律）

1. **任何剪枝优化都必须配“穷举 Oracle 逐位一致”测试**：WAND 上界用 `f64` 求和，且测试必须显式断言 `wand_skips > 0`（防止优化沦为静默死代码）。
2. **绝不让外部乘子破坏剪枝上界不变性**：时间衰减或静态提权若要与 Block-Max WAND 共存，要么保证乘子 $\le 1$，要么同步缩放块级上界，或下沉到有界二阶段重排。
3. **无状态分页只允许搭配全局单调排序键**：遇到 `collapse`、有界窗口 `proximity_boost` 等跨页有状态或局部重排原语，契约层直接拒绝组合并停发续页令牌。
4. **纯过滤查询与数值聚合测试必须覆盖极值**：空查询 + 衰减、单文档 `df=N=1`、`i64::MIN / i64::MAX`、重叠中文子词偏移、`term_boosts` 词干化，全部纳入常驻单测。
5. **评测门禁强制开启前缀单调性与盲测 Holdout**：校验 `limit=5` 与 `limit=20` Top-5 完全一致，并用调参截断日之后的新文章做 Unseen Holdout 防止过拟合。
6. **过滤与去重必须区分“跨文档”与“同文档多块”**：转载去重不可误杀同文档第二分块，精排跳过门控的分差必须跨 `document_id` 计算。
7. **Trait 新增方法严禁随便写静默降级的默认实现**：若存在日志/指标/缓存装饰器，不给默认实现让编译器强制检查所有包装器转发，彻底杜绝“单测过、线上丢”。
8. **每条新检索路径必须穿过完整线上包装层做端到端联调**：线协议字段名（如 `key` vs `value`）、压缩头与装饰器行为只有在真实 HTTP 联调中才能彻底验真。
