# CDC Events & Selective Reindexing

**CDC (Change Data Capture)** streams database/document changes as events. For RAG, CDC lets you **reindex only what changed** instead of rebuilding the whole corpus nightly.

## Why it matters

- Help centers and product catalogs change constantly.
- Full re-embed is slow and expensive.
- Stale vectors cause wrong agent answers (and erode trust).

## Pipeline

```mermaid
flowchart LR
  Source[(Docs_DB_or_CMS)] --> CDC[CDC_connector]
  CDC --> Bus[Event_bus_Kafka]
  Bus --> Worker[Index_worker]
  Worker --> Chunk[Rechunk]
  Chunk --> Embed[Embed]
  Embed --> Vec[(Vector_DB)]
  Worker --> CacheInv[Invalidate_caches]
```

## Event types

| Event | Indexer action |
| --- | --- |
| `doc.created` | Chunk → embed → upsert |
| `doc.updated` | Delete old chunks for `doc_id` → rechunk → upsert |
| `doc.deleted` | Delete all vectors with `doc_id` |
| `acl.updated` | Update metadata or reindex if ACL stored per chunk |
| `tenant.deleted` | Purge namespace / filter delete |

## Selective reindex algorithm

```mermaid
flowchart TD
  Ev[CDC_event] --> Idem{Seen_event_id}
  Idem -->|yes| Skip[Skip]
  Idem -->|no| Lock[Lock_doc_id]
  Lock --> Del[Delete_vectors_by_doc_id]
  Del --> Build[Fetch_latest_doc_body]
  Build --> Upsert[Chunk_embed_upsert]
  Upsert --> Gen[Bump_index_generation_optional]
  Gen --> Done[Commit_offset]
```

Use **event ids / offsets** for at-least-once CDC: idempotent deletes+upserts prevent duplicates.

## Worked example: Acme Support Agent

1. Author updates `returns.md` in CMS.  
2. CDC emits `doc.updated {doc_id:returns, tenant:acme, version:17}`.  
3. Worker deletes vectors `doc_id=returns`, embeds new chunks with `version:17`.  
4. Retrieval cache keys include `index_gen` or `doc_version` → old cached answers miss.  
5. Agent asking about returns now sees 30-day window, not 14-day.

Partial failure: if embed fails mid-doc, retry whole doc transactionally (don’t leave half old / half new without a version fence).

## Design choices

| Choice | Prefer when | Trade-off |
| --- | --- | --- |
| CDC streaming | Near-real-time freshness | Ops complexity |
| Nightly full rebuild | Small corpora | Stale daytime answers |
| Queue per tenant | Isolate noisy tenants | More consumers |
| Soft-delete + TTL purge | Undo support | Temporary storage bloat |

## Consistency notes

- Readers may see brief gaps between delete and upsert → prefer **versioned upserts** then delete old version, or blue/green collection swap for big changes.
- Ordering: process per `doc_id` **serially** so out-of-order updates don’t apply stale bodies.

## Related topics

- [RAG](rag.md)
- [Vector databases](vector-databases.md)
- [Caching](../01-edge-and-platform/caching.md)
- [Observability](../05-operations/observability.md)

## Production checklist

- [ ] CDC covers create/update/delete/ACL
- [ ] Idempotent workers with per-doc ordering
- [ ] Cache invalidation tied to index versions
- [ ] Lag metric (event time → searchable)
- [ ] Replay procedure for poison messages / missed events
