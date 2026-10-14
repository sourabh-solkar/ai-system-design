# Tool Calling

Tools are how agents **affect the world** (APIs, DB, browsers, MCP servers). The LLM only *proposes* calls; your runtime must **validate, authorize, execute, and record** them.

## Where it sits

```mermaid
sequenceDiagram
  participant LLM
  participant Runtime
  participant AuthZ
  participant Tool
  participant Audit

  LLM->>Runtime: tool_call_name_args
  Runtime->>Runtime: Validate_JSON_schema
  Runtime->>AuthZ: Check_user_tenant_role
  AuthZ-->>Runtime: allow_or_deny
  Runtime->>Tool: Execute_timeout_idempotency_key
  Tool-->>Runtime: result_or_error
  Runtime->>Audit: Log_call
  Runtime->>LLM: observation
```

## Anatomy of a good tool

| Property | Why |
| --- | --- |
| Strict JSON schema | Prevent garbage args |
| Clear description | Helps model choose correctly |
| AuthZ at execution | Prompt text is not security |
| Timeout + size limit | Hang and memory protection |
| Idempotency key | Retries must not double-refund |
| Typed errors | Model can recover (`NOT_FOUND` vs `FATAL`) |
| Least privilege | Separate read vs write tools |
| Side-effect flag | `readOnlyHint` / `destructive` for HITL |

## Worked example: Acme tools

| Tool | Type | Notes |
| --- | --- | --- |
| `get_order(order_id)` | Read | Verify ownership; cache 30s |
| `search_help(query)` | Read | Internally calls RAG; tenant filter |
| `create_refund(order_id, amount)` | Write | Idempotency-Key; amount caps; HITL if &gt; $50 |
| `send_email(to, body)` | Write | Always HITL; allowlist domains |

Bad tool design: one mega-tool `run_sql(query)` — injection heaven and impossible to AuthZ.

## Execution rules

1. **Parse & validate** against schema (reject unknown fields).
2. **Authorize** with user/tenant claims.
3. **Sanitize** outputs before sending back to the model (truncate, redact secrets).
4. **Cap parallelism** — unbounded parallel tools can stampede APIs.
5. **Budget** — max tools per turn; max $ side effects.

```mermaid
flowchart TD
  Call[Proposed_tool_call] --> Schema{Schema_OK}
  Schema -->|no| Err[Return_error_to_model]
  Schema -->|yes| Auth{Authorized}
  Auth -->|no| Deny[Deny_observation]
  Auth -->|yes| Risk{High_risk}
  Risk -->|yes| HITL[Queue_approval]
  Risk -->|no| Exec[Execute]
  HITL -->|approved| Exec
  HITL -->|rejected| Deny
  Exec --> Obs[Observation_to_LLM]
```

## Design choices

| Choice | Prefer when | Trade-off |
| --- | --- | --- |
| Many small tools | Clear AuthZ and evals | More schema tokens in context |
| Few coarse tools | Tiny tool surface | Weaker safety boundaries |
| Sync tool calls | Low latency UX | Blocks turn on slow APIs |
| Async tools + resume | Long jobs | Need orchestration |
| MCP for external tools | Standardize vendor tools | Extra network hop |

## Related topics

- [MCP](../03-knowledge/mcp.md)
- [Agent security](../04-models-and-control/agent-security.md)
- [Human-in-the-loop](human-in-the-loop.md)
- [Agent architectures](agent-architectures.md)

## Production checklist

- [ ] Schema validation + AuthZ on every call
- [ ] Timeouts, size limits, idempotency for writes
- [ ] Risk tiers → HITL
- [ ] Observations redacted and truncated
- [ ] Full audit trail (who/what/when/result)
