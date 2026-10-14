# Multi-Model Routing

Multi-model routing sends each request (or step) to the **best model** for cost, latency, and quality—plus **fallbacks** when a provider fails.

## Why one model is not enough

| Need | Better fit |
| --- | --- |
| FAQ / classification | Small, fast, cheap |
| Complex reasoning / planning | Large frontier model |
| Code / SQL generation | Code-specialized model |
| Embeddings | Dedicated embedding model |
| Guardrail classify | Small safety classifier |
| Region / data residency | Local or compliant provider |

## Where it sits

```mermaid
flowchart TD
  Turn[Agent_turn] --> Router[Model_router]
  Router --> Small[Small_model]
  Router --> Large[Large_model]
  Router --> Embed[Embed_model]
  Small -->|fail_or_low_conf| Large
  Large -->|429_or_5xx| Fallback[Secondary_provider]
```

## Routing strategies

| Strategy | How | Pros | Cons |
| --- | --- | --- | --- |
| Rules | Intent/regex/length heuristics | Cheap, predictable | Rigid |
| Classifier | Small model picks tier | Adaptive | Extra call |
| Cascade | Try small; escalate if low confidence | Saves money | Latency on hard cases |
| A/B / bandit | Learn optimal route | Optimizes over time | Needs metrics |
| Step-based | Planner=large, extract=small | Fine-grained | More config |

## Worked example: Acme Support Agent

```mermaid
flowchart TD
  Msg[User_message] --> Intent{Intent_classifier}
  Intent -->|faq| S[Small_chat_model]
  Intent -->|order_status| S
  Intent -->|policy_reasoning| L[Large_model]
  Intent -->|refund_decision| L
  S --> Conf{Confidence_OK}
  Conf -->|no| L
  L --> Out[Response]
  S --> Out
```

Budgets:

- Default route: small model (~$0.01/turn).
- Escalation: large model.
- If primary provider RPM exceeded → secondary provider same tier.
- Embeddings always `emb-prod-v3` (never mix versions mid-flight).

## Design choices

| Choice | Prefer when | Trade-off |
| --- | --- | --- |
| Single provider, multiple sizes | Simple ops | Concentration risk |
| Multi-provider | Resilience | Different tool-calling quirks |
| Cascade | Cost-sensitive FAQ heavy traffic | Worst-case latency doubles |
| Fixed large model only | Max quality, low volume | Bill shock |

## Contracts to normalize

Abstract providers behind an interface:

- `chat(messages, tools) → stream`
- Unified error types: `RateLimited`, `ContentFiltered`, `Unavailable`
- Token accounting in one currency for budgets

## Related topics

- [Rate limiter](../01-edge-and-platform/rate-limiter.md)
- [Queues, failure & cost](../05-operations/queues-failure-cost.md)
- [Evals](../05-operations/evals-and-quality.md)
- [Context management](../02-agent-core/context-management.md)

## Production checklist

- [ ] Routing policy documented (rules/cascade)
- [ ] Fallback providers and model tiers
- [ ] Per-route cost and quality metrics
- [ ] Embedding model pinned and versioned
- [ ] Eval gates before changing default routes
