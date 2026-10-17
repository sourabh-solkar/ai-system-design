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

## Why define SLOs? Who cares?

**SLO (Service Level Objective)** = a production-measurable target over a time window, e.g. “99% of chat turns have TTFT ≤ 1.5s over 30 days.”

We define SLOs because they resolve the conflict between **velocity** (ship features) and **stability** (stay reliable). Without them, product wants to push forever and ops wants to freeze forever. The SLO is the mathematical referee.

### SLA vs SLO vs SLI

| Term | What it is | Audience | If you miss it |
| --- | --- | --- | --- |
| **SLI** | The metric you measure (latency, error rate, uptime) | Engineering | Nothing by itself—just a number |
| **SLO** | Internal target for that metric | Product + eng | Burn error budget; alerts; feature freeze |
| **SLA** | **Contract** the company makes with **customers** | Legal / sales / customer | **Penalties**—credits, refunds, or other compensation |

**SLA (Service Level Agreement)** is a formal promise to customers (often in a contract or enterprise terms). Example: “We guarantee 99.9% monthly uptime for Acme Support Agent.”

If that SLA is **not met**, the company typically owes the customer:

- **Monetary returns** — service credits, refunds, fee reductions
- **Other remedies** — free months, contract extensions, escalation rights, sometimes the right to terminate

```mermaid
flowchart LR
  SLI[SLI_measure] --> SLO[SLO_internal_tighter]
  SLO --> SLA[SLA_customer_contract]
  SLA -->|missed| Penalty[Credits_refunds_other_remedies]
```

**Design rule:** set internal **SLOs stricter than SLAs**. If the SLA is 99.9%, aim the SLO at something like 99.95% so you detect and fix burns **before** you owe customers money.

Acme example:

| Layer | Target |
| --- | --- |
| SLI | Fraction of minutes the chat API is up |
| SLO (internal) | 99.95% monthly availability |
| SLA (customer contract) | 99.9% → miss → service credits on the invoice |

| Who | Why they care |
| --- | --- |
| **Product managers** | Know when the product is “reliable enough”; stop guessing if users are frustrated |
| **SREs / DevOps** | Page only when user experience is actually threatened—fewer false 3 AM alarms |
| **Developers** | Get an **error budget** to take controlled risk (ship, chaos test) while inside budget |
| **Executives** | Avoid over-engineering (99.99% can cost ~10× more than 99.9%) and avoid burning customer SLAs / refunds |

### Error budget (the ultimate “why”)

If the SLO is **99.9%** available, the **error budget** is **0.1%** failure allowed in the window (~43 minutes downtime per 30-day month for a pure availability SLO).

| Error budget state | Engineering priority |
| --- | --- |
| **Full / healthy** | Spend time on new features |
| **Empty / burned** | Freeze feature work; fix reliability, bugs, tech debt until the SLO recovers |

That rule automates the PM-vs-ops tug-of-war: data decides when to speed up or slow down.

### NFRs → SLIs → SLOs

During requirements you often say: “how much downtime is acceptable?” or “how much risk is tolerable?” That is exactly when abstract **NFRs** become concrete **SLOs**—with one nuance for security.

```text
NFR (abstract quality) → SLI (what you measure) → SLO (target ratio over time)
```

Example:

- **NFR:** Checkout / chat must be resilient and fast under load  
- **SLI:** Server response latency (or TTFT)  
- **SLO:** 99% of requests resolve in ≤ 500ms (or TTFT ≤ 1.5s) over a trailing 7- or 30-day window  

| Attribute | NFR | SLO |
| --- | --- | --- |
| Scope | Broad quality (security, maintainability, availability, cost…) | Production-facing reliability/performance thresholds |
| Measurement | Can be subjective, structural, or one-time (e.g. “must be peer-reviewed”) | Continuous ratio: good events / total events |
| Consequence | Fail a design gate or spec | Burn error budget → alerts, freeze, rollback |

**All SLOs are NFRs; not all NFRs are SLOs.**

#### Downtime / availability (classic SLO)

| Step | Example |
| --- | --- |
| NFR | “System must be highly available” |
| Quantify | 0.1% downtime acceptable per 30 days |
| SLO | **99.9% availability** → ~43 min error budget / month |

#### Security (trickier)

