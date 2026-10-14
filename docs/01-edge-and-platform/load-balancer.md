# Load Balancer

A load balancer (LB) distributes traffic across agent/API instances so no single node is a bottleneck and unhealthy nodes are removed from rotation.

## Why it matters for agents

Agent traffic is often:

- **Long-lived** (SSE / WebSocket streams)
- **Uneven** (one chat does 10 tool loops; another is a one-shot FAQ)
- **Stateful** (in-memory conversation unless you externalize state)

## Where it sits

```mermaid
flowchart LR
  Clients --> LB[LoadBalancer]
  LB --> A1[Agent_pod_1]
  LB --> A2[Agent_pod_2]
  LB --> A3[Agent_pod_3]
  A1 --> Redis[(Session_store)]
  A2 --> Redis
  A3 --> Redis
```

## Algorithms (quick map)

| Algorithm | Behavior | Good for |
| --- | --- | --- |
| Round robin | Even spread | Homogeneous short requests |
| Least connections | Prefer quieter nodes | Long SSE streams |
| Least response time | Prefer faster nodes | Mixed latency backends |
| Consistent hashing | Same key → same node | Sticky sessions without full affinity table |
| Weighted | Bigger nodes get more | Heterogeneous fleet |

## Worked example: Acme Support Agent

- Peak 5,000 concurrent SSE connections.
- LB uses **least connections** so a pod stuck in a long refund workflow does not keep getting new chats.
- Health check: `/healthz` checks process up; `/readyz` checks Redis + LLM circuit not permanently open.
- Session state lives in Redis → any pod can resume a thread (no sticky required). If you kept state in-process, enable **cookie stickiness** and accept failover pain.

```mermaid
sequenceDiagram
  participant User
  participant LB
  participant PodA
  participant PodB
  participant Redis

  User->>LB: Open_SSE
  LB->>PodA: Connect_least_conns
  PodA->>Redis: Load_thread_state
  Note over PodA: PodA_crashes
  User->>LB: Reconnect_same_thread
  LB->>PodB: New_connection
  PodB->>Redis: Resume_checkpoint
```

## Design choices

| Choice | Prefer when | Trade-off |
| --- | --- | --- |
| L4 (TCP) LB | Simple pass-through TLS elsewhere | Less HTTP-aware routing |
| L7 (HTTP) LB | Path-based routing, header auth | Slightly more overhead |
| Sticky sessions | In-memory agent state | Uneven load; bad failovers |
| Shared session store | Horizontal scale & resume | Extra latency; Redis HA needed |
| Connection draining | Deployments with open SSE | Longer deploys |

## Agent-specific pitfalls

- **Idle timeouts** kill quiet SSE streams—tune LB and gateway timeouts above max think+tool time, or send heartbeats.
- **Max connections per node** — size pods by concurrent streams, not only CPU.
- **WebSocket/SSE affinity** — if terminated at LB, ensure upgrades and buffering settings are correct.

## Related topics

- [API gateway](api-gateway.md) — often combined with or behind LB
- [Realtime SSE & polling](realtime-sse-polling.md) — connection semantics
- [Memory & sessions](../02-agent-core/memory-and-sessions.md) — why shared state beats sticky
- [Deployment](../05-operations/deployment.md) — draining and rolling updates

## Production checklist

- [ ] Health and readiness probes distinguish “up” vs “can take traffic”
- [ ] Timeouts and heartbeats match streaming agent lifetimes
- [ ] Strategy chosen for sticky vs externalized state
- [ ] Connection limits and least-connections (or equivalent) for long streams
- [ ] Connection draining enabled for deploys
