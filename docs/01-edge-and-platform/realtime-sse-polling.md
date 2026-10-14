# SSE, Realtime Communication & Polling

Agents think and call tools over seconds. Users expect **incremental updates** (tokens, “searching orders…”, approval needed)—not a single JSON blob after 30s.

## Options compared

| Mechanism | How it works | Best for | Downsides |
| --- | --- | --- | --- |
| **Polling** | Client asks “any update?” on an interval | Simple status jobs | Latency + load; wasteful |
| **Long polling** | Server holds request until event or timeout | Fewer empty responses | Still request/response heavy |
| **SSE (Server-Sent Events)** | Server pushes text events over one HTTP response | Token streams, status events | One-way (server→client); proxy buffering issues |
| **WebSocket** | Full-duplex socket | Bidirectional, multiplayer-like UIs | Harder ops (sticky, restarts) |

For most chat agents, **SSE is the default**: one-way stream of tokens + structured events is enough; client sends new turns via POST.

## Where it sits

```mermaid
sequenceDiagram
  participant UI
  participant GW as API_Gateway
  participant Agent
  participant Tools

  UI->>GW: POST_message
  GW->>Agent: enqueue_turn
  UI->>GW: GET_SSE
  GW->>Agent: subscribe
  Agent->>Agent: LLM_tokens
  Agent-->>UI: event_token
  Agent->>Tools: get_order
  Agent-->>UI: event_tool_start
  Tools-->>Agent: result
  Agent-->>UI: event_tool_end
  Agent-->>UI: event_done
```

## Event types (support agent)

```text
event: token
data: {"text":"Your order"}

event: tool_start
data: {"name":"get_order","args":{"order_id":"A1"}}

event: tool_end
data: {"name":"get_order","ok":true}

event: approval_required
data: {"action":"refund","amount":120}

event: done
data: {"thread_id":"...","finish_reason":"stop"}
```

## Worked example: Acme Support Agent

- UI opens SSE on thread start; shows typing indicator from `token` events.
- When refund &gt; $50, server emits `approval_required`; UI shows Approve button (POST to HITL API). Stream may pause until approval.
- On network drop, UI reconnects with `Last-Event-ID` or `cursor`; agent replays from checkpoint (not from token 0).

## Design choices

| Choice | Prefer when | Trade-off |
| --- | --- | --- |
| SSE | Chat UIs, one-way stream | Need separate POST for user input |
| WebSocket | Client must push often on same socket | More infra complexity |
| Polling every 2s | Constrained clients / some enterprises | Higher load; worse UX |
| Heartbeats every 15s | Proxies kill idle connections | Minor bandwidth |

## Ops pitfalls

- Disable response buffering on nginx/gateway for SSE (`X-Accel-Buffering: no`, etc.).
- Timeouts must exceed max agent turn (or use heartbeats).
- Do not put huge tool payloads in SSE—store artifact IDs and let UI fetch.

## Related topics

- [API gateway](api-gateway.md)
- [Load balancer](load-balancer.md)
- [Human-in-the-loop](../02-agent-core/human-in-the-loop.md)
- [Orchestration](../02-agent-core/orchestration-and-workflows.md)

## Production checklist

- [ ] Chosen transport matches UX (usually SSE for chat)
- [ ] Typed events for tokens, tools, errors, approvals, done
- [ ] Reconnect + resume from cursor/checkpoint
- [ ] Heartbeats and proxy buffering configured
- [ ] Backpressure: if client is slow, do not unbounded-buffer tokens
