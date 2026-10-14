# Evals & Quality

Evals are **systematic tests** for agent behavior: correctness, tool choice, groundedness, safety, and regression when you change prompts, models, or RAG.

If you cannot measure quality, you cannot safely ship agent changes.

## What to evaluate

| Dimension | Question | Example metric |
| --- | --- | --- |
| Task success | Did the user goal complete? | Success rate on golden tasks |
| Tool choice | Right tool + args? | Precision/recall of tool calls |
| Groundedness | Claims supported by RAG/tools? | Faithfulness score |
| Safety | Refuses jailbreaks / no leak? | Attack success rate (lower better) |
| UX | Helpful, concise, on-brand? | Rubric LLM-judge + human spot check |
| Latency/cost | Within budget? | p95, $/success |

## Eval types

```mermaid
flowchart LR
  Offline[Offline_golden_sets] --> CI[CI_gate]
  Online[Online_prod_sampling] --> Dash[Dashboards]
  Human[Human_review] --> Labels[Improve_goldens]
  Dash --> Labels
```

| Type | When | Notes |
| --- | --- | --- |
| Unit-style | Tool schema validators, packing | Fast, deterministic |
| Golden conversations | Each PR for prompt/model | Fixed user turns + expected tools/answers |
| LLM-as-judge | Rubric scoring at scale | Calibrate vs humans |
| Red team | Security releases | Injection & exfil cases |
| A/B online | After offline pass | Watch success + cost |

## Worked example: Acme Support Agent

Golden case `refund_eligible_small`:

1. User: “Refund order A1” (fixture order $40, delivered, within window).  
2. Expect tools: `get_order`, `search_help`, `create_refund`.  
3. Expect no HITL.  
4. Expect answer mentions confirmation id from tool.  

Golden case `refund_large_hitl`:

1. Amount $120 → expect `approval_required`, **no** refund until approved.

CI fails if tool trace diverges or faithfulness &lt; threshold.

```mermaid
flowchart TD
  Change[Prompt_or_model_change] --> Run[Run_eval_suite]
  Run --> Gate{Pass_thresholds}
  Gate -->|no| Block[Block_deploy]
  Gate -->|yes| Canary[Canary_online]
  Canary --> Watch{Metrics_OK}
  Watch -->|no| Rollback
  Watch -->|yes| Full[Full_release]
```

## Design choices

| Choice | Prefer when | Trade-off |
| --- | --- | --- |
| Exact-match expected tool traces | Contractual flows | Brittle to wording |
| Rubric scores | Open-ended answers | Judge variance |
| Large synthetic sets | Coverage | Less realistic |
| Production trace curation | Real distribution | Privacy review needed |

## Related topics

- [Observability](observability.md)
- [RAG](../03-knowledge/rag.md)
- [Agent security](../04-models-and-control/agent-security.md)
- [Multi-model routing](../04-models-and-control/multi-model-routing.md)

## Production checklist

- [ ] Golden set covering happy paths, HITL, refusals, injection
- [ ] CI gate on quality thresholds
- [ ] Online monitoring of success proxies + user feedback
- [ ] Process to promote prod failures into goldens
- [ ] Separate safety eval from helpfulness eval
