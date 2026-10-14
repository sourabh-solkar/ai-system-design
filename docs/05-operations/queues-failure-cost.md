# Queues, Failure Design & Cost

Production agents need **queues** for spikes, **failure policies** for flaky LLMs/tools, and **cost controls** so intelligence does not become an unbounded bill.

## Queues & backpressure

```mermaid
flowchart LR
  API[Chat_API] --> Q[Task_queue]
  Q --> Workers[Workers]
  Workers --> LLM[LLM]
  Workers --> Tools
  Q --> Depth[Depth_metric]
  Depth --> AS[Autoscaler]
  Depth --> BP{Too_deep}
  BP -->|yes| Shed[Shed_or_429_or_degrade]
```

| Pattern | Use |
| --- | --- |
| Request queue | Absorb spikes; fair scheduling per tenant |
| Concurrency limiter | Cap in-flight LLM calls |
| Load shedding | Return 503/429 when hopelessly behind |
| Priority lanes | Paying tenants / HITL resumes first |
| Dead-letter queue | Poison messages for later replay |

Prefer **backpressure** over unbounded retries that amplify outages.

## Failure design

```mermaid
flowchart TD
  Call[LLM_or_tool_call] --> Res{Result}
  Res -->|ok| Cont[Continue]
  Res -->|timeout| Retry[Retry_backoff_idempotent]
  Res -->|429| Fallback[Fallback_model_or_queue]
  Res -->|5xx| CB{Circuit_open}
  CB -->|yes| Degrade[Degraded_mode]
  CB -->|no| Retry
  Retry -->|exhausted| UserErr[User_safe_error]
```

| Failure | Response |
| --- | --- |
| LLM timeout | Retry once with shorter max tokens; else fallback model |
| Provider 429 | Exponential backoff; route to secondary; queue |
| Tool timeout | Retry read tools; **do not** blind-retry writes without idempotency |
| Partial tool success | Checkpoint; compensate or inform user |
| Guardrail block | Canned refusal; do not loop forever |

**Circuit breaker:** after N failures, stop calling dependency for T seconds; agent uses cached FAQ or honest degradation.

## Cost controls

| Control | Mechanism |
| --- | --- |
| Per-tenant budget | Soft warn → hard stop |
| Per-turn token cap | Truncate context; stop loops |
| Model routing | Cheap default, escalate rarely |
| Caching | Semantic + embedding + tool GET cache |
| Max tool loops | Hard cap (e.g. 8) |
| Kill switch | Feature flag disable expensive tools/models |

Track **$/successful task**, not only $/token—cheap wrong answers still waste retries.

## Worked example: Acme Support Agent

Spike of 10× traffic on Black Friday:

1. Queue depth rises; workers scale 10→80.  
2. Large-model RPM saturated → router sends FAQ intent to small model; complex intents wait in priority queue max 15s then degrade.  
3. Orders API circuit opens → agent answers policy questions only; order status: “temporarily unavailable.”  
4. Tenant `mega-corp` hits daily $ budget → 429 with upgrade path; other tenants unaffected.  
5. Refund tool remains protected by idempotency keys during retries.

## Design choices

| Choice | Prefer when | Trade-off |
| --- | --- | --- |
| Sync only, no queue | Low, steady traffic | Poor spike behavior |
| Queue every turn | Variable LLM latency | Slightly higher p50 latency |
| Aggressive retries | Idempotent reads | Can melt dependencies |
| Fail fast | User prefers quick error | Fewer eventual successes |

## Related topics

- [Rate limiter](../01-edge-and-platform/rate-limiter.md)
- [Multi-model routing](../04-models-and-control/multi-model-routing.md)
- [Orchestration](../02-agent-core/orchestration-and-workflows.md)
- [Scaling](scaling-agentic-systems.md)
- [Observability](observability.md)

## Production checklist

- [ ] Queue + worker path for overload and long jobs
- [ ] Idempotent writes; bounded retries; circuit breakers
- [ ] Documented degraded modes
- [ ] Tenant and global cost budgets with kill switches
- [ ] Dashboards: queue depth, retry rate, $/tenant, fallback rate
