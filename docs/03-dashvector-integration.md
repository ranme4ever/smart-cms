# DashVector 向量检索集成技术方案

版本：v0.1
链接：阿里云文档 https://help.aliyun.com/document_detail/2510225.html

## 1. 目标
- 使用阿里云 DashVector 存储与检索文档切片的语义向量，支持 metadata 过滤与批量导入。
- 对外通过 VectorStore 适配层暴露统一接口，便于后续替换/扩展。

## 2. 集合与参数
- 维度（dimension）：随嵌入模型（bge-m3=1024；OpenAI-3-small=1536；OpenAI-3-large=3072）。
- 度量（metric）：cosine（推荐）。
- 命名建议：{env}_{project}_{model}_{lang}，例：prod_smartcms_bgem3_zh。
- 分片策略：前期单集合，数据量级>1000万切片再按语言/大类拆分。

## 3. 元数据 Schema（示例）
- doc_id: string（必选）
- chunk_id: string（必选，主键），格式 docId#idx
- lang: string（zh/en/...）
- source: string（upload/crawler/...）
- category_path: string（如 tech/ai/nlp）
- tags: string（逗号分隔）
- heading: string，section: string，version: string
- created_at: int（epoch），checksum: string

注意：如 DashVector 索引不支持数组过滤，将数组字段扁平化为字符串并在业务层处理。

## 4. 适配层接口
- ensure_collection(name, dimension, metric)
- upsert_chunks(name, items[{id, vector, metadata}])
- similarity_search(name, query_vec, top_k, filter)
- delete_by_document(name, doc_id)
- reindex_document(name, doc_id, chunks)

幂等策略：
- upsert 以 chunk_id 为 id。reindex_document 先按 doc_id 删除后全量重建。

## 5. 批处理与可靠性
- 批量大小：100~500/批；遭遇限流/超时指数退避（200ms→1s→3s→...，最多 5 次）。
- 失败记录：任务表记录失败原因与重试次数，超过阈值告警。
- 事务一致性：向量入库失败不影响事务库记录，但标记需要重试；最终一致性保证。

## 6. 权限与网络
- API Key 存放于密钥管理；服务端从环境变量/配置中心读取。
- 生产走 VPC/专有网络优先；无则公网 + IP 白名单。
- RAM 最小权限原则：仅开放必要的集合 CRUD 与查询权限。

## 7. 查询与融合
- 输入 query 文本 → 嵌入 → DashVector top_k → 业务层过滤/融合（与 BM25）。
- 过滤示例：lang=zh、source=upload、category_path 前缀、时间窗。
- 融合策略：加权或重排，详见《技术架构》文档第 6 节。

## 8. 环境变量与配置
- DASHVECTOR_API_KEY
- DASHVECTOR_ENDPOINT（例：https://dashvector.cn-<region>.aliyuncs.com）
- DASHVECTOR_REGION（可选）
- DASHVECTOR_INSTANCE_ID（如需）
- VECTOR_DIMENSION=1024
- VECTOR_METRIC=cosine
- VECTOR_COLLECTION=prod_smartcms_bgem3_zh

## 9. 验收与测试
- 集合创建成功，维度/度量与嵌入模型一致。
- upsert 1000 条切片成功，随机抽查 metadata 正确。
- similarity_search 能返回合理近邻，且 filter 生效。
- delete_by_document 能彻底删除对应向量。

## 10. 示例调用（伪代码）
```python
from dashvector import Client

client = Client(api_key=..., endpoint=...)
col = client.collection(name="prod_smartcms_bgem3_zh", dimension=1024, metric="cosine", create_if_not_exists=True)

# upsert
items = [
  {"id":"doc#1#p1","vector":[...1024...],"metadata":{"doc_id":"doc#1","lang":"zh","source":"upload"}},
]
col.upsert(items)

# query
qv = embed(query)
res = col.query(vector=qv, top_k=10, filter={"lang":"zh","source":"upload"})
```
