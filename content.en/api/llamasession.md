---
title: "LlamaSession"
weight: 6
---

`LlamaSession` is an isolated inference session with its own KV cache and cancel flag.
It is the right tool when you need multiple independent generation streams running concurrently.

Create sessions via `LlamaBridge.createSession()`. Dispose with `close()` when done.

## Platform support

- **Android**: supported
- **iOS**: supported
- **JVM / Desktop**: supported
- **WASM**: supported, with differences (see [WASM behaviour](#wasm-behaviour))

## Public API

```kotlin
expect class LlamaSession {
    val name: String
    val tokenCount: Int
    fun stream(prompt: String, callback: GenStream)
    fun reset()
    fun discard(keep: Int, count: Int): Boolean
    fun cancel()
    fun close()
}
```

## Creating a session

Sessions are created from `LlamaBridge` after a generation model has been loaded.
Pass a human-readable name to identify the session in your UI:

```kotlin
LlamaBridge.initGenerateModel(modelPath)

val session = LlamaBridge.createSession(name = "Chat #1")
    ?: error("model not loaded or sessions not supported on this platform")

println(session.name) // "Chat #1"
```

The `name` parameter is optional and defaults to an empty string.
Each call to `createSession()` returns a new independent session.

## `stream(prompt, callback)`
Streams tokens for the given prompt into the callback.
This call blocks until the stream finishes or is cancelled.
Always call it from a background thread.

```kotlin
session.stream(
    prompt = "Explain Kotlin Flows in simple terms.",
    callback = object : GenStream {
        override fun onDelta(text: String) = print(text)
        override fun onComplete() = println("\nDone")
        override fun onError(message: String) = println("Error: $message")
    }
)
```

## `reset()`
Clears the session's KV cache so the next `stream` call starts a fresh context.
Do not call while `stream` is running.

```kotlin
session.reset()
```

## `tokenCount`
The number of tokens currently held in the session's KV cache (prompt plus generated tokens), or `-1` if the session is invalid.
Use it to decide when the context is getting full and a `discard` is due.

```kotlin
if (session.tokenCount > contextLength * 0.8) { /* time to trim */ }
```

## `discard(keep, count)`
Evicts `count` tokens starting at position `keep` from the session's KV cache and shifts the remaining tokens down.
The session keeps its cache, so you avoid the full re-prefill that `reset()` followed by a rebuilt prompt would cost.

- Tokens `[0, keep)` are preserved. Use this for the system prompt.
- Tokens `[keep, keep + count)` are removed.
- Tokens after `keep + count` move back by `count` positions, and the next `stream` call appends after them.

Returns `true` on success. Returns `false` and leaves the session unchanged when:

- `keep < 0` or `count <= 0`
- `keep + count > tokenCount`
- the model's KV cache cannot be shifted (some architectures do not support it)

Do not call it while `stream` is running.

```kotlin
// Drop the oldest ~half of the conversation, keeping the system prompt
val systemTokens = 120 // tokens of the system prompt, see below
val dropCount = (session.tokenCount - systemTokens) / 2

if (!session.discard(keep = systemTokens, count = dropCount)) {
    // Not supported or invalid range: fall back to reset + rebuilt prompt
    session.reset()
}
```

See [Managing context with `discard`]({{< relref "../guides/kv-cache-and-sessions#managing-context-with-discard" >}}) for a full walkthrough. To avoid counting tokens yourself, wrap the session in `SessionContextWindow` or `ManagedChatSession`; see [Keeping a chat inside the context window]({{< relref "../guides/context-window" >}}).

## WASM behaviour

On WASM every session lives in the shared llama worker (a single thread). Each session has its own KV cache, but the differences are:

- **Not concurrent.** Requests from different sessions are queued and run one at a time, in order.
- **`stream` does not block.** It returns immediately and delivers results through the callback, like `LlamaBridge.generateStream` on the web.
- **No chat template.** Pass an already formatted prompt.
- **Sampling follows `updateGenerateParams`.** `temperature`, `maxTokens`, `topP`, `topK` and `repeatPenalty` apply. Each session uses the context size and batch size the model was loaded with.
- **`cancel()` ends the running reply.** The worker generates one step at a time, so a stop request is handled between tokens. It stops whichever session is streaming, because only one runs at a time. What was generated so far stays in the cache.
- **`tokenCount` and `discard` use the last state reported by the worker.** `discard` returns `true` when the range is valid for that state and the model can shift its cache; the worker applies it in order after any pending `stream`, and corrects `tokenCount` if it rejects the request.
- **Memory.** Each session allocates its own context (the `contextLength` the model was loaded with, 4096 by default), and the WASM heap is limited to 2 GB. Close sessions you no longer need.
- `createSession()` is asynchronous inside the worker, so a failure (for example out of memory) is reported by the first `stream` call.

## `cancel()`
Cancels an in-progress `stream` call for this session.
Other sessions running concurrently are not affected.

```kotlin
session.cancel()
```

## `close()`
Releases the native resources associated with this session.
Do not call while `stream` is still running.

```kotlin
session.close()
```

## Concurrent sessions example

```kotlin
LlamaBridge.initGenerateModel(modelPath)

val sessionA = LlamaBridge.createSession(name = "Forest") ?: error("not supported")
val sessionB = LlamaBridge.createSession(name = "City") ?: error("not supported")

val threadA = thread {
    sessionA.stream("Describe a forest at dawn.", callbackA)
}
val threadB = thread {
    sessionB.stream("Describe a city at night.", callbackB)
}

threadA.join()
threadB.join()

sessionA.close()
sessionB.close()
```

Each session maintains its own KV state.
Sessions do not share context — `sessionA`'s history does not affect `sessionB`.

## When to use sessions vs the global bridge

| Scenario | Recommendation |
|---|---|
| Single-user chat interface | `LlamaBridge.generateStream(...)` |
| Side-by-side generation (compare two prompts) | `LlamaSession` ×2 |
| Batched per-user inference in a server process | One `LlamaSession` per user |
| Background summarization while chat is active | `LlamaSession` for background task |
