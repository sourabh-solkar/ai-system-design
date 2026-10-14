# RAG (Retrieval-Augmented Generation)

RAG gives the model **grounded facts** from your corpus at request time: retrieve relevant chunks → stuff into context → generate. For agents, RAG is often exposed as a **search tool** or run automatically before reasoning.

## Why not “put all docs in the prompt”?

- Docs exceed the context window.
- Freshness: docs change; prompts do not.
- Tenancy: each customer sees only their corpus.
- Cost: retrieving 4 chunks beats shipping 2M tokens.

## Pipeline

```mermaid
flowchart LR
  subgraph offline [Offline_index]
    Docs[Documents] --> Chunk[Chunk]
    Chunk --> Embed[Embed]
    Embed --> Vec[(Vector_DB)]
  end
  subgraph online [Online_query]
    Q[User_or_agent_query] --> QE[Optional_query_rewrite]
    QE --> Search[Hybrid_search]
    Search --> Vec
    Search --> Rerank[Rerank]
    Rerank --> Prompt[Add_to_context]
    Prompt --> LLM[Generate]
  end
```

## Chunking & metadata

| Concern | Guidance |
| --- | --- |
| Chunk size | 200–800 tokens typical; keep semantic units (sections) |
| Overlap | 10–20% to avoid boundary cuts |
| Metadata | `tenant_id`, `doc_id`, `section`, `acl`, `updated_at`, `version` |
| Parent-child | Retrieve small chunks, return parent section for context |

## Retrieval quality knobs

| Technique | Purpose |
| --- | --- |
| Hybrid (BM25 + vectors) | Keywords (order IDs) + semantics |
| Metadata filters | Tenant, product, language |
| Reranker | Precision on top-k |
| Query rewrite / HyDE | Better recall for vague questions |
| Citations | Force model to cite chunk IDs |

## Worked example: Acme Support Agent

1. Offline: help center markdown → chunk by H2 → embed → upsert with `tenant_id=acme`.  
2. Online: user asks return window → hybrid search top 20 → rerank to 4 → generate with “cite doc_id”.  
3. Agent tool `search_help(query)` wraps the same pipeline so multi-step plans can retrieve mid-loop.  
4. Orders are **not** in RAG—they come from `get_order` tool (mutable source of truth).

```mermaid
sequenceDiagram
  participant Agent
  participant RAG
  participant Vec as Vector_DB
  participant LLM

  Agent->>RAG: search_help_return_policy
  RAG->>Vec: hybrid_filter_tenant
  Vec-->>RAG: chunks
  RAG->>RAG: rerank
  RAG-->>Agent: chunks_plus_citations
  Agent->>LLM: answer_with_citations
```

## Design choices

| Choice | Prefer when | Trade-off |
| --- | --- | --- |
| Always-on RAG each turn | Doc-heavy FAQ bots | Extra latency |
| RAG as a tool | Agent decides when to search | Model may skip search |
| GraphRAG / knowledge graph | Highly relational knowledge | Build cost |
| Long-context only (no RAG) | Small stable corpus | Cost; weak tenancy|

## Failure modes

- Hallucinated citations → require groundedness eval.
- Wrong tenant chunks → catastrophic leak (filter in query always).
- Stale chunks → tie to [CDC reindexing](cdc-reindexing.md).
- Retrieval noise → model distracted; tighten rerank / fewer chunks.

## Related topics

- [Vector databases](vector-databases.md)
- [CDC reindexing](cdc-reindexing.md)
- [Context management](../02-agent-core/context-management.md)
- [Evals](../05-operations/evals-and-quality.md)

## Production checklist

- [ ] Tenant (and ACL) filters on every query
- [ ] Hybrid search + rerank for production quality
- [ ] Chunk/metadata strategy documented
- [ ] Citations or groundedness checks
- [ ] Eval set: faithfulness, retrieval recall@k