Security is an NFR, but not everything becomes a traditional live SLO:

| Kind | Examples | SLO? |
| --- | --- | --- |
| **Static constraints** | AES-256 at rest; GDPR; “no cross-tenant RAG” | **Pass/fail architecture rules**—you do **not** get a 0.1% budget to be non-compliant |
| **Operational security** | “99% of critical patches deployed within 24h”; “95% of suspected malicious logins blocked within 2s” | **Can be SLOs**—measurable workflows over time |

For agentic systems, treat **tenant isolation** and **AuthZ on tools** as static pass/fail; treat **guardrail block latency**, **patch SLAs**, and **injection red-team pass rate in CI** as measurable objectives.

## What parameters do we check? (SLIs)

To evaluate an SLO you measure **SLIs (Service Level Indicators)**—quantifiable production signals. Google SRE’s **Four Golden Signals** are the usual starting set:

| Golden signal | What it measures | Agent example SLI |
| --- | --- | --- |
| **Latency** | Time to serve a request | TTFT; time to final answer; tool round-trip |
| **Traffic** | Demand / load | Messages/sec; concurrent SSE; LLM calls/sec |
| **Errors** | Failed or policy-failed requests | HTTP 5xx; tool failures; guardrail hard-fails; empty RAG when required |
| **Saturation** | How “full” constrained resources are | Worker queue depth; LLM RPM/TPM headroom; DB pool; memory |

Other useful agent SLIs (often tied to NFRs):

| SLI | Typical SLO shape |
| --- | --- |
| Availability / success rate | 99.9% of turns complete without system error |
| Cost per conversation | p50 or monthly budget burn ≤ X |
| Groundedness / task success | Eval or online proxy ≥ threshold (quality NFR) |
| HITL wait time | p95 approval wait ≤ N minutes (ops NFR) |

## When in architecture do we start considering SLOs?

SLOs are not “ops-only.” They shape architecture at **three stages**:

```mermaid
flowchart LR
  Req[1_Requirements_and_design] --> CICD[2_CI_CD_and_canary]
  CICD --> Prod[3_Production_error_budget]
```

| Stage | When | Action |
| --- | --- | --- |
| **1. Requirements & design** | Before code | Map critical user journeys (e.g. “ask order status”, “refund”); set acceptable ranges. **99.99% availability** → multi-region; **p95 TTFT 1.5s** → cache, model routing, timeout budgets |
| **2. CI/CD & testing** | Build / canary / blue-green | Short-window checks: if error rate or latency spikes on canary → auto-rollback |
| **3. Production** | Continuous | Aggregate SLIs over a rolling window (e.g. 30 days); track error-budget burn; alert and freeze when empty |

**Start at the NFR / requirements phase.** That is when you decide what “acceptable” means. Whenever you turn a boundary into a **measurable ratio over time**, you have an SLO. Architecture (regions, queues, caches, HITL, multi-model) exists largely to **make those SLOs affordable**.

## How NFRs impact architecture

Functionality rarely breaks a system by itself. **Failing to architect for NFRs** is what causes production failure. NFRs come in two flavors: **defined** (explicit) and **potential** (implicit).

### Defined (explicit) NFRs

Defined NFRs are quality attributes you deliberately design for—usually with numbers (SLOs). Because you cannot maximize every NFR at once, they force **trade-offs** and structural choices.

**Trade-off dilemma:** high security often adds latency; high availability needs replication, which can weaken strict consistency. Architecture is balancing those compromises on purpose.

| Primary defined NFR | Architectural pressure | Typical components |
| --- | --- | --- |
| **Scalability / availability** | Scale parts independently; survive node/region loss | Microservices or modular services, message queues (Kafka), replicas, multi-AZ/region |
| **Latency** | Cut hops and recompute | Redis/CDN caches, denormalization, edge, smaller models, prompt/RAG cache |
| **Security / compliance** | Deep control of identity and data | API gateway + token validation, zero-trust/network policy, encryption/HSM or KMS, tenant isolation in RAG/tools |
| **Cost** | Cap spend under load | Model routing, queues + shedding, budgets, caching |

Acme agent examples:

