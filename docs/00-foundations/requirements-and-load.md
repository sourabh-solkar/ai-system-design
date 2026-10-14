# Requirements & Load Calculation

Before drawing boxes, lock **what** the agent must do (functional) and **how well** it must do it (non-functional). Then turn traffic and latency into **capacity numbers** you can size for.

## Functional vs non-functional

| Type | Question | Support-agent examples |
| --- | --- | --- |
| Functional | What can the system do? | Answer FAQs, look up orders, issue refunds under $50, escalate above $50 |
| Non-functional (NFR) | How well? How reliably? | p95 first token &lt; 1.5s, 99.9% availability, tenant isolation, $0.05/conversation budget |

Typical NFRs for agentic systems:

| NFR | Meaning for an agent | Example target |
| --- | --- | --- |
| **Latency** | How fast the user sees feedback | p95 TTFT &lt; 1.5s; p95 final answer &lt; 15s for FAQ |
| **Throughput** | How much traffic you can handle | 5,000 concurrent chats; 170 msg/s |
| **Availability** | How often the service is usable | 99.9% uptime; degrade when LLM vendor is down |
| **Cost** | Spend envelope | $0.05/conversation; $40k/month token budget |
| **Safety** | Guardrails and abuse resistance | Refusal rate, injection resistance, auditability |
| **Consistency** | Correct resume and freshness | Session resume after reconnect; memory/RAG freshness |

NFRs must be **numbers**, not vibes: “fast” → `p95 TTFT < 1.5s`.

### Latency percentiles (p50, p95, p99)

A **percentile** answers: “How slow are the worst X% of requests?”

**p95 (95th percentile)** = sort all request latencies from fastest to slowest; p95 is the value where **95% of requests are at or under that latency** and **5% are slower** (the tail).

Example — 100 chats ranked by time-to-first-token (TTFT):

| Rank | TTFT | Meaning |
| --- | --- | --- |
| 1 (fastest) | 0.3s | Best case |
| 50 | 0.8s | **p50** (median) — typical user |
| 95 | **1.5s** | **p95** — 95 users ≤ 1.5s; 5 wait longer |
| 99 | 4s | **p99** — only 1% worse |
| 100 (slowest) | 12s | Worst outlier |

```mermaid
flowchart LR
  Samples[Record_latency_per_request] --> Sort[Sort_ascending]
  Sort --> P50[p50_median]
  Sort --> P95[p95_tail_UX]
  Sort --> P99[p99_strict_SLO]
```

**How to calculate p95 in practice**

1. Record latency for each request (e.g. TTFT in ms) over a window (5 min / 1 hour / day).
2. Sort values ascending.
3. Take the value at about the `0.95 × N`th sample (metrics systems do this via histograms).

With few samples percentiles are noisy—use production volume (Prometheus, Datadog, CloudWatch, etc.).

**Why p95 instead of average?**

Average hides pain:

| Mix | Average | p95 | What users feel |
| --- | --- | --- | --- |
| 90 × 0.5s + 10 × 10s | ~1.45s (“fine”) | ~10s | 10% of users are miserable |

For chat agents, people feel the **tail**: cold cache, slow RAG, LLM queueing, slow tools. Design and alert on **p95/p99**, not only the mean.

| Percentile | Use when |
| --- | --- |
| p50 | “Typical” feel — not enough alone |
| p95 | Common product UX SLO |
| p99 | Stricter paths (payments, compliance) |

**TTFT vs full answer:** `p95 TTFT < 1.5s` means first visible token/update is fast. The full agent turn (tools, long answer) can still take 10–60s—that is a separate NFR (e.g. max wall time 60s).

### Where does 1.5s come from?

**1.5s is a chosen product SLO**, not an output of the QPS formulas below. You pick it from UX expectations, then **budget** each hop so the sum fits under p95.

Rough UX guidance for chat first token:

| TTFT | Feel |
| --- | --- |
| &lt; ~1s | Snappy |
| ~1.5–2s | Acceptable |
| &gt; ~3s with no feedback | Feels broken |

Then allocate a **latency budget** (illustrative):

| Step | Budget |
| --- | --- |
| Gateway + auth | ~20ms |
| Input guardrails | ~50ms |
| RAG / retrieve | ~100–200ms |
| LLM time-to-first-token | ~800–1000ms |
| Margin / jitter | leftover |
| **Total** | **≤ 1.5s** |

Example: `20 + 50 + 150 + 900 + 200 ≈ 1320ms` → under 1.5s.

If LLM TTFT alone is often 2s, you **cannot** hit p95 = 1.5s without changing design (smaller model, cache, skip RAG on some intents, stream earlier).

```mermaid
flowchart LR
  UX[UX_expectation] --> SLO["SLO_p95_TTFT_1.5s"]
  SLO --> Budget[Latency_budget_per_hop]
  Budget --> Design[Cache_routing_scale_timeouts]
  Design --> Measure[Measure_real_p95]
  Measure -->|miss| Fix[Fix_tail_or_relax_SLO]
  Measure -->|hit| Keep[Keep_and_alert]
```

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
| p95 latency | Choose UX SLO (e.g. 1.5s TTFT), then budget hops—see [latency percentiles](#latency-percentiles-p50-p95-p99) above |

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
