# Human-in-the-Loop (HITL)

HITL inserts a **human approval or edit step** before risky actions. Agents propose; humans dispose when the blast radius is high.

## When you need it

- Money movement, account deletion, irreversible emails
- Low model confidence / novel intents
- Regulated actions (healthcare, finance disclosures)
- First weeks after launch (train + catch failures)

## Where it sits

```mermaid
flowchart TD
  Agent[Agent_proposes_action] --> Risk{Risk_policy}
  Risk -->|low| Auto[Execute_tool]
  Risk -->|high| Pause[Checkpoint_and_pause]
  Pause --> Notify[Notify_reviewer]
  Notify --> Human{Approve_edit_reject}
  Human -->|approve| Auto
  Human -->|edit| Auto
  Human -->|reject| Reply[Tell_user_denied]
```

## Interaction patterns

| Pattern | UX | Notes |
| --- | --- | --- |
| Approve / deny | Button on proposed tool args | Simplest |
| Edit then approve | Human fixes email body | Prevents rubber-stamping |
| Take over chat | Human continues thread | Escalate hard cases |
| Async review queue | Slack/Tickets queue | For non-real-time ops |
| Confidence gate | HITL if model score &lt; threshold | Need calibrated scores |

## Worked example: Acme Support Agent

Policy:

| Action | Rule |
| --- | --- |
| Refund ≤ $50 | Auto if policy RAG says eligible |
| Refund &gt; $50 | HITL with amount, order, reason |
| Send email to customer | Always HITL |
| Read order / search docs | Auto |

Flow:

1. Agent emits SSE `approval_required` with payload `{action, args, rationale, risk}`.
2. Workflow enters `WaitingHuman` (durable wait—not a spinning pod).
3. Reviewer in admin UI clicks Approve; `POST /v1/approvals/{id}`.
4. Runtime resumes; executes refund with same idempotency key.
5. Audit: agent proposal + human identity + timestamp.

```mermaid
sequenceDiagram
  participant Agent
  participant WF as Workflow
  participant UI as Reviewer_UI
  participant Tool

  Agent->>WF: request_approval_refund_120
  WF-->>Agent: paused
  UI->>WF: approve
  WF->>Tool: refund_idempotent
  WF->>Agent: resume_with_result
```

## Design choices

| Choice | Prefer when | Trade-off |
| --- | --- | --- |
| Policy-as-code thresholds | Clear amount/role rules | Brittle edge cases |
| Always HITL for writes | Early launch | Slow UX; reviewer fatigue |
| Timeout auto-deny | Safety default | Bad if reviewers slow |
| Timeout escalate | 24/7 ops | Needs staffing |

## Anti-patterns

- HITL only in the prompt (“ask a human”) without a real pause API.
- Approving without showing **exact tool args**.
- No SLA / timeout → workflows stuck forever.
- Same human identity not logged (compliance gap).

## Related topics

- [Tool calling](tool-calling.md)
- [Orchestration](orchestration-and-workflows.md)
- [Realtime SSE](../01-edge-and-platform/realtime-sse-polling.md)
- [Agent security](../04-models-and-control/agent-security.md)

## Production checklist

- [ ] Risk policy maps actions → auto vs HITL
- [ ] Durable wait + resume (not request-thread blocking only)
- [ ] Reviewer sees full args + rationale
- [ ] Timeouts and escalation paths
- [ ] Audit trail linking human and agent