| Defined NFR / SLO | Architecture choice it forces |
| --- | --- |
| p95 TTFT ≤ 1.5s | Caching, fast path for FAQs, multi-model routing, latency budgets per hop |
| 5,000 concurrent chats | Stateless API + shared session store; LB least-connections; SSE-aware timeouts |
| 99.9% availability | Checkpoints, multi-AZ workers, LLM provider fallback |
| Tenant isolation | `tenant_id` on every RAG filter and tool AuthZ—not “trust the prompt” |

### Potential (implicit) NFRs

Potential NFRs are **not always written in the PRD**, but the system dies without them—or future growth becomes impossible. Ignore them and you accumulate **architectural debt**.

| Potential NFR | Why it shows up anyway | Architecture mandate |
| --- | --- | --- |
| **Modifiability / maintainability** | Business will pivot; tools and models change | Loose coupling, clean interfaces, hexagonal/ports-adapters so LLM/tools/DB can swap |
| **Observability** | You cannot defend SLOs blind | Correlation IDs, structured logs, metrics, traces on every agent/tool/RAG hop |
| **Deployability** | Must patch and roll back safely | Containers, IaC, automated canary; connection draining for SSE |
| **Operability** | On-call must diagnose tool vs LLM vs RAG | Runbooks, clear ownership, bulkheads per dependency |

```mermaid
flowchart TB
  FR[Functional_requirement] --> Code[Application_code]
  Defined[Defined_NFR_or_SLO] --> Structure[Structural_patterns_scale_cache_security]
  Potential[Potential_NFR] --> Hygiene[Loose_coupling_observability_CI_CD]
  Structure --> Arch[System_architecture]
  Hygiene --> Arch
  Code --> Arch
```

### Architectural spectrum (mapping)

| Requirement type | Example | Lands in |
| --- | --- | --- |
| **Functional** | “As a user, I can ask where my order is” | Application / agent tool code |
| **Defined NFR / SLO** | “Must handle ~170 msg/s with p95 TTFT 1.5s” | Scale-out, queues, caches, model routing |
| **Potential NFR** | “We will add a new MCP tool vendor next year” | Loose coupling, tool interface, allowlists |

**Rule of thumb:** write defined NFRs as SLOs early; treat potential NFRs as **non-negotiable architectural hygiene** even if nobody put them on a slide.

## Where this sits

```mermaid
flowchart TD
  Product[Product_goals] --> FR[Functional_requirements]
  Product --> NFR[Defined_NFRs]
  Product --> Potential[Potential_NFRs]
  NFR --> SLI[SLIs_what_we_measure]
  SLI --> SLO[SLOs_and_error_budget]
  SLO --> Load[Load_and_capacity_model]
  Load --> Sizing[Instance_and_queue_sizing]
  FR --> Design[Architecture_choices]
  SLO --> Design
  Potential --> Design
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
- [Observability](../05-operations/observability.md) — measure SLIs in production
- [Evals & quality](../05-operations/evals-and-quality.md) — quality NFRs that may not be classic SLOs
- [Scaling](../05-operations/scaling-agentic-systems.md) — turn load model into scale-out
- [Queues, failure & cost](../05-operations/queues-failure-cost.md) — backpressure and budgets
- [Deployment](../05-operations/deployment.md) — canary/rollback when SLOs burn on rollout
- [Agent security](../04-models-and-control/agent-security.md) — static security constraints vs operational security SLOs

## Production checklist

- [ ] Written FRs and defined NFRs; NFRs that are ratios-over-time turned into SLOs
- [ ] Potential NFRs listed (observability, deployability, maintainability) even if not in the PRD
- [ ] Major NFR trade-offs recorded (e.g. security vs latency; availability vs consistency)
- [ ] Each critical SLO mapped to concrete architecture choices (cache, queues, multi-region, etc.)
- [ ] SLIs defined (latency, traffic, errors, saturation + agent-specific)
- [ ] Customer SLAs (if any) documented with penalties; internal SLOs set stricter than SLAs
- [ ] Error budget and “feature freeze when empty” rule agreed with product
- [ ] Static security/compliance rules separated from measurable security SLOs
- [ ] Peak and average load model (msgs, LLM calls, tokens, tools)
- [ ] Capacity mapped to workers, queues, DB, vector DB, provider limits
- [ ] Cost envelope and kill-switches when over budget
- [ ] Degradation plan when LLM or tools are unavailable
- [ ] Canary/rollback wired to short-window SLI regressions
