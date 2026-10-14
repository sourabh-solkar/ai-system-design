# Guardrails (Input & Output)

Guardrails are **deterministic or ML checks** that filter unsafe, invalid, or off-policy content **before** it reaches the model and **before** it reaches the user (or tools).

They complement—but do not replace—[agent security](agent-security.md) and tool AuthZ.

## Where they sit

```mermaid
flowchart LR
  User --> InG[Input_guardrails]
  InG --> Agent[Agent_LLM_tools]
  Agent --> OutG[Output_guardrails]
  OutG --> User
  Agent --> ToolG[Tool_arg_guards]
  ToolG --> Tools
```

## Input guardrails

| Check | Example |
| --- | --- |
| Length / language | Reject 1MB paste |
| PII detection | Warn or redact SSN before logging |
| Jailbreak / injection heuristics | “Ignore previous instructions…” |
| Allowlist topics | Block medical diagnosis if out of scope |
| Moderation API | Hate, self-harm, sexual content |

## Output guardrails

| Check | Example |
| --- | --- |
| Toxicity / brand policy | Block abusive replies |
| PII leakage | Redact phone numbers in answer |
| Hallucinated policy claims | Groundedness check vs RAG chunks |
| Format validators | JSON schema for structured replies |
| Secret scanners | API keys in model output |

## Tool-argument guardrails

- Amount ranges, allowlisted email domains, SQL denial—**before** execution.
- Overlaps with [tool calling](../02-agent-core/tool-calling.md) validation.

## Worked example: Acme Support Agent

```mermaid
flowchart TD
  Msg[User_message] --> Mod{Moderation_pass}
  Mod -->|fail| Refuse[Canned_refusal]
  Mod -->|pass| Inj{Injection_score}
  Inj -->|high| SafeMode[Read_only_tools_only]
  Inj -->|ok| Agent[Normal_agent]
  Agent --> Out[Draft_answer]
  Out --> Ground{Groundedness_if_policy_claim}
  Ground -->|fail| Regen[Retry_or_cite_or_refuse]
  Ground -->|pass| Stream[Stream_to_user]
```

- Refunds: output may say “I refunded $120” only if tool result confirms—else rewrite.
- Logs store redacted inputs (PII scrubbed).

## Design choices

| Choice | Prefer when | Trade-off |
| --- | --- | --- |
| Rules + regex first | Clear patterns | Easy to evade |
| ML classifiers | Nuanced abuse | False positives |
| Provider moderation | Fast start | Less control |
| Dual LLM judge | High-stakes outputs | Cost + latency |
| Soft block (rewrite) | UX continuity | May hide issues |

## Layering principle

Defense in depth:

1. Gateway size/rate limits  
2. Input guardrails  
3. Least-privilege tools  
4. Output guardrails  
5. Human review for high risk  

## Related topics

- [Agent security](agent-security.md)
- [Tool calling](../02-agent-core/tool-calling.md)
- [Evals](../05-operations/evals-and-quality.md)
- [Observability](../05-operations/observability.md)

## Production checklist

- [ ] Input and output paths both covered
- [ ] Fail-closed for high-severity categories
- [ ] Metrics: block rate, false positive samples
- [ ] No secrets/PII in cleartext logs
- [ ] Guardrail version pinned and regression-tested
