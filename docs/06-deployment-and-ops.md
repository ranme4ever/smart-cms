# 部署与运维（MVP）

版本：v0.1

## 1. 环境与依赖
- Docker/Compose（开发）：PostgreSQL、Redis、MinIO（可选 Meilisearch）。
- 生产：Kubernetes（Ingress + TLS），或云主机容器化运行。

## 2. 服务与配置
- 后端：FastAPI（0.0.0.0:12000/12001 适配外部端口），CORS 开放可配置域名。
- 前端：Next.js（管理后台），CDN 加速。
- 异步：Celery + Redis，Worker/Beat 分离。
- 向量：DashVector（env: DASHVECTOR_*），VPC/公网二选一。

## 3. 环境变量（示例）
- DATABASE_URL=postgresql+psycopg://user:pass@host:5432/db
- REDIS_URL=redis://host:6379/0
- MINIO_ENDPOINT=http://minio:9000
- MINIO_ACCESS_KEY=...
- MINIO_SECRET_KEY=...
- LLM_PROVIDER=opena i|qwen|deepseek
- OPENAI_API_KEY=...
- EMBEDDING_MODEL=bge-m3
- VECTOR_DIMENSION=1024
- VECTOR_METRIC=cosine
- DASHVECTOR_API_KEY=...
- DASHVECTOR_ENDPOINT=https://dashvector.cn-<region>.aliyuncs.com
- DASHVECTOR_REGION=cn-<region>
- DASHVECTOR_INSTANCE_ID=...

## 4. 监控与日志
- 指标：Prometheus（导出任务队列深度、成功/失败率、DashVector 调用耗时）。
- 日志：JSON 结构化，集中采集；Sentry 错误上报；OpenTelemetry 追踪。

## 5. 备份与恢复
- Postgres：每日快照与 WAL 归档；MinIO/S3 版本化。
- 复原流程演练；索引重建（重算嵌入/重建集合）。

## 6. 安全
- RBAC 最小权限、强口令、2FA（可选）。
- API Key 与 Webhook HMAC 校验；速率限制；CSP 与 CORS 控制。

## 7. 运维手册
- 常见问题：
  - 维度不匹配：检查 EMBEDDING_MODEL 与 VECTOR_DIMENSION。
  - 检索效果差：检查切片长度/重叠、embedding 选择、过滤条件、alpha 融合参数。
  - 导入卡住：查看 Celery 队列与 DashVector 限流日志，调整批大小与退避参数。
