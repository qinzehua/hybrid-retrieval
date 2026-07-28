# 混合检索 RAG（ES + Milvus + Rerank）

基于 LangGraph 的生活笔记问答 Demo：关键词检索（Elasticsearch）与向量检索（Milvus）并行召回，经 DashScope 重排后由 LLM 生成答案。

## 架构

```mermaid
flowchart TD
  START([START]) --> query_augment
  query_augment --> es_recall
  query_augment --> milvus_recall
  es_recall --> merge
  milvus_recall --> merge
  merge --> rerank
  rerank --> generate_answer
  generate_answer --> END([END])
```

| 节点 | 作用 |
|------|------|
| `query_augment` | LLM 改写原问，生成多条检索问句 |
| `es_recall` | 多路 `multi_match`（IK 分词）并行召回 |
| `milvus_recall` | 多路向量相似度并行召回 |
| `merge` | 合并两侧结果并按文档 id 去重 |
| `rerank` | DashScope `qwen3-rerank` 取 Top-N |
| `generate_answer` | 据重排片段作答；无片段则说明无法回答 |

索引 / Collection 名：`life_notes`。

## 依赖服务

用 Docker Compose 拉起本地 ES（含 IK）与 Milvus：

```bash
docker compose up -d
```

| 服务 | 地址 |
|------|------|
| Elasticsearch | `http://localhost:9200` |
| Kibana | `http://localhost:5601` |
| Milvus | `http://localhost:19530` |

## 环境变量

在 `.env` 中配置（至少需要可用的 API Key）：

- `OPENAI_API_KEY` — 对话、Embedding、Rerank 鉴权
- Embedding / Chat 走兼容 OpenAI 的接口（代码中对接 DashScope）；Rerank 使用 DashScope text-rerank API

## 使用

```bash
pnpm install
pnpm rag:seed      # 生活笔记双写 ES + Milvus
pnpm rag:hybrid    # 跑混合检索图（内置样例问题）
```

可选：`pnpm rerank:test` 单独验证重排。

## 目录

```
src/rag/hybrid-retrieval.mjs   # LangGraph 主流程
src/rag/query-augment.mjs      # 查询扩展
src/rag/seed-data.mjs          # 种子数据双写
src/rerank/dashscope-rerank.mjs
docker-compose.yml
```
