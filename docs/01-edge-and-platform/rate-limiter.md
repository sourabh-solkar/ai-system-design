# Rate Limiter

A rate limiter caps how often clients (and sometimes internal components) can call the system. For agents you rate-limit **users**, **tenants**, and **outbound LLM/tool calls** so one noisy neighbor cannot exhaust budget or provider quotas.

## Why it matters

- LLM APIs have hard RPM/TPM limits.
- Each user message may trigger multiple LLM + tool calls (amplification).
- Abuse (scraping, prompt spam) is expensive even before it is malicious.

## Where it sits

```mermaid
flowchart LR
  User --> GW[API_Gateway_RL]
  GW --> Agent
  Agent --> LLMR[LLM_outbound_RL]
  Agent --> ToolR[Tool_bulkhead_RL]
  LLMR --> Provider[Model_provider]
  ToolR --> APIs[Business_APIs]
```

## Common algorithms

| Algorithm | Idea | Pros | Cons |
| --- | --- | --- | --- |
| Token bucket | Tokens refill over time; burst allowed | Smooth + bursts | Need distributed store for multi-node |
| Leaky bucket | Steady outflow | Smooth load | Less burst-friendly |
| Fixed window | N requests per minute | Simple | Boundary burst (2N at edge) |
| Sliding window | Smoother than fixed | Fairer | Slightly more state |

## How counters are stored (in-memory key–value)

Rate limiting is a **hot path**: every request (or every few ms) must check and update a counter. That state lives almost exclusively in **RAM**, not on disk.

| Why RAM | Why not disk |
| --- | --- |
| Sub-millisecond read/increment | Disk/SSD latency is orders of magnitude slower |
| Huge QPS at the gateway | Disk cannot keep up with real-time web/API volume |
| Simple atomic updates | DB writes would become the bottleneck |

**Shape:** a **key–value** map.

| Piece | Example | Meaning |
| --- | --- | --- |
| **Key** | `rl:ip:203.0.113.4` or `rl:user:u_99:msg` | Who is being limited |
| **Value** | count `17`, or tokens left `3`, plus window metadata | How much they have used / have left |
| **TTL / window** | 60 seconds | After the period, counter **resets** (or tokens refill) |

```mermaid
flowchart LR
  Req[Request] --> Key["Build_key e.g. IP_or_user"]
  Key --> Mem[(In_memory_store_RAM)]
  Mem --> Check{Under_limit}
  Check -->|yes| Inc[Increment_or_consume_token]
  Inc --> Allow[Allow]
  Check -->|no| Deny[429]
  Mem --> TTL[Window_ends_reset_or_refill]
```

**Fixed-window mental model (matches “count + reset”):**

1. Key = client identity (often IP for anonymous traffic).  
2. Value = request count in the current window.  
3. Each allow → `count++`.  
4. When the window ends (e.g. every 1 minute) → count goes back to `0` (TTL expiry on the key).

**Nuances (important in production)**

| Nuance | Detail |
| --- | --- |
| Key is not only IP | Also **user id**, **tenant id**, **API key**, route—IP alone is weak (NAT, mobile carriers share IPs; users move IPs) |
| “In-memory” ≠ only one process | Multi-pod gateways use **Redis** (or similar)—still RAM, but **shared** so all instances see the same counters |
| Process-local RAM only | Each pod has its own map → effective limit ≈ `N × limit` (too loose). Fine for demos, bad for Acme at scale |
| Not only fixed reset | **Token bucket** refills continuously; **sliding window** keeps weighted history—same KV idea, different value shape |
| Durability | If Redis restarts, counts may reset → brief extra allowance. Acceptable for rate limits; do not store money/ledger this way |

Acme example keys:

```text
rl:tenant:acme:msg:2026-04-14T12:05   →  42    (fixed window per minute)
rl:user:u_123:msg                     →  11    (TTL 60s)
rl:ip:203.0.113.4:unauth               →  98    (bot protection)
rl:outbound:llm:tpm                    →  tokens remaining
```

## Dimensions to limit

| Key | Example | Protects |
| --- | --- | --- |
| Per user | 60 messages/min | Fairness |
| Per tenant | 5k messages/min | Noisy enterprise |
| Per IP | 100/min unauthenticated | Bot floods |
| Per agent turn | Max 10 tool loops | Runaway ReAct |
| Outbound TPM | Match provider quota | 429 storms |
| Cost budget | $X per tenant/day | Bill shock |

## Worked example: Acme Support Agent

Amplification: 1 user message → 2 LLM calls + 2 tools average.

- Gateway: 30 user messages/min/user.
- Effective LLM load ≈ 60 calls/min/user → still within provider allotment.
- Soft limit: if tenant burns 80% of daily token budget, route to smaller model; at 100% return `429` with `Retry-After`.
- Tool `refund`: separate limit 10/min/user to stop loops from spamming refunds.

```mermaid
flowchart TD
  Msg[User_message] --> GWCheck{Gateway_RL_OK}
  GWCheck -->|no| Reject[429]
  GWCheck -->|yes| Agent[Agent_loop]
  Agent --> LoopCheck{Tool_loop_under_cap}
  LoopCheck -->|no| Stop[Stop_and_ask_user]
  LoopCheck -->|yes| OutRL{Outbound_LLM_RL}
  OutRL -->|no| Queue[Queue_or_fallback_model]
  OutRL -->|yes| Call[Call_LLM]
```

## Design choices

| Choice | Prefer when | Trade-off |
| --- | --- | --- |
| Redis token bucket | Multi-instance gateway | Redis dependency |
| Envoy/local rate limit | Edge enforcement | Coarser keys |
| Queue instead of reject | Spiky but eventually processable | Latency grows |
| Hard reject 429 | Hard cost caps | Worse UX |

## Related topics

- [Requirements & load](../00-foundations/requirements-and-load.md)
- [API gateway](api-gateway.md)
- [Multi-model routing](../04-models-and-control/multi-model-routing.md)
- [Queues, failure & cost](../05-operations/queues-failure-cost.md)

## Production checklist

- [ ] Counters in RAM (local or Redis)—not a disk DB on the hot path
- [ ] Keys include user/tenant (not IP-only) where identity exists
- [ ] Shared store if more than one gateway/agent instance
- [ ] Limits at edge (user/tenant/IP) and outbound (LLM/tools)
- [ ] Account for amplification (messages → LLM calls)
- [ ] Clear 429 + Retry-After + remaining quota headers
- [ ] Runaway loop caps inside the agent
- [ ] Budget-based throttles, not only request counts
