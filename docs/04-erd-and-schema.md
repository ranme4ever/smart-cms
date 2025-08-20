# 数据模型（ERD 与 Schema 草案）

版本：v0.1

> 说明：以下为 MVP 阶段的核心实体与字段草案，后续可根据实现细化与拆分。

## 1. 实体概览
- User(id, email, password_hash, display_name, role_id, status, created_at)
- Role(id, name, permissions)
- APIKey(id, user_id, key_hash, scopes, created_at, last_used)
- AuditLog(id, actor_id, action, target_type, target_id, payload, created_at)

- ContentItem(id, title, slug, summary, body, format, status, seo, cover, author_id, created_at, updated_at, published_at)
- ContentVersion(id, content_id, version, body, meta, created_at)
- Tag(id, name, alias, created_at)
- Category(id, name, parent_id, path, created_at)
- ContentTag(content_id, tag_id)
- ContentCategory(content_id, category_id)

- Document(id, name, path, type, lang, source, size, checksum, created_at)
- Chunk(id, document_id, idx, heading, section, text, tokens, embedding_model, created_at)
- VectorRef(id, chunk_id, collection, vector_id, created_at)

- GenerationTask(id, type, status, inputs, outputs, error, created_at, updated_at)
- CrawlSource(id, name, base_url, rules, schedule, enabled, created_at)
- CrawlJob(id, source_id, status, stats, started_at, finished_at)
- CrawlPage(id, job_id, url, http_status, content_hash, extracted, created_at)

## 2. 字段说明（关键）
- ContentItem.status: draft|review|published|archived
- ContentItem.format: md|mdx|json
- Chunk.tokens: 估算 token 数，便于切片策略优化
- Chunk.embedding_model: "bge-m3" 等
- VectorRef.vector_id: DashVector 内部 id（与 chunk_id 同步时可选）
- GenerationTask.type: embed|classify|tagging|summarize|generate_article
- GenerationTask.status: pending|running|succeeded|failed|retrying

## 3. 关系与约束
- ContentItem 与 Tag/Category 多对多
- Document 与 Chunk 一对多；Chunk 与 VectorRef 一对一（可合并）
- ContentItem 与 ContentVersion 一对多

## 4. 索引建议
- ContentItem: (status, published_at), (slug unique), GIN(body_tsvector) 可选
- Tag.name unique；Category.path unique
- Document.checksum；Chunk(document_id, idx)
- GenerationTask(status, type)

## 5. 迁移策略
- 使用 Alembic 管理迁移；种子数据：默认角色与权限、示例分类与标签。
