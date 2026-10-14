# Things to Learn — Agentic AI System Design

Ordered curriculum for designing agentic AI systems end to end. Full write-ups live under [`docs/`](docs/README.md).

## Foundations

- [Functional & non-functional requirements; calculating load](docs/00-foundations/requirements-and-load.md)
- [HLD / LLD / CAP basics](docs/day1/basics.md)

## Edge & platform

1. [Authentication](docs/01-edge-and-platform/authentication.md)
2. [Load balancer](docs/01-edge-and-platform/load-balancer.md)
3. [API gateway](docs/01-edge-and-platform/api-gateway.md)
4. [SSE, realtime, polling](docs/01-edge-and-platform/realtime-sse-polling.md)
5. [Rate limiter](docs/01-edge-and-platform/rate-limiter.md)
6. [Caching](docs/01-edge-and-platform/caching.md)

## Agent core (critical for agentic systems)

7. [Agent architectures](docs/02-agent-core/agent-architectures.md)
8. [Tool calling](docs/02-agent-core/tool-calling.md)
9. [Orchestration & durable workflows](docs/02-agent-core/orchestration-and-workflows.md)
10. [Memory & sessions](docs/02-agent-core/memory-and-sessions.md)
11. [Context management](docs/02-agent-core/context-management.md)
12. [Human-in-the-loop](docs/02-agent-core/human-in-the-loop.md)

## Knowledge

13. [RAG](docs/03-knowledge/rag.md)
14. [Vector databases](docs/03-knowledge/vector-databases.md)
15. [CDC events & selective reindexing](docs/03-knowledge/cdc-reindexing.md)
16. [MCP](docs/03-knowledge/mcp.md)

## Models & control

17. [Multi-model routing](docs/04-models-and-control/multi-model-routing.md)
18. [Guardrails (input & output)](docs/04-models-and-control/guardrails.md)
19. [Agent security (prompt injection & tool abuse)](docs/04-models-and-control/agent-security.md)

## Operations

20. [Observability](docs/05-operations/observability.md)
21. [Evals & quality](docs/05-operations/evals-and-quality.md)
22. [Deployment](docs/05-operations/deployment.md)
23. [Scaling agentic systems](docs/05-operations/scaling-agentic-systems.md)
24. [Queues, failure design & cost](docs/05-operations/queues-failure-cost.md)
