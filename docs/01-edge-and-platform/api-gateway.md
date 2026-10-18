# API Gateway

The API gateway is the **front door**: auth, routing, rate limits, request shaping, and often protocol translation (HTTP ↔ SSE) before traffic hits the agent runtime.

## Why it matters

Centralizing cross-cutting concerns avoids every agent service re-implementing JWT validation, CORS, quotas, and WAF rules. For agents it is also where you **terminate client streams** and fan out to internal services.

## Where it sits

```mermaid
flowchart TB
  Client --> GW[API_Gateway]
  GW --> Auth[Auth]
  GW --> RL[RateLimit]
  GW --> WAF[WAF_bot_filter]
  GW --> Chat[Agent_chat_service]
  GW --> Admin[Admin_HITL_API]
  GW --> Health[Health_metrics]
```

## Responsibilities vs leave to the agent

| At gateway | At agent runtime |
| --- | --- |
| TLS termination | Prompt assembly, tool loops |
| JWT / API key validation | Business AuthZ on tools |
| Global and per-tenant rate limits | Per-tool bulkheads |
| Route `/v1/chat`, `/v1/threads` | Orchestration, RAG, LLM calls |
| Request size limits | Context window management |
| Basic WAF / bot scoring | Guardrails, output filters |

**Note:** An [ALB](load-balancer.md#can-alb-authenticate-and-rate-limit) can also do **Cognito/OIDC login** and **coarse rate limits via WAF**. That does not replace a gateway for machine JWT/API keys and per-tenant quotas—use ALB for L7 routing (+ optional user auth/WAF); use the gateway when API policy is the product.

## Worked example: Acme Support Agent

Routes:

| Path | Backend | Notes |
| --- | --- | --- |
| `POST /v1/chat` | Agent service | Starts or continues turn; returns `thread_id` |
| `GET /v1/chat/{id}/events` | Agent service | SSE token + tool events |
| `POST /v1/approvals/{id}` | HITL service | Human approve/deny |
| `GET /v1/threads` | Session API | List user threads |

Gateway enforces:

- Max body 256 KB (stop prompt stuffing via huge pastes at the edge)
- Per-user 60 req/min; per-tenant 5k req/min
- Strip hop-by-hop headers; inject `X-Request-Id`, `X-Tenant-Id` from claims

```mermaid
sequenceDiagram
  participant App
  participant GW as API_Gateway
  participant Agent

  App->>GW: POST_/v1/chat
  GW->>GW: Auth_rate_limit_validate
  GW->>Agent: Forward_with_request_id
  Agent-->>GW: thread_id
  App->>GW: GET_SSE_events
  GW->>Agent: Proxy_stream
  Agent-->>App: token_events
```

## Design choices

| Choice | Prefer when | Trade-off |
| --- | --- | --- |
| Shared gateway (Kong, Envoy, AWS API GW) | Many services, central policy | Operational complexity |
| BFF (Backend-for-frontend) | Mobile vs web need different shapes | Duplication risk |
| Gateway aggregates RAG+LLM | Ultra-simple demos | Couples edge to agent logic—avoid in prod |
| Separate stream gateway | Very high SSE fan-out | Two entry points to secure |

## Related topics

- [Authentication](authentication.md)
- [Rate limiter](rate-limiter.md)
- [Load balancer](load-balancer.md)
- [Realtime SSE & polling](realtime-sse-polling.md)

## Production checklist

- [ ] All public agent traffic enters through the gateway
- [ ] Auth + rate limits + request size limits enabled
- [ ] Request IDs propagated to traces
- [ ] Streaming routes configured (buffering disabled where needed)
- [ ] Versioned APIs (`/v1`) and clear error contracts
