---
title: "Keeping a chat inside the context window"
weight: 7
---

A long conversation eventually fills the model's context. The simple answer is to drop old messages and re-read the rest, which means decoding the whole history again. The SDK has three pieces that avoid that:

| Type | Use it when |
|---|---|
| `SessionContextWindow` | You drive a `LlamaSession` yourself and want it to evict old turns when the context fills up |
| `ManagedChatSession` | You want a whole chat on one `LlamaSession` that sends only new text and handles eviction for you |
| `Assistant`, `Agent` | You use the SDK facades. They use `ManagedChatSession` for you |

All three are in `com.llamatik.sdk.chat`. They sit on top of `LlamaSession.discard`, described in [Managing context with `discard`]({{< relref "kv-cache-and-sessions#managing-context-with-discard" >}}).

## `Assistant` and `Agent`

### Assistant

`Assistant` keeps one session for the whole chat. Nothing to configure:

```kotlin
assistant.reuseKvCache = true   // default
```

Set it to `false` to read the whole history on every turn instead. That uses one context less memory, and it is the behaviour before this feature.

### Agent

An agent holds its own context in memory, so this is **off by default**. With several agents in a workflow, each would hold one.

```kotlin
val agent = Agent {
    systemPrompt("You are a helpful assistant.")
    contextLength(4096)
    reuseKvCache()          // opt in
}

// ...
agent.close()               // releases the session; the agent can still be used
```

Call `close()` when you are done with the agent and before you load a different model. It has no effect together with `backend(...)`, because a remote backend has its own cache.

With a managed session, prefer `ConversationMemory` (the default). The session evicts old turns from the KV cache itself. `SlidingWindowMemory` and `SummaryMemory` rewrite the history, and a rewritten history cannot be matched against the cache, so each rewrite costs one full re-read.

## How `ManagedChatSession` works

You keep rendering the whole conversation into a prompt, as you would without a session. The session compares that prompt with the text it has already consumed:

1. **The prompt extends what was consumed.** Only the new part is sent. The earlier turns are not decoded again.
2. **The context is nearly full.** The oldest turns after the first are evicted with `discard`, and only the new part is sent.
3. **Anything else.** The history was edited, the system prompt or a RAG block changed, the previous turn was stopped, or the model cannot shift its cache. The cache is cleared and the prompt is sent in full, cut to half the context so the next rebuild is several turns away.

A mismatch always costs speed and never correctness. The model never sees a stale or truncated history.

The first turn is **pinned**: it carries the system prompt and is never evicted.

```kotlin
val session = LlamaBridge.createSession("chat") ?: error("sessions not supported")
val chat = ManagedChatSession(session.asPort(), contextSize = 4096)

fun ask(history: List<ChatMessage>, callback: GenStream) {
    ChatRunner.stream(
        managed = chat,
        system = "You are a helpful assistant.",
        messages = history,
        contextTokens = 4096,
        onDelta = { callback.onDelta(it) },
        onComplete = { callback.onComplete() },
        onError = { callback.onError(it) },
    )
}

// When you are done, or before loading another model:
chat.close()
```

You can also call `chat.stream(maxTokens, callback) { windowed -> prompt }` directly. `render(false)` must return the whole history and `render(true)` the history cut to fit the context. Both return `null` when the model has no chat template, in which case `stream` returns `false` and does nothing.

### Stopping a turn

`chat.requestStop()` cancels the running turn. The cache may then hold more text than was reported to your callback, so the next call rebuilds it instead of trusting it. `ChatRunner` calls `requestStop()` for you when it ends a turn early at `maxTokens` or a stop sequence.

### Requirements and limits

- Eviction needs a model whose KV cache can shift. For the others, `ManagedChatSession` rebuilds from a shorter prompt, as in case 3 above.
- The session has its own context, so it uses memory on top of the one `LlamaBridge.generateStream` uses. For a 4096-token context that is about one extra KV cache.
- Only one stream at a time per `ManagedChatSession`. Use one per conversation.
- Models are tied to sessions. Close the session before you load another model.
- On WASM, `stream` returns before it finishes. The turn is recorded when you make the next call.

## `SessionContextWindow`

If you do your own prompt building and only want the eviction, use `SessionContextWindow` on its own. It measures each turn as the growth of `session.tokenCount` across that turn, so it needs no tokenizer, and the cuts always fall on turn boundaries.

```kotlin
val session = LlamaBridge.createSession("chat") ?: error("sessions not supported")
val window = SessionContextWindow(session.asKvCache(), contextSize = 4096)

fun turn(prompt: String, estimatedPromptTokens: Int, maxTokens: Int, callback: GenStream) {
    when (window.makeRoom(estimatedPromptTokens + maxTokens)) {
        SessionContextWindow.Room.Fits,
        SessionContextWindow.Room.Trimmed -> Unit        // send only the new message
        SessionContextWindow.Room.Reset -> {
            // The cache was cleared. Send the system prompt and the history you keep as the prompt.
        }
    }
    window.beginTurn()
    session.stream(prompt, callback)    // blocking
    window.endTurn()
}
```

| Member | Meaning |
|---|---|
| `makeRoom(neededTokens)` | Ensures `neededTokens` more tokens fit. Returns `Fits`, `Trimmed` (old turns were evicted) or `Reset` (it could not evict, so the cache was cleared) |
| `beginTurn()` / `endTurn()` | Call around `stream`. They record how many tokens the turn added |
| `pinnedTurns` | Leading turns that are never evicted. Default `1`, which protects the system prompt when you send it with the first message |
| `safetyTokens` | Headroom kept free below `contextSize`. Default `16` |
| `evictedTurns` | Turns evicted so far. Drop the same number of oldest turns from your own message list, or a later `Reset` will bring them back |
| `reset()` | Clear the cache and the bookkeeping, for example when a new conversation starts |

`tokenCount` blocks while a stream runs, so call `beginTurn()` and `endTurn()` outside `stream`. The window is not thread-safe.

## Choosing

| Situation | Use |
|---|---|
| A chat UI built on `Assistant` | Nothing. It is on by default |
| An agent that holds a long conversation | `reuseKvCache()` in the `Agent { }` block |
| Your own chat loop on `LlamaSession` | `ManagedChatSession`, or `SessionContextWindow` if you build the prompts yourself |
| Short, independent calls | `LlamaBridge.generateStream`. A session gains nothing |
| You need the cache to survive an app restart | `generateContinueStream` with `sessionSave` and `sessionLoad` |
