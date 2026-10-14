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

- [ ] Limits at edge (user/tenant/IP) and outbound (LLM/tools)
- [ ] Account for amplification (messages → LLM calls)
- [ ] Clear 429 + Retry-After + remaining quota headers
- [ ] Runaway loop caps inside the agent
- [ ] Budget-based throttles, not only request counts
