# 智能内容管理系统 技术架构与选型

版本：v0.1

## 1. 总体架构
- 架构风格：模块化单体 + 异步任务编排（Celery）。
- 前端：Next.js + React + Ant Design（管理后台）。
- 后端：Python + FastAPI，Pydantic 校验，SQLAlchemy + Alembic。
- 存储：PostgreSQL（事务）+ pgvector（可选）/DashVector（主向量）+ Redis（缓存/队列）+ MinIO（对象存储）。
- 检索：全文（Postgres FTS 起步，可升级 Meilisearch）+ 语义（DashVector）。
- 爬虫：Scrapy + Playwright（动态渲染）。
- LLM：通过 LiteLLM 或 Provider Adapter 接入（OpenAI/Qwen/DeepSeek 等）。
- 可观测：Prometheus/Grafana、Sentry、OpenTelemetry。
- 部署：Docker Compose（开发）、Kubernetes（生产）。

## 2. 模块划分
- API 网关/认证鉴权
- 内容管理（Content）、分类/标签（Taxonomy）
- 文档与切片（Ingestion）
- AI 生成（Generation）
- 搜索与推荐（Search）
- 爬虫管理（Crawler）
- 任务编排（Worker）
- 系统与运维（SysOps）

## 3. 关键数据模型（简版）
- User(id, email, password_hash, role_id, ...)
- Role(id, name, permissions)
- ContentItem(id, title, slug, summary, body, status, seo, cover, author_id, created_at, updated_at, published_at)
- ContentVersion(id, content_id, body, meta, created_at)
- Tag(id, name, alias)
- Category(id, name, parent_id, path)
- Document(id, name, path, type, lang, source, created_at, checksum)
- Chunk(id, document_id, idx, heading, text, tokens, embedding_model, created_at)
- VectorRef(id, chunk_id, vector_id, collection)
- GenerationTask(id, type, status, inputs, outputs, error, created_at, updated_at)
- CrawlSource(id, name, base_url, rules, schedule, enabled)
- CrawlJob(id, source_id, status, stats, started_at, finished_at)
- CrawlPage(id, job_id, url, http_status, content_hash, extracted, created_at)
- AuditLog(id, actor_id, action, target, payload, created_at)

## 4. DashVector 集成设计
- 适配层接口（VectorStore）：
  - ensure_collection(name, dimension, metric)
  - upsert_chunks(name, items[{id, vector, metadata}])
  - similarity_search(name, query_vec, top_k, filter)
  - delete_by_document(name, doc_id)
  - reindex_document(name, doc_id, chunks)
- 集合参数：
  - 维度：随嵌入模型（bge-m3=1024；OpenAI-3-small=1536；OpenAI-3-large=3072）
  - 度量：cosine（推荐）
  - 命名：{env}_{project}_{model}_{lang}
- 元数据字段（示例）：doc_id, chunk_id, lang, source, category_path, tags, heading, section, version, created_at, checksum。
- 环境变量：DASHVECTOR_API_KEY, DASHVECTOR_ENDPOINT, DASHVECTOR_REGION, DASHVECTOR_INSTANCE_ID, VECTOR_DIMENSION, VECTOR_METRIC。
- 批处理：100-500/批；失败重试与幂等；指数退避；超时/限流处理。

## 5. AI 文档→文章流水线
1) 解析清洗：unstructured / PyMuPDF / docx / markdown-it / BeautifulSoup
2) 切片：结构优先 + token-aware，窗口重叠，保留标题/层级
3) 嵌入：bge-m3 / OpenAI embedding
4) 写入：DashVector 批量 upsert（含 metadata）
5) 自动分类/打标：规则+LLM 混合
6) 生成文章：提示词模板，结构化输出（JSON/MDX）
7) 人工校对：证据呈现，版本对比
8) 发布：Webhook / API 拉取

## 6. 搜索与推荐
- 混合检索：DashVector TopK 与 BM25 融合（α=0.6 缺省）
- 可选重排：Cross-Encoder/LLM 重排 Top-50
- 推荐：相似近邻 + 热门/新鲜度 + 分类/标签交集

## 7. 安全与权限
- OAuth2.1 + JWT（access/refresh），RBAC，API Key。
- 审计日志；速率限制；CORS/CSRF；Webhook HMAC。

## 8. 可观测与运维
- 指标：任务吞吐、延迟、失败率、队列深度、DashVector QPS/失败率。
- 日志：结构化 JSON；错误追踪：Sentry；链路追踪：OTel。
- 部署：Docker Compose（dev：Postgres/Redis/MinIO/Meilisearch），K8s（prod）。

## 9. 里程碑（MVP）
- M1：上传→切片→嵌入→DashVector→AI 草稿→人审→发布
- M2：爬虫接入→同流程入库；后台可视化
- M3：搜索与推荐→混合检索接口上线
- M4：运维安全→监控/告警/RBAC 完整
