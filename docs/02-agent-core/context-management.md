# Context Management

Context management is the art of fitting the **right tokens** into a limited window: system instructions, tools, memories, RAG chunks, and recent dialogue—without blowing cost or confusing the model.

## What competes for the window

```mermaid
flowchart LR
  subgraph window [Context_window]
    Sys[System_policy]
    Tools[Tool_schemas]
    Mem[Memory_snippets]
    RAG[Retrieved_chunks]
    Hist[Recent_messages]
    Obs[Tool_observations]
  end
  Budget[Token_budget] --> window
```

Typical budget split (illustrative for 128k model, using 24k for a turn):

| Section | Tokens | Notes |
| --- | --- | --- |
| System + safety | 2k | Stable; cacheable prefix |
| Tool schemas | 3k | Trim unused tools per intent |
| RAG chunks | 6k | Top-k with rerank |
| History | 8k | Recent raw + older summary |
| Working tool I/O | 5k | Truncate verbose JSON |

## Strategies

| Strategy | Mechanism | Use when |
| --- | --- | --- |
| Truncation | Drop oldest messages | Simple chats |
| Summarization | LLM compresses history | Long threads |
| Sliding window | Keep last N turns | Local coherence matters |
| RAG on transcript | Retrieve prior turns by similarity | Very long histories |
| Tool result scrubbing | Keep keys only, huge blobs to object store | Large API payloads |
| Dynamic tool selection | Only bind relevant tools | Many MCP tools |
| Prompt caching | Provider caches stable prefix | Repeated system+tools |

## Worked example: Acme Support Agent

Turn packing pipeline:

```mermaid
flowchart TD
  Start[Build_context] --> SelectTools[Select_tools_by_intent]
  SelectTools --> LoadMem[Load_user_prefs]
  LoadMem --> Retrieve[RAG_top_8_rerank_to_4]
  Retrieve --> Hist[Last_10_messages_plus_summary]
  Hist --> TruncObs[Truncate_tool_JSON_to_4KB]
  TruncObs --> Fit{Under_budget}
  Fit -->|no| DropRAG[Drop_lowest_rerank_chunks]
  DropRAG --> Fit
  Fit -->|yes| CallLLM[Call_LLM]
```

If order JSON is 200KB, store it in blob `tool://obs/99`, pass summary `{status, eta, items:3}` to the model.

## Design choices

| Choice | Prefer when | Trade-off |
| --- | --- | --- |
| Hard token budget per section | Predictable cost | May drop useful RAG |
| Single flat list “whatever fits” | Prototypes | Random quality loss |
| Always include full tool list | Few tools | Wastes tokens; more mis-calls |
| Offload large observations | Data-heavy tools | Extra fetch if model needs detail |

## Failure modes

- **Context stuffing** — too much RAG → model ignores policy.
- **Lost-in-the-middle** — critical fact buried; put key constraints at start/end.
- **Stale summary** — summary omits “user already refunded”; agent double-refunds → rely on tools as source of truth for money.
- **Leaked secrets** — tool obs contain API keys; redact before append.

## Related topics

- [Memory & sessions](memory-and-sessions.md)
- [RAG](../03-knowledge/rag.md)
- [Multi-model routing](../04-models-and-control/multi-model-routing.md)
- [Caching](../01-edge-and-platform/caching.md)

## Production checklist

- [ ] Explicit token budget and packing order
- [ ] History compaction + observation truncation
- [ ] Tools as source of truth for mutable state
- [ ] Metrics: avg tokens/turn, truncation rate, cache hit rate
- [ ] Tests that critical policy lines survive packing
