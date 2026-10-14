# Observability

Observability means you can **explain what an agent did and why** using logs, metrics, and traces—including LLM spans, tool calls, retrieval, and cost.

Without it, production agents are black boxes you cannot debug or improve.

## Three pillars (+ one for agents)

| Pillar | Agent-specific content |
| --- | --- |
| Logs | Redacted prompts, tool args/results summaries, policy decisions |
| Metrics | TTFT, turn duration, tool error rate, tokens, $/turn, cache hit |
| Traces | Nested spans: gateway → agent → RAG → LLM → tools |
| Evals (adjacent) | Offline/online quality—see [evals](evals-and-quality.md) |

## Trace shape

```mermaid
flowchart TB
  Root[HTTP_POST_chat]
  Root --> Auth[auth]
  Root --> Agent[agent_turn]
  Agent --> GuardIn[input_guardrail]
  Agent --> RAG[rag_search]
  Agent --> LLM1[llm_plan]
  Agent --> Tool[tool_get_order]
  Agent --> LLM2[llm_answer]
  Agent --> GuardOut[output_guardrail]
```

Propagate `trace_id` / `request_id` across gateway, workers, and MCP servers.

## Key metrics

| Metric | Why |
| --- | --- |
| Time to first token | UX |
| End-to-end turn latency | SLO |
| Tokens in/out per model | Cost |
| Tool success / latency by name | Dependency health |
| Retrieval latency & empty-hit rate | RAG health |
| Guardrail block rate | Safety + false positives |
| HITL wait time | Ops staffing |
| Loop iteration count | Runaway detection |

## Worked example: Acme Support Agent

Incident: p95 latency spikes.

1. Trace shows `tool_get_order` p95 = 8s (orders DB).  
2. Metrics confirm LLM latency flat.  
3. Logs show retries without backoff amplifying load.  
4. Fix: timeout 2s + cache + circuit breaker; alert on tool p95.

Privacy: prompts stored in trace backend with PII scrubbing; raw bodies only in restricted store with TTL.

## Design choices

| Choice | Prefer when | Trade-off |
| --- | --- | --- |
| OpenTelemetry spans | Standard backends | Instrumentation work |
| Vendor LLM observability | Fast start | Lock-in; still need tool spans |
| Sample 100% traces | Low volume | Cost at scale—sample with errors kept |
| Full prompt logging | Debugging quality | Privacy/compliance risk |

## Related topics

- [Evals & quality](evals-and-quality.md)
- [Queues, failure & cost](queues-failure-cost.md)
- [Guardrails](../04-models-and-control/guardrails.md)
- [Scaling](scaling-agentic-systems.md)

## Production checklist

- [ ] End-to-end traces including LLM and tools
- [ ] RED/USE-style metrics for agent turns
- [ ] Cost metrics per tenant
- [ ] PII redaction in logs/traces
- [ ] Alerts on error rate, latency, cost burn, loop caps hit
