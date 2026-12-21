---
title: "KV cache and sessions"
weight: 6
---

KV cache reuse is one of the most important performance features for chat-like experiences.
Instead of rebuilding the full prompt state from scratch for every turn, the model can continue from what it has already processed.

There are three ways to use the KV cache:

- **`LlamaSession`** — for streaming multi-turn conversations with an in-memory KV cache that persists across `stream()` calls. Recommended for chat UIs that do not need cross-process persistence.
- **`generateContinueStream`** — streaming multi-turn generation with the global KV cache. Supports `sessionSave`/`sessionLoad` for persistence across restarts. The correct choice when you need both streaming and disk-serialized session state.
- **`generateContinue`** — blocking (non-streaming) continuation. Use when you do not need incremental token delivery.

## Core methods (global)

```kotlin
LlamaBridge.sessionReset()
LlamaBridge.sessionSave(path)
LlamaBridge.sessionLoad(path)
LlamaBridge.generateContinue(prompt)          // blocking
LlamaBridge.generateContinueStream(prompt, callback) // streaming
```

## Fresh turn vs continued turn

### Fresh generation

```kotlin
val answer = LlamaBridge.generate("Explain Kotlin coroutines.")
```

Use this when the request is independent and you do not care about previous turns.

### Continued generation

```kotlin
val answer2 = LlamaBridge.generateContinue("Now show a short example.")
```

Use this when you want the next prompt to continue from the current session state.

## Typical chat flow

```kotlin
LlamaBridge.initGenerateModel(modelPath)

val first = LlamaBridge.generate("Explain Kotlin coroutines in simple words.")
val second = LlamaBridge.generateContinue("Now give one practical example.")
val third = LlamaBridge.generateContinue("Summarize both answers in 3 bullets.")
```

## Saving a session

```kotlin
val sessionPath = "/tmp/demo.session"
val saved = LlamaBridge.sessionSave(sessionPath)
check(saved)
```

This lets you persist the current conversation state across app restarts or later reuse.

## Loading a session

```kotlin
LlamaBridge.initGenerateModel(modelPath)

val loaded = LlamaBridge.sessionLoad(sessionPath)
check(loaded)

val resumed = LlamaBridge.generateContinue("Continue from where we stopped.")
```

## Resetting the session

```kotlin
LlamaBridge.sessionReset()
```

This is useful when the user starts a new conversation but you want to keep the model loaded.

## Streaming with `generateContinueStream`

`generateContinueStream` is the streaming equivalent of `generateContinue`. It uses the global KV cache and is the right choice when you also need `sessionSave`/`sessionLoad` for cross-restart persistence.

Under the hood the C++ implementation:
1. Tokenizes the full new prompt (including BOS).
2. Finds the longest common token prefix between the new prompt and the cached context.
3. Trims the KV cache to that prefix (discards only the diverging tail).
4. Decodes only the new suffix tokens — prior turns are never re-encoded.

This means the performance gain grows with each additional turn, not just the first one.

```kotlin
LlamaBridge.initGenerateModel(modelPath)

// Turn 1 — no prior session, falls back to a fresh stream
LlamaBridge.generateContinueStream("Explain Kotlin coroutines.", object : GenStream {
    override fun onDelta(text: String) = print(text)
    override fun onComplete() {
        println()
        LlamaBridge.sessionSave(sessionPath)   // persist after each turn
    }
    override fun onError(message: String) = println("Error: $message")
})

// Turn 2 — restore the saved session and stream the continuation
LlamaBridge.sessionLoad(sessionPath)
LlamaBridge.generateContinueStream("Now give a short example.", object : GenStream {
    override fun onDelta(text: String) = print(text)
    override fun onComplete() {
        println()
        LlamaBridge.sessionSave(sessionPath)
    }
    override fun onError(message: String) = println("Error: $message")
})
```

`generateContinueStream` falls back to a fresh `generateStream` when no session is active, so it is safe to call for every turn without checking session state first.

## Streaming multi-turn chat with `LlamaSession`

For in-process streaming conversations without disk persistence, `LlamaSession` is the simpler option.
Each `session.stream(...)` call appends the new prompt tokens to the session's existing in-memory KV cache,
so the model retains full memory of previous turns without any explicit save/load.

```kotlin
LlamaBridge.initGenerateModel(modelPath)

val session = LlamaBridge.createSession(name = "chat")
    ?: error("sessions not supported on this platform")

// Turn 1
session.stream("What is Kotlin?", callback)

// Turn 2 — model remembers what was said in turn 1
session.stream("Give me an example of a coroutine.", callback)

// Explicitly reset the KV state when the conversation is over
session.close()
```

The global `LlamaBridge.generateStream(...)` is stateless and does not carry KV context across calls.

See [Concurrent Sessions]({{< relref "concurrent-sessions" >}}) for running multiple independent sessions in parallel.

## Managing context with `discard`

`LlamaSession.stream` is append-only: every call adds the new prompt and the reply to the KV cache.
When the context fills up, the next `stream` call fails with `context full, session reset` and the cache is cleared.

`discard` takes token positions, so you need to know how many tokens each turn took. The SDK does the bookkeeping for you: see [Keeping a chat inside the context window]({{< relref "context-window" >}}) for `SessionContextWindow` and `ManagedChatSession`, which measure each turn, evict whole old turns and fall back to a rebuild when the model cannot shift its cache. The rest of this section shows the raw call.

