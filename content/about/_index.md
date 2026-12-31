+++
title = "About"
description = "康胜利（ksleo）— 软件工程师 / 全栈与系统工程师简历：7+ 年 Web 工程、高并发前端、Node.js/Rust 后端、PostgreSQL 18、全文检索引擎与 RAG 基础设施实战"
template = "about.html"

[extra]
name = "康胜利"
handle = "ksleo"
role = "Software Engineer · Full-Stack & Systems"
tagline = "7+ 年工程经验，从高并发前端与低代码生态起步，经由 Node.js/RPC 服务端开发纵深演进至 Rust 系统级后端、PostgreSQL 18 存储治理、自研全文检索引擎与百万级 RAG 知识基础设施。"
experience = "7+ Years (2018–Present)"
education = "杭州电子科技大学 · 网络工程 本科 (2014–2018)"
env = "Arch Linux · Rust · TypeScript · PG 18"
email = "leokang2828@gmail.com"
github = "https://github.com/leokang28"
+++

## 01 // PROFILE

- **定位**：**软件工程师 / 全栈工程师（偏基础设施、检索与数据密集型应用）**。具备从浏览器渲染性能、微前端/低代码工具链，到高并发后端服务、数据库事务优化与搜索引擎内核的端到端交付能力。
- **工程演进轨迹**：早期深耕 React/Vue/微前端与低代码编辑器；在**字节跳动**时期切入 Node.js/Koa/RPC 服务端研发、物料 SDK 工程化与千万～亿级 PV Hybrid 性能治理；近阶段系统性向 **Rust + PostgreSQL 18 + 倒排/向量检索** 纵深拓展，独立构建并运行了三层渐进式叠加的百万级真实系统。
- **工程习惯**：信奉**先定不变量与契约边界、再谈性能调优**；重实证压测（`EXPLAIN (ANALYZE, BUFFERS)`、冷/热基准、盲测 Holdout 与对抗复现），拒绝“能跑就行”的黑盒堆砌。全部系统设计与踩坑复盘均公开沉淀于本站 [Archive](/archive) 与 [#Troubleshooting](/tags/troubleshooting/)。

---

## 02 // TECH STACK

| 维度 | 核心技术栈与实战深度 |
| :--- | :--- |
| **编程语言** | **TypeScript / JavaScript**（7 年主力）、**Rust**（系统级后端/检索引擎/异步并发）、**SQL**（PG 18 调优）、**C++**、**Python**（压测/运维自动化） |
| **后端与存储** | **Tokio / Hyper / Axum**、**Node.js / Koa / NestJS**、**PostgreSQL 18**（MVCC、Advisory Lock、过渡表触发器、`SKIP LOCKED`、PITR、TOAST 治理）、**Tantivy**、**Qdrant (HNSW)**、MongoDB、GraphQL / RPC |
| **检索与 AI 工程** | **BM25 / BM25F**、**Block-Max WAND**、多路混合召回（Weighted RRF + Cross-Encoder 精排）、本地 ONNX/TEI 推理调度、ACL 先验 IDF 隔离、Transactional Outbox CDC、真 Token 级 SSE 流式协议 |
| **前端与工具链** | **React**、**Vue 2/3**、**Micro-Frontends**、**Hybrid App 离线化**、Vite / Webpack / Rollup、可视化低代码画布与物料 SDK、零构建依赖内嵌 SPA、代码生成 CLI |
| **系统与运维** | **Arch Linux**、Docker / Docker Compose（最小权限加固）、Nginx（TLS / `upstream keepalive` / Gzip）、Prometheus & W3C `traceparent` 可观测性、Linux 沙箱（`bwrap` / `rlimit`） |

---

## 03 // PROGRESSIVE SYSTEMS ARCHITECTURE（三层渐进式自研体系）

围绕真实百万级中文实时资讯与多版本技术文档语料，按**“通用底座 → 知识中枢 → 业务闭环”**三层渐进式叠加构建，各层独立部署、严守纯 HTTP / RBAC / 事务 Outbox 边界，零跨库直连：

```text
┌────────────────────────────────────────────────────────────────────────────┐
│ Layer 3 · dx                    实时资讯语义增强与盘后决策复盘终端           │
│           Rust (Axum) + 内嵌 SPA + PG 精简 4 表 · L1 规则(90%) + L2 语义(10%) │
│           严格 Point-in-Time 样本外记分卡 · 盘后零同步模型延迟              │
├────────────────────────────────────────────────────────────────────────────┤
│ Layer 2 · knowledge-platform    多语料混合检索 RAG 与本地模型平台           │
│           Rust (Axum) + Qdrant (HNSW) + PG 18 + 本地 TEI (ONNX)            │
│           89 万文档零重算 v3 切流 · 门控精排 P50 140ms · 真 Token SSE/CRAG  │
├────────────────────────────────────────────────────────────────────────────┤
│ Layer 1 · search-engine-rs      独立共享通用全文检索引擎（权威存储+倒排投影） │
│           Rust (Tokio/Hyper) + PostgreSQL 18 + Tantivy 0.27 + 内嵌 Console │
│           723 万行实库 · BM25F/WAND 热查 4.6ms · 增量副本 · 10 份独立 RFC   │
└────────────────────────────────────────────────────────────────────────────┘
```

### Layer 1 · `search-engine-rs` — 独立共享通用全文检索引擎
> **Stack**: `Rust` · `Tokio / Hyper` · `PostgreSQL 18` · `Tantivy 0.27` · `Zero-Build SPA` · `Prometheus`

- **CQRS 存储与不可变发布架构**：以 PostgreSQL 18 为唯一事务权威（单写主 Advisory Lock、乐观锁 `if_version` 与 24h 幂等回执），Tantivy 仅作可随时重建的磁盘 mmap 投影；通过短事务 MVCC Spool 导出、多集合并发发布池与硬链接 CoW Shadow Generation 实现毫秒级原子切换，并支持基于内容哈希的增量无状态只读副本（`serve-replica`）。
- **检索内核与百万级实测性能**：自研 Robertson-Zaragoza **BM25F**、真多词块级 **Block-Max WAND**（`f64` 累加精度 + $(0, 1]$ 原生时间衰减不变性）、段级字节有界 LRU 过滤位图缓存与多租户 **ACL 先验 IDF 隔离**；在 **355 万活跃文档（723 万总行）**现网实库上，BM25F + WAND 冷查 `46.6 ms`、热查 **`4.6–8.6 ms`**，响应 Gzip 体积缩减 `76%`。
- **深度审计与生产级治理**：针对 723 万行实库上线 PG 18 `FOR EACH STATEMENT` 过渡表触发器消除 100× 热行写放大、纯写路径剥离 TOAST `source_json` 降低行宽 `11.8×`、`mget` 流式预算控内存；全链路补齐 Body-Before-Permit 准入、Keep-Alive 优雅排空、XML/Unicode DoS 防护、内嵌零外链四视图 Search Console 及 10 份语言无关 RFC 规范。
- **架构与排障沉淀**：[内核演进与独立服务化](@/blog/29-search-engine-ranking-kernel-standalone-and-observability.md) · [PG18 存储避坑录](@/blog/31-pitfalls-postgresql-storage-and-migration.md) · [并发与安全避坑录](@/blog/33-pitfalls-rust-concurrency-security-and-ops.md)

### Layer 2 · `knowledge-platform` — 多语料混合检索 RAG 与本地模型平台
> **Stack**: `Rust` · `Axum` · `PostgreSQL 18` · `Qdrant` · `ONNX TEI (E5 / BGE-Reranker)` · `SSE`

- **百万级零重算 Schema v3 平滑切流**：在 `search-engine-rs` 之上叠加 Qdrant 磁盘优先 HNSW 向量投影（Int64 高低 32 位精确时间戳过滤）、`FOR UPDATE SKIP LOCKED` 异步作业与 `DocumentIr` 解析分块解耦；独立设计并执行 **5 语料 89.2 万文档 / 93.4 万分块**的零重算全量切流（跨集合搬运复用 `91.6 万` 向量，0 次重算回退；单事务内临时禁行触发器将 88.2 万行切流从 >2 小时压至 **`18 秒`**）。
- **检索质量与纯 CPU 算力平衡**：构建 `BM25F + Dense` Weighted RRF 融合（BM25 Top-K 保护）、三策略时效路由（28h 精确日窗 / 原生衰减 / 密度自适应扩窗）、双路引擎级文档折叠与置信度门控选择性精排；成功规避 CPU Cross-Encoder 批处理悬崖，跳过 `51.2%` 高置信请求并将精排 P50 从 `4.7s` 压至 **`140 ms`**，Unseen Holdout 达 **`Recall@20 = 1.000`、`MRR@5 = 0.958`**。
- **生产 RAG 协议与合规护栏**：落地真 Token 级三阶段 SSE 流式问答、有界 CRAG 低分自修复、Small-to-Big 父章节扩展、`PATCH /metadata` 零重算向量快路径，以及中文边界安全 PII 脱敏、防间接提示词注入与确定性引用白名单校验。
- **架构与排障沉淀**：[v3 零重算切流与引擎对齐](@/blog/30-knowledge-platform-v3-cutover-zero-reembed-and-engine-alignment.md) · [检索质量优化](@/blog/27-realtime-cdc-ingestion-and-retrieval-quality-optimization.md) · [检索与排序避坑录](@/blog/32-pitfalls-search-ranking-wand-and-rag-retrieval.md)

### Layer 3 · `dx` — 实时资讯事件流、语义增强与决策复盘终端
> **Stack**: `Rust (Axum)` · `TypeScript (Native HTTP)` · `PostgreSQL` · `Embedded SPA`

- **可靠事件流与双轨协作**：上游以无消息队列的轻量采集服务通过 PostgreSQL 事务性 Outbox + `LISTEN/NOTIFY` + `fence_no` 分布式租约与 `content_hash` 写抑制输出增量事件流；业务决策层遵循“**90% 确定性规则定下限 + 10% L2 异步语义增强补盲区**”，盘后复盘零同步模型依赖，上游异常自动优雅降级。
- **严格 PIT 验证与全栈性能优化**：内置严格时点一致（Point-in-Time）的跨 4 年样本外信号记分卡，杜绝未来函数；后端以两阶段 SQL + 内联投影列避开数 GB JSONB TOAST 解压、`tokio::join!` 四路并发扇出与版本化内存缓存实现毫秒级复盘透视；前端零外部依赖直接内嵌进单一 Rust 二进制交付。
- **架构沉淀**：[从采集到决策：四层协作实时资讯与检索系统架构](@/blog/28-end-to-end-intelligence-system-architecture.md)

---

## 04 // WORK EXPERIENCE

### 深圳松鹅科技有限公司 · 全栈 / 前端开发工程师
> `2025.03 – 至今` · `TypeScript` · `React / Vue` · `Media SaaS` · `Metadata Pipeline`

- 主导流媒体 SaaS 平台核心**媒体资源管理系统**架构与研发，覆盖大文件分片上传、多源网盘导入与电子节目单（EPG）全生命周期管理。
- 设计并实施**影片元数据自动匹配机制**，将人工元数据处理耗时缩短 **30%**，同时将匹配准确率提升至 **99%**。
- 主导直播流管理模块体验与工程优化，引入**实时流预览能力**，显著缩短直播流联调排查路径并提升终端观看体验。

### 奇安信 · 高级前端 / 工程化开发工程师
> `2024.01 – 2024.10` · `Vue 2/3` · `React` · `Webpack` · `Vite` · `Micro-Frontends`

- 主导数据中台**微前端业务体系**核心研发，保持团队最高代码提交贡献度，交付冒烟测试通过率 **90%+**、线上环境零故障。
- 负责核心业务需求拆解、跨系统 UI 集成改造与交付风险管控，系统性解决外部存量应用接入微前端后的 Webpack 构建适配、路由冲突隔离及全局公共能力抽离等历史遗留难题。
- 自主研发工程提效工具链（覆盖特殊私有化场景的源码包交付替代方案与 API 接口代码自动生成工具），显著减少人工重复劳动与交付操作差错。

### 字节跳动 · 前端 / 全栈开发工程师
> `2021.03 – 2023.07` · `React` · `Node.js` · `Koa` · `MongoDB` · `RPC` · `Hybrid App`

- **活动管理中台服务端开发（Node.js / RPC）**：承接低代码平台活动管理中台的 **Node.js (Koa) 服务与 RPC 接口**设计与迭代重构，参与核心实体表/关系表建模、服务拆分与性能调优，并保障海外业务数据安全合规接入。
- **低代码物料生态 SDK**：独立研发并持续演进低代码物料开发 **Node.js SDK**，打通模板生成、本地联调、发布校验与版本管控全流程，成功支撑 **100+ 官方物料组件**与 **3,000+ 业务线组件**的规模化生产。
- **千万～亿级 PV Hybrid 活动工程**：作为项目负责人主导抖音直播大型定制活动研发；通过 App 容器离线资源精细拆包、流量削峰与首屏数据预加载策略，将 iOS / Android **P75 FMP 优化至 ~1s**，并沉淀离线化拆包、性能压测与线上监控 SOP 供团队复用。

### 惟崛匠心科技 · 前端开发工程师
> `2018.10 – 2020.01` · `React` · `Node.js` · `NestJS` · `GraphQL` · `React-Apollo`

- 参与 Alivia 企业中后台核心业务（SKU 管理、订单流、批量设备 SN 生成与扫码枪出入库系统），接触 NestJS 与 GraphQL 全栈接口协作。
- **0→1 独立搭建可视化活动页低代码编辑器**：负责技术调研、画布组件协议与数据结构抽象、图片/文本/视频可视化拖拽编排及静态产物生成全链路实现。

---

## 05 // EDUCATION & PUBLIC WRITING

- **教育背景**：**杭州电子科技大学** · 网络工程（本科，`2014 – 2018`）
- **技术写作**：在本站持续记录系统架构、底层原理与生产排障实录（累计 30+ 篇长文）：
  - [Search & RAG Engineering 系列归档](/archive) — 覆盖倒排引擎、百万级向量投影、混合检索、CDC 与生产加固
  - [#Troubleshooting 避坑手册合集](/tags/troubleshooting/) — 覆盖 PostgreSQL 写放大与迁移、WAND 剪枝与排序、Rust 高并发与纵深安全
  - [#Rust 语言与底层笔记](/tags/rust/) & [#Machine Learning 基础推导](/tags/machine-learning/)
