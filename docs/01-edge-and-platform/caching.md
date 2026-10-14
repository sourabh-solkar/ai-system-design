# Caching

Caching stores expensive results so repeated work is cheap. In agentic systems you cache at **many layers**: HTTP, embeddings, retrieval, prompts, tool results, and even full FAQ answers—without serving stale or cross-tenant data.

## Why it matters

LLM calls and embedding searches dominate **latency and cost**. A high cache hit rate on common FAQs can cut spend dramatically.

## Cache layers

```mermaid
flowchart TB
  Req[Request] --> Edge[CDN_or_HTTP_cache]
  Edge --> App[Agent_app_cache]
  App --> Embed[Embedding_cache]
  App --> Retr[Retrieval_cache]
  App --> Tool[Tool_result_cache]
  App --> Sem[Semantic_response_cache]
  App --> LLM[LLM_provider]
```

| Layer | What is cached | Key must include | Risk |
| --- | --- | --- | --- |
| HTTP/CDN | Static assets, public docs | URL | Rarely for personalized chat |
| Embedding | `hash(text) → vector` | Model version | Wrong model version = bad vectors |
| Retrieval | Query → chunk IDs | Tenant, index version, filters | Stale docs after edits |
| Tool | Idempotent GETs | Tenant, args, resource version | Stale orders if TTL too long |
| Prompt prefix | System + tools schema | Version hash | Provider-specific |
| Semantic answer | Near-duplicate questions | Tenant, policy version | Wrong personalized answer |

## Worked example: Acme Support Agent

1. User asks “What is your return window?”  
   - Semantic cache hit for tenant `acme` → return prior answer, skip LLM.  
2. User asks “Where is order A-99?”  
   - Tool cache for `get_order(A-99)` TTL 30s (status changes often).  
3. Same help article embedded once; embedding cache avoids re-embed on reindex of unchanged body.  
4. After CDC updates article `returns.md`, retrieval cache keys include `index_gen=1842` so old hits miss.

```mermaid
flowchart TD
  Q[User_question] --> Sem{Semantic_cache_hit}
  Sem -->|yes| Return[Return_cached_answer]
  Sem -->|no| RAG[Retrieve_chunks]
  RAG --> Retr{Retrieval_cache}
  Retr -->|miss| Vec[(Vector_DB)]
  RAG --> LLM[Generate]
  LLM --> Store[Store_semantic_entry]
```

## Design choices

| Choice | Prefer when | Trade-off |
| --- | --- | --- |
| Exact-match cache | Identical repeated prompts | Lower hit rate |
| Semantic cache (embed query) | Paraphrased FAQs | False hits; need similarity threshold + tenant scope |
| Short TTL for tools | Fast-changing data | More origin load |
| Cache-aside | Simple app logic | Stampede risk—use singleflight |
| Write-through on index | Stronger freshness | Slower writes |

## Safety rules

- **Never share cache entries across tenants.**
- Do not cache responses that included **PII-specific** tool data in a global FAQ cache.
- Invalidate on **policy/prompt version** bumps and **index generation** changes.
- Prefer caching **retrieval IDs** over raw chunks if chunks are large.

## Related topics

- [RAG](../03-knowledge/rag.md)
- [CDC reindexing](../03-knowledge/cdc-reindexing.md)
- [Rate limiter](rate-limiter.md)
- [Queues, failure & cost](../05-operations/queues-failure-cost.md)

## Production checklist

- [ ] Tenant (and user when needed) in every cache key
- [ ] Model/prompt/index versions in keys
- [ ] TTLs matched to data volatility
- [ ] Invalidation path for doc updates (tie to CDC)
- [ ] Metrics: hit rate, latency saved, cost saved, stale-serve incidents
