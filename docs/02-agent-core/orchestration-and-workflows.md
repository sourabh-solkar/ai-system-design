# Orchestration & Durable Workflows

Orchestration is the **control plane** for multi-step agents: what runs next, what is remembered after a crash, and how waits (tools, humans, timers) work without losing state.

## Why “just a for-loop in a pod” fails

- Pod dies mid-refund → unclear whether refund happened.
- SSE disconnect ≠ cancel the job.
- HITL approval may arrive minutes later.
- Deploys drain nodes while agents are mid-plan.

You need **checkpoints** and often a **durable workflow engine**.

## Approaches

| Approach | Idea | Good for | Watch out |
| --- | --- | --- | --- |
| In-process loop + Redis checkpoint | Save state after each step | Simple agents | You reinvent retries/timers |
| Graph runtime (e.g. LangGraph-style) | Explicit nodes/edges + state | Branching agent graphs | Persistence still required |
| Durable workflows (Temporal, etc.) | Code-as-workflow, automatic replay | Long-running, HITL, retries | Learning curve; determinism rules |
| Step queues (SQS + workers) | Each step is a message | Simple pipelines | Harder branching/saga logic |

## Checkpoint model

```mermaid
stateDiagram-v2
  [*] --> Running
  Running --> Checkpointed: save_after_step
  Checkpointed --> Running: resume
  Running --> WaitingHuman: approval_required
  WaitingHuman --> Running: approved
  WaitingHuman --> Cancelled: rejected
  Running --> Completed: final_answer
  Running --> Failed: exhausted_retries
```

Minimal state to persist:

- `thread_id`, `tenant_id`, `user_id`
- Messages / summary so far
- Plan + current step index
- Pending tool calls + idempotency keys
- Approval IDs
- Cursor for SSE replay

## Worked example: Acme refund flow

```mermaid
flowchart TD
  Start[Receive_message] --> GetOrder[Tool_get_order]
  GetOrder --> Policy[RAG_return_policy]
  Policy --> Check{Amount_and_eligibility}
  Check -->|auto| Refund[Tool_refund_idempotent]
  Check -->|needs_human| Wait[Wait_signal_approval]
  Wait --> Refund
  Refund --> Reply[Generate_reply]
  Reply --> Done[Checkpoint_completed]
```

- Each node completes → checkpoint written.
- `refund` uses idempotency key `refund:orderA1:attempt1`.
- If worker crashes after refund but before reply, resume skips refund (already completed) and only generates reply.

## Design choices

| Choice | Prefer when | Trade-off |
| --- | --- | --- |
| Sync request handles full turn | Turns &lt; ~30–60s | Fragile on deploys |
| Async workflow + SSE subscribe | Long or HITL turns | More infra |
| Exactly-once tool side effects via idempotency | Any money/mutation | Requires downstream support |
| Deterministic workflow code | Durable engines | No non-deterministic clock/random in replay path |

## Saga / compensation

If step 3 fails after step 2 mutated state, define compensations (e.g. cancel reserved credit). Agents rarely do this well alone—encode in orchestration.

## Related topics

- [Agent architectures](agent-architectures.md)
- [Tool calling](tool-calling.md)
- [Human-in-the-loop](human-in-the-loop.md)
- [Memory & sessions](memory-and-sessions.md)
- [Queues, failure & cost](../05-operations/queues-failure-cost.md)

## Production checklist

- [ ] Checkpoint after each side-effecting step
- [ ] Resume is safe under retries (idempotent tools)
- [ ] HITL and timers modeled as waits, not busy loops
- [ ] Cancel/timeout semantics defined
- [ ] Trace ID tied to workflow/run ID
