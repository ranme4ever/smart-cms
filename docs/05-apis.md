# API 设计（MVP 草案）

版本：v0.1（REST，JSON）

## 认证
- POST /auth/login → {access_token, refresh_token}
- POST /auth/refresh
- GET /auth/me

## 内容
- GET /contents?status=&q=&tag=&category=&page=&size=
- POST /contents
- GET /contents/{id}
- PUT /contents/{id}
- POST /contents/{id}/publish
- GET /contents/{id}/versions

## 标签/分类
- GET /tags?q=
- POST /tags
- GET /categories?parent_id=
- POST /categories

## 文档/切片/导入
- POST /documents (multipart upload)
- GET /documents/{id}
- POST /documents/{id}/ingest   # 解析/切片/嵌入入库（触发异步）
- GET /documents/{id}/chunks

## 生成（AI）
- POST /gen/draft  # 根据 doc/chunks 生成文章草稿
- POST /gen/summarize
- POST /gen/classify
- POST /gen/tags

## 搜索
- GET /search/text?q=&page=&size=      # BM25/FTS
- POST /search/semantic                 # {query, top_k, filter}
- POST /search/hybrid                   # {query, top_k, alpha, filter}

## 爬虫
- GET /crawler/sources
- POST /crawler/sources
- POST /crawler/jobs
- GET /crawler/jobs/{id}
- GET /crawler/pages?job_id=

## 系统
- GET /tasks?status=&type=
- GET /metrics  # 简要健康指标

## 响应示例
- /search/semantic 返回：
```json
{
  "query": "向量检索是什么",
  "results": [
    {
      "doc_id": "doc#1",
      "chunk_id": "doc#1#p1",
      "score": 0.82,
      "text": "...",
      "heading": "向量检索简介",
      "metadata": {"lang":"zh","source":"upload","category_path":"tech/ai"}
    }
  ]
}
```
