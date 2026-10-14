# Deployment

Deploying agentic systems means shipping **stateless (or checkpointed) workers**, model/prompt configs, RAG indexes, and edge config—without dropping in-flight SSE turns or double-charging tools.

## What you deploy

| Artifact | Notes |
| --- | --- |
| Agent service images | Runtime + graph code |
| Prompt / policy packs | Versioned; feature-flagged |
| Tool / MCP config | Allowlists, endpoints |
| Index workers | CDC consumers |
| Gateway / rate-limit config | Edge |
| Eval suite version | Linked to release |

## Deployment topologies

```mermaid
flowchart TB
  subgraph edge [Edge]
    LB[LB]
    GW[Gateway]
  end
  subgraph compute [Compute]
    API[Chat_API_pods]
    Worker[Async_workers]
    Indexer[Index_workers]
  end
  subgraph data [Data]
    Redis[(Sessions_checkpoints)]
    Vec[(Vector_DB)]
    Q[(Job_queue)]
  end
  LB --> GW --> API
  API --> Redis
  API --> Q
  Q --> Worker
  Worker --> Redis
  Indexer --> Vec
```

## Rolling out safely

```mermaid
flowchart LR
  Build[Build_and_eval] --> Canary[Canary_5pct]
  Canary --> Bake[Bake_and_watch]
  Bake --> Full[Full_rollout]
  Bake -->|regress| Rollback[Rollback_prompt_or_image]
```

Agent-specific tips:

- **Connection draining** for SSE: stop new streams; let old finish or checkpoint + reconnect.
- **Pin prompt version** in session so mid-conversation rollout does not change personality mid-thread (or accept and log version per turn).
- **Idempotent tools** so retries on deploy do not double refund.
- **Separate** deploy of indexer vs chat API when index format changes (compat window).

## Worked example: Acme Support Agent

1. CI runs unit + golden evals.  
2. Deploy canary pods with `PROMPT_BUNDLE=2026-04-14`.  
3. Sticky or checkpointed sessions: new threads canary; old threads stay on previous bundle until done.  
4. Metrics: task success, refund tool errors, cost/turn.  
5. Promote or auto-rollback on SLO burn.

## Design choices

| Choice | Prefer when | Trade-off |
| --- | --- | --- |
| Blue/green | Rare big bang changes | Double capacity briefly |
| Canary | Continuous prompt iteration | Need good metrics |
| Feature flags for prompts | Instant kill-switch | Flag debt |
| GitOps | Auditability | Learning curve |

## Related topics

- [Load balancer](../01-edge-and-platform/load-balancer.md)
- [Orchestration](../02-agent-core/orchestration-and-workflows.md)
- [Evals](evals-and-quality.md)
- [Scaling](scaling-agentic-systems.md)

## Production checklist

- [ ] Health/readiness probes and draining for streams
- [ ] Checkpoint-safe deploys (no lost turns)
- [ ] Prompt/model versioning + rollback
- [ ] Eval gate before prod
- [ ] Runbooks for provider outage and bad prompt release
