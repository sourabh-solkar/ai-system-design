# Requirements & Load Calculation

Before drawing boxes, lock **what** the agent must do (functional) and **how well** it must do it (non-functional). Then turn traffic and latency into **capacity numbers** you can size for.

## Functional vs non-functional

| Type | Question | Support-agent examples |
| --- | --- | --- |
| Functional | What can the system do? | Answer FAQs, look up orders, issue refunds under $50, escalate above $50 |
| Non-functional (NFR) | How well? How reliably? | p95 first token &lt; 1.5s, 99.9% availability, tenant isolation, $0.05/conversation budget |

Typical NFRs for agentic systems:

- **Latency** — time to first token (TTFT), time to final answer, tool round-trips
- **Throughput** — concurrent sessions, messages/sec, tool calls/sec
- **Availability** — uptime SLO; degrade gracefully when LLM vendor is down
- **Cost** — $/1k tokens, $/conversation, embedding spend
- **Safety** — refusal rate, injection resistance, auditability
- **Consistency** — session resume after reconnect; memory freshness

## Where this sits

```mermaid
flowchart TD
  Product[Product_goals] --> FR[Functional_requirements]
  Product --> NFR[Non_functional_requirements]
  NFR --> Load[Load_and_capacity_model]
  Load --> Sizing[Instance_and_queue_sizing]
  FR --> Design[Architecture_choices]
  Sizing --> Design
```

## Worked example: Acme Support Agent

**Functional**

- Chat over SSE; resume thread after refresh
- RAG over help center + order APIs via tools
- Auto-refund ≤ $50; HITL for larger refunds

**Non-functional (targets)**

| Metric | Target |
| --- | --- |
| Peak concurrent chats | 5,000 |
| Avg messages / chat / min | 2 (user + agent turns mixed) |
| Peak messages/sec | ~170 |
| Avg LLM calls / user message | 2 (plan + answer) + 0.5 tool loops |
| p95 TTFT | 1.5s |
| Max agent wall time | 60s then checkpoint/queue |
| Monthly token budget | $40k |

### How to calculate load

1. **QPS (messages)**  
   `peak_concurrent × msgs_per_user_per_sec`  
   `5000 × (2/60) ≈ 167 msg/s`

2. **LLM calls/sec**  
   `msg_qps × llm_calls_per_msg`  
   `167 × 2.5 ≈ 418 LLM calls/s`

3. **Tokens/sec (rough)**  
   Assume 800 input + 300 output tokens average per LLM call:  
   `418 × 1100 ≈ 460k tokens/s` at peak (usually much spikier than average—use peak, not mean).

4. **What to do with that information**

| Number | Action |
| --- | --- |
| Msg QPS | Size API gateway / agent workers; decide sticky vs shared session store |
| LLM calls/s | Provider rate limits, multi-model fallback, request queue + backpressure |
| Tokens/s | Cost forecast; cache prompts/RAG; route easy traffic to small models |
| Concurrent SSE | Connection limits on LB/gateway; horizontal scale of streamers |
| Tool QPS | Downstream API capacity; bulkheads so one tool cannot melt orders DB |
| p95 latency | Budget: gateway 20ms + RAG 100ms + LLM TTFT 800ms + tools … |

```mermaid
flowchart LR
  PeakUsers[Peak_concurrent_users] --> MsgQPS[Message_QPS]
  MsgQPS --> LLMQPS[LLM_calls_per_sec]
  LLMQPS --> Tokens[Tokens_and_cost]
  LLMQPS --> RateLimits[Provider_rate_limits]
  MsgQPS --> Workers[Worker_and_SSE_capacity]
  Tokens --> Cache[Caching_and_routing]
```

## Design choices

| Choice | Prefer when | Trade-off |
| --- | --- | --- |
| Sync request + SSE | Interactive chat under ~60s | Harder to survive worker death mid-run |
| Queue + worker + resume | Long tool chains, batch jobs | More moving parts; need session IDs |
| Over-provision LLM quota | Strict latency SLO | Cost |
| Aggressive caching | Stable docs / identical FAQs | Stale answers if TTL too long |

## Related topics

- [Caching](../01-edge-and-platform/caching.md) — cut token and RAG load
- [Rate limiter](../01-edge-and-platform/rate-limiter.md) — protect yourself and providers
- [Scaling](../05-operations/scaling-agentic-systems.md) — turn load model into scale-out
- [Queues, failure & cost](../05-operations/queues-failure-cost.md) — backpressure and budgets

## Production checklist

- [ ] Written FRs and NFRs with numeric SLOs
- [ ] Peak and average load model (msgs, LLM calls, tokens, tools)
- [ ] Capacity mapped to workers, queues, DB, vector DB, provider limits
- [ ] Cost envelope and kill-switches when over budget
- [ ] Degradation plan when LLM or tools are unavailable