To free space without losing the whole conversation, evict the oldest turns with `discard(keep, count)`:

```kotlin
val session = LlamaBridge.createSession("chat") ?: error("sessions not supported")

// The system prompt is tokens [0, systemTokens). Measure it right after the first turn.
session.stream(firstPrompt, callback)          // firstPrompt starts with the system prompt
val systemTokens = /* token count of your system prompt */ 120

// Later, before the next turn:
if (session.tokenCount > contextLength * 0.8) {
    val drop = (session.tokenCount - systemTokens) / 2   // drop the oldest half
    if (!session.discard(keep = systemTokens, count = drop)) {
        session.reset()   // fall back: rebuild the prompt from the messages you want to keep
        // ...then send the system message and kept messages as the first stream() call
    }
}
session.stream(nextPrompt, callback)
```

How it works: the native layer removes the KV entries for positions `[keep, keep + count)` and shifts every later position back by `count`, then updates its token bookkeeping.
No tokens are re-decoded, so the cost is negligible compared with a full re-prefill.

Things to keep in mind:

- **Cut on message boundaries.** Positions are token counts, not message counts. If the cut lands in the middle of a turn, the model sees a truncated message. Count the tokens of each message when you build the prompt (for example with the chat template) so you can drop whole turns.
- **Trim in chunks.** Dropping the oldest half occasionally is better than dropping one message at every turn.
- **Check the result.** `discard` returns `false` when the range is invalid or the model's KV cache cannot be shifted. In that case use `reset()` and rebuild the prompt.
- **Positions shift.** Shifting re-rotates the cached keys, so the model reads the remaining history as if it were contiguous. Quality is generally good, but very aggressive trimming can lose context the model still needs.
- **`SlidingWindowMemory` does not do this.** It only trims the Kotlin-side message list. If you keep streaming into the same `LlamaSession`, the model still sees old messages through the KV cache unless you also call `discard`. With `Assistant` or an `Agent` that uses `reuseKvCache()`, the session evicts old turns itself, so prefer `ConversationMemory` there.
- On WASM the result reflects the last state reported by the worker; see [`LlamaSession` on WASM]({{< relref "../api/llamasession#wasm-behaviour" >}}).

## One saved cache per chat

A chat app can give every conversation its own saved state, so reopening a chat continues where it stopped instead of re-reading the whole history. The Llamatik app does this:

- After a reply completes, it calls `sessionSave` with a file named after the chat. Save **after** the stream has finished, not from a callback that can fire while the model is still decoding.
- When a chat is opened, it calls `sessionLoad` for that chat and then sends the next turn with `generateContinueStream`.
- Next to each state it stores a fingerprint of what produced it: the model, the context length and the flash attention setting. A state only loads into the same configuration, so if the fingerprint differs (or `sessionLoad` returns `false`) the file is deleted and the chat falls back to a fresh prefill.
- Editing or removing earlier messages needs no special handling. `generateContinueStream` keeps only the prefix that matches the new prompt and decodes the rest, so a changed history costs speed, never correctness.
- Delete a chat's state with the chat. The file holds the conversation in model form, so treat it like the chat itself. Do not save temporary or private chats.

The app has a **Remember chats** switch in Settings. Turning it off stops saving and deletes everything saved; **Clear saved chat memory** deletes the saved states and keeps the chats.

## Web (WASM)

`sessionSave` and `sessionLoad` work in the browser, with three differences:

- `path` is a key, not a file. The state is stored in IndexedDB under it.
- The worker does the work, so both calls only **queue** the request and return `true` when a model is ready. Requests run in order, so a `generateContinueStream` issued right after `sessionLoad` runs on the restored state. If the load fails in the worker, the context is left empty and the next turn re-reads the history.
- The engine must be built from this version of Llamatik. An older `llamatik_wasm` build does not export the state functions and the calls fail in the worker.

## Choosing between `generateContinueStream` and `LlamaSession`

| | `generateContinueStream` | `LlamaSession` |
|---|---|---|
| Streaming | Yes | Yes |
| KV cache persists across app restarts | Yes (via `sessionSave`/`sessionLoad`) | No |
| Multiple concurrent streams | No (global state) | Yes |
| WASM support | Yes (persisted in IndexedDB) | Yes (serialized) |

## Important limitations

- On WASM, `sessionSave`/`sessionLoad` take a key instead of a file path and report "queued", not "done". See [Web (WASM)](#web-wasm).
- Session files must be used with the same model that created them.
- If no active session exists, both `generateContinue()` and `generateContinueStream()` fall back to fresh generation.
- `LlamaSession.discard` returns `false` on models whose KV cache cannot be shifted; fall back to `reset()`.
- On WASM, `LlamaSession` sessions are queued on a single worker and `stream` does not block. See [`LlamaSession` on WASM]({{< relref "../api/llamasession#wasm-behaviour" >}}).

## When this feature is worth using

Use KV sessions when:
- you are building a chat app
- the user asks follow-up questions
- you want faster continuation across turns
- you are streaming and need the model to remember previous turns

Skip it when:
- every request is independent
- you deliberately want each run to start with a clean state
