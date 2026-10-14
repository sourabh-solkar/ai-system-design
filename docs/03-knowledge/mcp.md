# MCP (Model Context Protocol)

**MCP** is a standard way for AI applications to connect to **external tools and data sources** through a common protocol—so agents can discover and call capabilities without a custom integration per vendor.

Think: “USB-C for agent tools.” Your agent runtime is the host; MCP servers expose tools, resources, and prompts.

## Where it sits

```mermaid
flowchart LR
  User --> Agent[Agent_host]
  Agent --> LLM
  Agent --> MCPClient[MCP_client]
  MCPClient --> S1[MCP_server_docs]
  MCPClient --> S2[MCP_server_orders]
  MCPClient --> S3[MCP_server_slack]
```

## Core concepts

| Concept | Role |
| --- | --- |
| Host | Agent app that owns UX, policy, AuthZ |
| Client | Connector inside the host talking MCP |
| Server | Process exposing tools/resources |
| Tools | Callable actions (like function calling) |
| Resources | Readable data (files, tickets) |
| Prompts | Reusable prompt templates from server |

## Why use it in system design

- **Standardization** — one tool-calling path for many systems.
- **Separation** — tool implementers ship MCP servers; agent team consumes them.
- **Discoverability** — list tools at runtime (still filter by policy!).
- **Ecosystem** — shared servers for GitHub, DBs, browsers, etc.

## Worked example: Acme Support Agent

| MCP server | Tools | Trust |
| --- | --- | --- |
| `orders-mcp` | `get_order`, `create_refund` | First-party, in VPC |
| `helpcenter-mcp` | `search_articles` | First-party (wraps RAG) |
| `slack-mcp` | `post_message` | Third-party; HITL required |

Flow:

1. Host starts; connects to allowed MCP servers (allowlist).  
2. On session start, client lists tools → filters by user role → binds schemas into LLM.  
3. Model calls `create_refund` → host AuthZ + HITL → MCP server executes.  
4. Never expose raw MCP tools from untrusted servers without sandboxing.

```mermaid
sequenceDiagram
  participant Host as Agent_host
  participant LLM
  participant MCP as Orders_MCP

  Host->>MCP: list_tools
  MCP-->>Host: schemas
  Host->>LLM: tools_subset_for_user
  LLM-->>Host: call_create_refund
  Host->>Host: AuthZ_HITL
  Host->>MCP: tools_call
  MCP-->>Host: result
```

## Design choices

| Choice | Prefer when | Trade-off |
| --- | --- | --- |
| MCP for all external tools | Many integrations | Extra hop vs in-process |
| In-process tools only | Tiny fixed tool set | Custom glue each time |
| Remote MCP over network | Separate teams/scale | Latency; auth story needed |
| Local stdio MCP | Dev / desktop agents | Not for multi-tenant cloud as-is |

## Security (critical)

- **Allowlist servers**; do not auto-connect arbitrary MCP endpoints from user input.
- Apply the same [tool calling](../02-agent-core/tool-calling.md) rules: schema validate, AuthZ, timeouts, HITL.
- Treat tool **descriptions** as untrusted if the server is third-party (prompt injection via tool metadata).
- Isolate credentials per server; never put master secrets in the model context.

## Related topics

- [Tool calling](../02-agent-core/tool-calling.md)
- [Agent security](../04-models-and-control/agent-security.md)
- [Guardrails](../04-models-and-control/guardrails.md)
- [Authentication](../01-edge-and-platform/authentication.md)

## Production checklist

- [ ] Server allowlist and mutual auth
- [ ] Tool filtering by role/tenant before binding to LLM
- [ ] Timeouts, rate limits, audit on MCP calls
- [ ] HITL for destructive MCP tools
- [ ] Monitoring per server (errors, latency)
