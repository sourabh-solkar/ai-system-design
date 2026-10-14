# Vector Databases

A vector database stores **embeddings** (numeric representations of text/images) and supports **similarity search**—the retrieval engine behind most RAG systems.

## Core idea

```mermaid
flowchart LR
  Text[Chunk_text] --> Model[Embedding_model]
  Model --> Vec[Vector_dim_N]
  Vec --> Index[ANN_index]
  Query[Query_text] --> Model2[Same_embedding_model]
  Model2 --> QVec[Query_vector]
  QVec --> Index
  Index --> Hits[Top_k_similar_chunks]
```

Approximate Nearest Neighbor (ANN) indexes (HNSW, IVF, etc.) trade a bit of recall for large-scale speed.

## What you store per row

| Field | Purpose |
| --- | --- |
| `id` | Chunk id |
| `embedding` | float[] |
| `text` / pointer | Payload or object-store reference |
| `metadata` | tenant_id, doc_id, acl, updated_at |
| `sparse` (optional) | For hybrid/BM25-style signals |

## Capabilities that matter in production

| Feature | Why agents care |
| --- | --- |
| Metadata filtering | Mandatory multi-tenant isolation |
| Hybrid search | Exact SKUs / error codes |
| Namespaces/collections | Isolate products or tenants |
| Upsert + delete by filter | CDC partial reindex |
| Replication / backups | Durability |
| p95 latency SLO | Fits in agent turn budget |

## Worked example: Acme Support Agent

- Collection `help_chunks` with filterable `tenant_id`.
- HNSW index, cosine similarity, dim = 1536 (match embedding model).
- Query: embed question → `top_k=20` where `tenant_id=acme AND lang=en` → rerank outside DB.
- On article update: delete vectors with `doc_id=returns` then upsert new chunks (see CDC).

```mermaid
flowchart TD
  Q[Query] --> Embed[Embed]
  Embed --> Search[ANN_search]
  Search --> Filter[Apply_tenant_filter]
  Filter --> TopK[Top_k]
  TopK --> App[Agent_RAG_layer]
```

**Important:** Some systems filter before ANN, some after. Post-filtering can return &lt; k results—over-fetch then filter.

## Design choices

| Choice | Prefer when | Trade-off |
| --- | --- | --- |
| Managed vector DB | Fast ops | Cost; vendor lock-in |
| pgvector | Already on Postgres | Scale limits vs dedicated ANN |
| Per-tenant collection | Strong isolation | Many collections to manage |
| Shared collection + filter | Fewer indexes | Bug in filter = leak risk |
| Store text in DB | Simple | Large payloads; prefer pointers if huge |

## Consistency with embeddings

- Changing embedding model ⇒ **re-embed entire corpus** (vectors from different models are incompatible).
- Version metadata: `embed_model=text-emb-3-large@1`.

## Related topics

- [RAG](rag.md)
- [CDC reindexing](cdc-reindexing.md)
- [Caching](../01-edge-and-platform/caching.md)
- [Scaling](../05-operations/scaling-agentic-systems.md)

## Production checklist

- [ ] Same embedding model at index and query time
- [ ] Tenant/ACL filters tested for isolation
- [ ] Delete/upsert path for doc updates
- [ ] Latency and recall monitored
- [ ] Backup/restore and capacity plan for vector count growth
