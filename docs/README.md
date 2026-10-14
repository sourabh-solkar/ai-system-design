# Agentic AI System Design — Curriculum Map

Learn to design production agentic AI systems end to end: edge, agent runtime, knowledge, models, and operations.

Start from [`thingsToLearn.md`](../thingsToLearn.md) or follow the path below. Each topic has diagrams, a worked **customer support agent** example, trade-offs, and a production checklist.

## End-to-end architecture

```mermaid
flowchart LR
  User --> LB[LoadBalancer]
  LB --> GW[APIGateway]
  GW --> Auth
  GW --> RL[RateLimiter]
  GW --> Agent[AgentRuntime]
  Agent --> Guard[Guardrails]
  Agent --> Mem[MemorySessions]
  Agent --> RAG[RAG_VectorDB]
  Agent --> LLM[MultiModel]
  Agent --> Tools[MCP_Tools]
  Agent --> HITL[HumanApproval]
  Agent --> Queue[JobQueue]
  Agent --> Obs[Observability]
```

## Request path (happy path)

```mermaid
sequenceDiagram
  participant User
  participant Gateway as API_Gateway
  participant Auth
  participant RL as RateLimiter
  participant Agent as Agent_Runtime
  participant Guard as Guardrails
  participant RAG
  participant MCP as MCP_Tools
  participant LLM as Multi_Model
  participant Obs as Observability

  User->>Gateway: Chat request SSE
  Gateway->>Auth: Validate identity
  Gateway->>RL: Check quotas
  Gateway->>Agent: Start or resume session
  Agent->>Guard: Input checks
  Agent->>RAG: Retrieve context
  Agent->>LLM: Plan or reason
  Agent->>MCP: Call tools
  Agent->>Guard: Output checks
  Agent->>Obs: Traces metrics logs
  Agent-->>User: Stream tokens and events
```

## Learning path

| Phase | Folder | What you learn |
| --- | --- | --- |
| 0 | [00-foundations](00-foundations/requirements-and-load.md) | Requirements, load math, capacity thinking |
| 1 | [01-edge-and-platform](01-edge-and-platform/authentication.md) | Auth, LB, gateway, realtime, rate limits, cache |
| 2 | [02-agent-core](02-agent-core/agent-architectures.md) | Loops, tools, workflows, memory, context, HITL |
| 3 | [03-knowledge](03-knowledge/rag.md) | RAG, vectors, CDC reindex, MCP |
| 4 | [04-models-and-control](04-models-and-control/multi-model-routing.md) | Routing, guardrails, agent security |
| 5 | [05-operations](05-operations/observability.md) | Observability, evals, deploy, scale, queues/cost |

Also: [day1 basics — HLD, LLD, CAP](day1/basics.md).

## How to study

1. Read foundations and edge first (every request hits them).
2. Master agent-core before RAG/MCP—without a loop and tools you only have a chatbot.
3. Add knowledge and model control, then ops (you cannot ship without evals and failure design).
4. For each topic, sketch the support-agent example on a whiteboard before reading trade-offs.

## Running example

Throughout the docs we use one product:

> **Acme Support Agent** — answers order questions, searches docs, calls refund/shipping tools, may ask a human to approve high-risk actions, streams replies over SSE.
