# Memory & Sessions

**Session** = the continuation identity of a conversation (thread). **Memory** = what the agent remembers across turns or across threads. Context windows are finite; memory systems decide what to store, retrieve, and forget.

## Layers of memory

```mermaid
flowchart TB
  subgraph short [Short_term]
    Thread[Thread_message_log]
    Scratch[Working_scratchpad]
  end
  subgraph long [Long_term]
    Profile[User_preferences]
    Episodic[Past_episode_summaries]
    Knowledge[Tenant_RAG_corpus]
  end
  Thread --> Summarizer[Compaction]
  Summarizer --> Episodic
  Profile --> Prompt[Next_turn_prompt]
  Episodic --> Prompt
  Thread --> Prompt
  Knowledge --> RAG[RAG_retrieve]
  RAG --> Prompt
```

| Layer | Lifetime | Example |
| --- | --- | --- |
| Working memory | Current turn | Plan, tool results |
| Session / thread | One conversation | Full or summarized messages |
| User memory | Across threads | “Prefers email, not SMS” |
| Tenant knowledge | Shared | Help center via RAG |
| Episodic | Past tasks | “Last week refund for order A1” |

## Session model

Key: `tenant_id + user_id + thread_id`.

Store:

- Message list or chunked transcript
- Checkpoints / workflow run id
- Token usage counters
- Title / status

```mermaid
sequenceDiagram
  participant UI
  participant API
  participant Store as SessionStore
  participant Agent

  UI->>API: message_thread_123
  API->>Store: load_checkpoint
  Store-->>API: state
  API->>Agent: resume
  Agent-->>API: new_events
  API->>Store: save_checkpoint
```

CAP note: session store is usually **CP** for the active thread (you want one consistent transcript). See [CAP basics](../day1/basics.md). Prefer Redis/DB with clear primary; avoid split-brain dual writes.

## Worked example: Acme Support Agent

1. New chat → create `thread_id`, empty log.  
2. After 40 turns, **summarize** oldest turns into a paragraph; keep last 12 raw messages.  
3. Extract durable preference: “user wants concise answers” → user memory store.  
4. Next week new thread: inject preference + retrieve episodic “open return on A1” if relevant.  
5. Never store raw card numbers in memory—redact at write.

## Design choices

| Choice | Prefer when | Trade-off |
| --- | --- | --- |
| Store full transcript | Short threads, compliance | Token cost / privacy |
| Rolling summary | Long support chats | Summary drift |
| Vector memory of past turns | Semantic recall | Noise; tenancy bugs |
| Structured user profile fields | Stable prefs | Less flexible |
| Sticky in-memory session | Prototypes only | Failovers lose state |

## Privacy & tenancy

- Encrypt memory at rest; TTL for transcripts where policy requires.
- Isolate vectors/rows by tenant (+ user for private memory).
- Memory write policies: what the model is allowed to save (avoid prompt-injected “remember this secret API key”).

## Related topics

- [Context management](context-management.md)
- [Orchestration](orchestration-and-workflows.md)
- [Authentication](../01-edge-and-platform/authentication.md)
- [RAG](../03-knowledge/rag.md)

## Production checklist

- [ ] Stable thread IDs and resume after reconnect
- [ ] Externalized session store (not only pod memory)
- [ ] Compaction strategy for long threads
- [ ] Separated user memory vs tenant RAG
- [ ] Redaction + retention policies
