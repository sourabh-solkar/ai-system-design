# Agent Architectures

An **agent** is not just “LLM + prompt.” It is a **loop**: observe → reason → act (tools) → observe again, until a stop condition. Architecture choices decide latency, reliability, and how hard the system is to debug.

## Core loop

```mermaid
flowchart TD
  Input[User_input_plus_state] --> Reason[Reason_LLM]
  Reason -->|tool_call| Act[Execute_tools]
  Act --> Observe[Append_observations]
  Observe --> Reason
  Reason -->|final_answer| Stop[Stop_and_stream_to_user]
  Reason -->|need_human| HITL[Pause_for_approval]
  HITL --> Reason
```

## Patterns

### 1. ReAct (reason + act)

Interleave thoughts and tool calls in one loop.

| Pros | Cons |
| --- | --- |
| Flexible for unknown paths | Can wander; needs loop caps |
| Simple to implement | Harder to guarantee structure |

**Example:** User: “Where is my order and can I refund?” → search order → read policy → maybe refund tool → answer.

### 2. Plan-and-execute

LLM writes a plan first, then a worker executes steps (sometimes with a replanner).

```mermaid
flowchart LR
  User --> Planner[Planner_LLM]
  Planner --> Plan[Step_list]
  Plan --> Exec[Executor]
  Exec --> Tools
  Exec --> Replan{Need_replan}
  Replan -->|yes| Planner
  Replan -->|no| Answer[Final_answer]
```

| Pros | Cons |
| --- | --- |
| More controllable, better for multi-step | Upfront plan can be wrong |
| Easier to show progress UI | Extra LLM call |

### 3. Tool-calling router (single shot + optional loop)

Model picks tools via JSON schema; runtime executes; model summarizes. Cap iterations (e.g. 5).

### 4. Multi-agent

Specialists + orchestrator (triage → billing agent → policy agent).

```mermaid
flowchart TB
  User --> Orch[Orchestrator]
  Orch --> FAQ[FAQ_agent]
  Orch --> Orders[Orders_agent]
  Orch --> Refunds[Refunds_agent]
  Refunds --> HITL[Human_approver]
```

| Pros | Cons |
| --- | --- |
| Clear ownership of prompts/tools | More latency and cost |
| Isolate blast radius | Handoff bugs; shared memory design |

### 5. Hierarchical / supervisor

Supervisor delegates subgoals; subagents return summaries (not full traces) to save context.

## Worked example: Acme Support Agent

**Chosen design:** Plan-and-execute with a small tool set + HITL gate.

1. Planner outputs: `(1) get_order (2) retrieve return_policy (3) if eligible and amount≤50 refund else request_approval (4) answer)`.
2. Executor runs tools; on failure, replans once.
3. Hard stop after 8 tool calls or 60s → checkpoint and message user.

Why not pure multi-agent on day one? Lower ops burden; promote to multi-agent when billing vs shipping prompts conflict.

## Design choices

| Choice | Prefer when | Trade-off |
| --- | --- | --- |
| Single ReAct agent | Broad, exploratory tasks | Runaway loops |
| Plan-and-execute | Auditable steps, UX progress | Rigid if world changes mid-plan |
| Multi-agent | Distinct domains & tool sets | Complexity |
| Deterministic workflow (no LLM for control flow) | Strict compliance paths | Less flexible NLU |

## Stop conditions (always define)

- Final answer produced
- Max iterations / max tokens / max wall time
- User cancel
- HITL reject
- Safety classifier trip

## Related topics

- [Tool calling](tool-calling.md)
- [Orchestration & workflows](orchestration-and-workflows.md)
- [Human-in-the-loop](human-in-the-loop.md)
- [Context management](context-management.md)

## Production checklist

- [ ] Explicit loop with caps and stop reasons
- [ ] Pattern chosen and documented (ReAct vs plan vs multi-agent)
- [ ] Progress events for UI (`tool_start`, plan steps)
- [ ] Replan/fallback behavior on tool failure
- [ ] Eval set covering architecture failure modes (loops, wrong tools)
