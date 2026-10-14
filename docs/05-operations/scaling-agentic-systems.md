# Scaling Agentic Systems

Scaling agents is multi-dimensional: **concurrent streams**, **LLM tokens**, **tool QPS**, **vector search**, and **cost**. CPU autoscaling alone is not enough—the bottleneck is often the model provider or a downstream API.

## Dimensions

```mermaid
flowchart TB
  Load[Incoming_load] --> Conn[SSE_connections]
  Load --> Turns[Turns_per_sec]
  Turns --> LLM[LLM_TPM_RPM]
  Turns --> Tools[Tool_QPS]
  Turns --> RAG[Vector_QPS]
  LLM --> Cost[Dollar_burn]
```

| Dimension | Scale lever |
| --- | --- |
| Connections | More streamer pods; tune LB; externalize sessions |
| CPU/RAM | HPA on pods; avoid huge sync tool fan-out |
| LLM quota | Multi-provider; queues; smaller models; cache |
| Tools | Bulkheads, caches, read replicas |
| Vector DB | Shard/replicate; over-fetch carefully |
| HITL | Scale reviewer staffing or tighten auto policies |

## Horizontal scale pattern

```mermaid
flowchart LR
  GW[Gateway] --> API[Stateless_API]
  API --> Redis[(Shared_state)]
  API --> Q[Queue]
  Q --> W1[Worker]
  Q --> W2[Worker]
  W1 --> LLM[Model_API]
  W2 --> LLM
```

Rules of thumb:

- Keep **API/workers stateless**; state in Redis/DB/workflow engine.
- Autoscale workers on **queue depth** and **LLM concurrency slots**, not only CPU.
- Enforce **max in-flight LLM calls** per pod (provider sockets + memory).

## Worked example: Acme Support Agent

From [requirements & load](../00-foundations/requirements-and-load.md): ~418 LLM calls/s peak.

- Provider account limit: 200 RPM on large model → **must** route FAQs to small model + queue overflow.  
- Autoscale workers 4→40 on queue depth &gt; 200.  
- Vector DB read replicas for search; indexer separate so reindex spikes do not steal query capacity.  
- Circuit-break `get_order` if error rate &gt; 10%; agent answers with “orders temporarily unavailable.”

## Design choices

| Choice | Prefer when | Trade-off |
| --- | --- | --- |
| Sync scale-out only | Short turns | Fails under provider lag |
| Queue-based workers | Spiky traffic | Extra latency |
| Per-tenant concurrency caps | Multi-tenant SaaS | Complexity |
| Regional deploy | Latency / residency | Multi-region state harder |

## Capacity planning loop

1. Measure real amplification (msgs → LLM/tools).  
2. Set concurrency limits.  
3. Load-test with realistic tool latencies.  
4. Add caching and routing before buying more quota.  
5. Revisit after each major prompt change (behavior changes load!).

## Related topics

- [Requirements & load](../00-foundations/requirements-and-load.md)
- [Caching](../01-edge-and-platform/caching.md)
- [Multi-model routing](../04-models-and-control/multi-model-routing.md)
- [Queues, failure & cost](queues-failure-cost.md)

## Production checklist

- [ ] Shared session/checkpoint store for horizontal scale
- [ ] Autoscaling on queue depth + LLM slots
- [ ] Per-dependency bulkheads
- [ ] Load tests include tools and RAG
- [ ] Cost caps and tenant fairness controls
