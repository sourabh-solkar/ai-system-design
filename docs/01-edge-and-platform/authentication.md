# Authentication

Authentication answers **who is calling**. For agentic systems you also decide **which tenant**, **what the agent may do as that user**, and **how tools inherit identity**.

## Why it matters

Without strong identity:

- RAG can leak Tenant A's docs to Tenant B
- Tools can refund another customer's order
- Memory stores mix user preferences across accounts

## Where it sits

```mermaid
flowchart LR
  User --> LB[LoadBalancer]
  LB --> GW[APIGateway]
  GW --> Auth[AuthN_AuthZ]
  Auth --> Agent[AgentRuntime]
  Agent --> Tools[Tools_with_user_token]
```

## Concepts

| Concept | Meaning | Agent example |
| --- | --- | --- |
| Authentication (AuthN) | Prove identity | JWT / session cookie after login |
| Authorization (AuthZ) | Allow actions | User role `support_viewer` cannot call `refund` |
| Tenant isolation | Scope data by org | Vector filter `tenant_id = acme` |
| Delegation | Agent acts for user | Tool calls use short-lived user-scoped token |
| Service identity | Service-to-service | Agent → orders API with mTLS + service account |

## Worked example: Acme Support Agent

1. User logs in → IdP issues access token (`sub`, `tenant_id`, `roles`).
2. Gateway validates JWT (signature, expiry, audience).
3. Agent loads session keyed by `tenant_id + user_id + thread_id`.
4. When calling `get_order(order_id)`, tool layer checks order belongs to that user/tenant.
5. `refund` tool requires role `support_agent` or HITL.

```mermaid
sequenceDiagram
  participant User
  participant GW as API_Gateway
  participant IdP
  participant Agent
  participant Orders

  User->>GW: Bearer_JWT + message
  GW->>GW: Validate_JWT
  GW->>Agent: Claims_tenant_user_roles
  Agent->>Orders: get_order with delegated_token
  Orders-->>Agent: Order_if_authorized
```

## Design choices

| Choice | Prefer when | Trade-off |
| --- | --- | --- |
| JWT at gateway | Stateless scale-out | Revocation is harder (use short TTL + denylist) |
| Session store | Need instant logout | Sticky affinity or shared Redis |
| API keys for B2B agents | Machine clients | Rotate keys; never put in prompts |
| Per-tool AuthZ | Dangerous side effects | More policy code |
| Pass user token to tools | Correct row-level security | Token leakage risk—prefer exchange for scoped token |

## Patterns for agents

- **Never put secrets in prompts or tool args that get logged raw.**
- **Authorize at the tool boundary**, not only in the LLM prompt (“you must not refund…”).
- **Propagate `tenant_id` into RAG metadata filters** always.
- **Separate human identity from agent service identity**; audit both.

## Related topics

- [API gateway](api-gateway.md) — where AuthN usually runs
- [Tool calling](../02-agent-core/tool-calling.md) — permissioned side effects
- [Agent security](../04-models-and-control/agent-security.md) — injection + exfiltration
- [Memory & sessions](../02-agent-core/memory-and-sessions.md) — keyed by user/tenant

## Production checklist

- [ ] Gateway validates tokens on every agent request
- [ ] Tenant ID on all RAG, memory, and tool calls
- [ ] Role/permission checks at tool execution layer
- [ ] Short-lived delegated credentials for downstream APIs
- [ ] Audit log: who, which tool, which resource, outcome
