---
title: "Agent Platform (v2.0)"
weight: 15
---

`com.llamatik:sdk-agent` is the Agent Platform runtime. It turns a user message into a plan of tool calls, checks permissions and asks for confirmation before running them, records what ran in an audit log, and then answers from the results. It also provides companion profiles, persistent memory and a workflow engine.

Add it:

```kotlin
implementation("com.llamatik:sdk-agent:<version>")
```

`sdk-agent` depends on `sdk`, so you do not need to declare both when using the platform.

## Architecture

```
┌──────────────────────────────────────┐
│           Your application           │
└───────────────┬──────────────────────┘
                │ processMessage()
┌───────────────▼──────────────────────┐
│           AgentRuntime               │
│  • AgentPlanner: message → plan      │
│  • CompanionProfile (system prompt)  │
│  • AgentMemory context               │
│  • observe loop for web tools        │
└───────────────┬──────────────────────┘
                │ one step at a time
┌───────────────▼──────────────────────┐
│       AgentExecutionEngine           │
│  1. is the tool available here?      │
│  2. PermissionManager.checkAll       │
│  3. ConfirmationPolicy → handler     │
│  4. ToolDefinition.execute           │
│  5. AgentAuditRepository.append      │
└───────────────┬──────────────────────┘
                │
┌───────────────▼──────────────────────┐
│  ToolRegistry  │  ActionRegistry     │
└───────────────┬──────────────────────┘
                │
┌───────────────▼──────────────────────┐
│  com.llamatik:sdk  │  :core          │
└──────────────────────────────────────┘
```

## Creating an AgentRuntime

Use the builder. A runtime needs a `PermissionManager`, an `AgentMemory` and an `AgentAuditRepository`; everything else has a default. The stores are backed by a `Settings` instance (multiplatform-settings), so they survive restarts.

```kotlin
import com.llamatik.sdk.agent.audit.AgentAuditRepository
import com.llamatik.sdk.agent.memory.AgentMemory
import com.llamatik.sdk.agent.permissions.PermissionManager
import com.llamatik.sdk.agent.permissions.PermissionRepository
import com.llamatik.sdk.agent.registry.ToolRegistry
import com.llamatik.sdk.agent.runtime.AgentRuntime

val registry = ToolRegistry()   // register tools here, see "Built-in tools"

val runtime = AgentRuntime.Builder()
    .toolRegistry(registry)
    .permissionManager(PermissionManager(PermissionRepository(settings)))
    .agentMemory(AgentMemory(settings))
    .auditRepository(AgentAuditRepository(settings))
    .platformId("my-app")
    .build()
```

Other builder methods: `actionRegistry`, `capabilityRegistry`, `workflowRegistry`, `confirmationHandler`, `confirmationPolicy`, `companionProfile` and `capabilityProvider`. `build()` throws if the permission manager, memory or audit repository is missing.

## Processing a message

`processMessage` returns a `Flow<AgentRuntimeEvent>`. The runtime plans, runs the tools the user allowed, and streams the answer:

```kotlin
runtime.processMessage(
    userMessage = "Remind me to call Alex tomorrow at 9",
    conversationHistory = history,          // List<ChatMessage>
    sessionId = "session-1",
).collect { event ->
    when (event) {
        is AgentRuntimeEvent.Planning -> showStatus("Thinking…")
        is AgentRuntimeEvent.Executing -> showStatus(event.detail.ifBlank { event.displayName })
        is AgentRuntimeEvent.ResponseDelta -> append(event.chunk)
        is AgentRuntimeEvent.ConversationalResponse -> show(event.text)
        is AgentRuntimeEvent.Completed -> done(event.response)
        is AgentRuntimeEvent.Failed -> showError(event.message)
        else -> Unit
    }
}
```

The full list of events is under [Runtime events](#runtime-events).

## Companion profiles

A `CompanionProfile` describes the assistant's persona. The runtime sends the profile's `systemPrompt` to the model. The other fields (`responseStyle`, `memoryEnabled`, `planningAggression`, `verbosity`, `toolPreference`) are there for your own UI and logic; the runtime does not act on them.

| Profile | Persona | Prompt |
|---|---|---|
| `CompanionProfiles.Assistant` (default) | `ASSISTANT` | Precise and helpful, concise |
| `CompanionProfiles.Professional` | `PROFESSIONAL` | Formal and results-oriented. Prefers calendar, reminder and contacts tools. |
| `CompanionProfiles.Friendly` | `FRIENDLY` | Warm and conversational |
| `CompanionProfiles.Companion` | `COMPANION` | Empathetic, remembers preferences |
| `CompanionProfiles.Pet` | `PET` | Playful and expressive |

```kotlin
val runtime = AgentRuntime.Builder()
    // ...
    .companionProfile(CompanionProfiles.Professional)
    .build()

// Or make your own:
val tutor = CompanionProfiles.Assistant.copy(
    systemPrompt = "You are a patient maths tutor.",
    responseStyle = "patient",
)
```

`CompanionProfiles.forPersona(persona)` returns the profile for a `CompanionPersona`.

## Permissions and confirmation

Before a tool runs, `AgentExecutionEngine` checks two things.

**Permissions.** Each tool lists the permissions it needs (`requiredPermissions`, ids from `KnownPermissions`). The `PermissionManager` returns a state for each one. If any is `DENIED`, the tool does not run and the step is recorded as denied.

| State | Meaning |
|---|---|
| `GRANTED` | Allowed. A grant also needs the platform to agree (`platformPermissionCheck`), otherwise it counts as denied. |
| `DENIED` | Blocked |
| `ASK_EVERY_TIME`, `REQUIRE_CONFIRMATION` | Not blocked by the manager. Use these to mark permissions your UI should ask about. |
| `NOT_SET` | Nothing stored. The `PermissionPolicy` decides (default `ASK_EVERY_TIME`, with optional per-permission `overrides`). |

```kotlin
val repository = PermissionRepository(settings)
val permissions = PermissionManager(
    repository = repository,
    policy = PermissionPolicy(
        defaultState = PermissionState.ASK_EVERY_TIME,
        overrides = mapOf(KnownPermissions.CLIPBOARD to PermissionState.GRANTED),
    ),
    platformPermissionCheck = { id -> myPlatform.hasPermission(id) },
)

permissions.grant(KnownPermissions.CALENDAR)
permissions.deny(KnownPermissions.CONTACTS)
```

**Confirmation.** A tool also has a `riskLevel` (`LOW`, `MEDIUM`, `HIGH` or `CRITICAL`). The `ConfirmationPolicy` decides which levels need the user's approval: by default `HIGH` and `CRITICAL`, not `LOW` or `MEDIUM`, with `toolOverrides` for single tools. When approval is needed, your `ConfirmationHandler` is called. If it returns `false`, throws, or none is set, the step is cancelled.

```kotlin
val runtime = AgentRuntime.Builder()
    // ...
    .confirmationPolicy(ConfirmationPolicy(alwaysConfirmMedium = true, toolOverrides = mapOf("contacts.search" to true)))
    .confirmationHandler { request ->
        // request.toolDisplayName, request.humanReadableDescription, request.argumentsSummary, request.riskLevel
        askUser(request)        // return true to allow
    }
    .build()
```

The default handler refuses everything, so a tool that needs confirmation does not run until you provide one. All the tools shipped today are `LOW` risk.

## Built-in tools

Tools are `ToolDefinition`s in a `ToolRegistry`. The ones that touch the device take an action executor, which is how the app connects them to the platform. The app registers them like this:

```kotlin
registry.registerTool(CreateCalendarEventTool(executor("calendar.create_event"), supported("calendar.create_event")))
registry.registerTool(OpenUrlTool(executor("browser.open_url"), supported("browser.open_url")))
// ... and the others in the table
registry.registerWebTools(webSettings, consent)   // see "Agent web search"
```

| Tool | Id | Description | Platforms |
|---|---|---|---|
| `CreateCalendarEventTool` | `calendar.create_event` | Creates a calendar event. On desktop it opens an `.ics` file for the user to confirm. | Android, iOS, desktop |
| `CreateReminderTool` | `reminder.create` | Creates a reminder. On desktop it opens an `.ics` file. | Android, iOS, desktop |
| `OpenUrlTool` | `browser.open_url` | Opens a URL in the browser | Android, iOS, desktop |
| `ClipboardTool` | `clipboard.copy` | Copies text to the clipboard | Android, iOS, desktop |
| `OpenAppTool` | `apps.open` | Opens an app | Android, iOS |
| `ShareTool` | `share.content` | Opens the share sheet | Android, iOS |
| `NotificationTool` | `notifications.post` | Posts a notification | Android, iOS |
| `SearchContactsTool` | `contacts.search` | Searches contacts | Android, iOS |
| `OpenSettingsTool` | `settings.open` | Opens system settings | Android, iOS |
| `WebSearchTool` | `web.search` | Searches the web, then reads the top results. **Opt-in.** | All |
| `WebFetchTool` | `web.fetch` | Reads one web page. **Opt-in.** | All |

A tool whose platform check fails is reported as unavailable and is not offered to the model. The web tools stay hidden until the user turns web search on. See [Agent web search](../agent-web-search/).

### Tools for the Agent Framework

The `Agent { }` DSL in `com.llamatik:sdk` has its own small set of `AgentTool`s for pure computation. They need no platform access:

| Tool | Id | Description |
|---|---|---|
| `CalculatorTool` | `calculator` | Evaluates `+ - * / % ^` and parentheses |
| `DateTimeTool` | `datetime` | Current date and time |
| `UuidTool` | `uuid` | Generates UUIDs |
| `RandomTool` | `random` | Random numbers |

```kotlin
Agent {
    tools {
        builtIns()          // all four
        // or: calculator(); datetime(); uuid(); random()
    }
}
```

## Web tools and the observe loop

The web tools (`web.search`, `web.fetch`) are registered separately with `registerWebTools(...)` and stay hidden from the model until the user turns web search on. They are the only tools whose output the model must read before it can answer, so after `web.*` steps run, their output goes back to the model (`PlannerRequest.observations`) for up to 2 rounds. See [Agent web search](../agent-web-search/) for consent, search engines, safety limits and what the chat shows.

## Calendar and reminders on desktop

Calendar and reminders used to exist only on Android and iOS, so on macOS the model never saw a calendar tool and invented one. On desktop, `DesktopCalendarAction` and `DesktopReminderAction` write a temporary `.ics` file and open it. On macOS, Calendar.app shows its import dialog with the event filled in, and the user confirms there. The tool result says so, so the model does not claim the event was already added.

`IcsCalendar` (common code) builds the file: floating local times, all-day events when there is no time, events that run past midnight, a start-time alarm for reminders, text escaping and line folding by octets for accented and CJK text. Both tools list `JVM` as a supported platform, and the desktop capability provider marks Calendar and Reminders as available.

## Runtime events

`AgentRuntime` reports what it is doing as `AgentRuntimeEvent`s. Besides `Planning`, `PlanReady`, `Executing`, `StepCompleted`, `ResponseDelta`, `Completed` and `Failed`, a UI can show:

| Event | Meaning |
|---|---|
| `Executing(stepId, toolId, displayName, detail)` | A step is running. `detail` says what it works on, such as `“coffee machines”`, and is empty for most tools. |
| `Sources(sources)` | The pages the answer is based on, sent just before it completes |
| `UnverifiedLinks` | The answer has a link that nothing looked up contained |
| `WebLookupFailed(message, declined)` | The search failed or the user declined, so the model was not asked to answer |
| `ModelFormatWarning` | The plan had to be read out of free text, so the model does not reliably support tools |

The planner is also built to cope with small models: fenced plans run, a plan that leaks into the stream is held back, tool calls written as text run as one-step plans, and an unreadable plan gives a plain message instead of raw JSON. The details are in [Agent web search](../agent-web-search/#when-the-model-does-not-follow-the-tool-format).

## Custom tool registration

Implement `ToolDefinition` and register it:

```kotlin
class WordCountTool : ToolDefinition {
    override val id = "text.word_count"
    override val displayName = "Word count"
    override val description = "Counts the words in a text."
    override val schema = ToolSchema(listOf(ToolParameter("text", "string", "The text to count")))
    override val metadata = ToolMetadata(
        category = ToolCategory.UTILITIES,
        capabilities = emptySet(),
        supportedPlatforms = setOf(SupportedPlatform.ALL),
    )
    override val availability = ToolAvailability.Available
    override val requiredPermissions = emptySet<String>()

    override suspend fun execute(arguments: Map<String, String>): ToolResult {
        val text = arguments["text"] ?: return ToolResult.Failure("No text given")
        return ToolResult.Success("${text.split(Regex("\\s+")).count { it.isNotBlank() }} words")
    }
}

registry.registerTool(WordCountTool())
```

Arguments are strings. A tool returns `Success`, `Failure`, `Unsupported` or `PermissionDenied`. `requiredPermissions` use the ids in `KnownPermissions` (`calendar`, `network`, `open_url`, …) and are checked by the `PermissionManager` before the tool runs.

## Audit log

Every step the engine handles is recorded in `AgentAuditRepository`, including blocked, unsupported and cancelled ones. It keeps the most recent 1,000 entries in `Settings`.

```kotlin
val recent: List<AgentAuditEntry> = runtime.auditRepository.getRecent(limit = 50)
val calendarCalls = runtime.auditRepository.getByTool("calendar.create_event")
runtime.auditRepository.clearAll()
```

An `AgentAuditEntry` has `id`, `toolId`, `toolDisplayName`, `argumentsSummary`, `durationMs`, `success`, `failure`, `platform`, `riskLevel`, `createdAtMs` and `sessionId`. The functions are `suspend`. An entry records the arguments, each value cut to 50 characters, and not the tool's output. For web tools that means the search text and the address, which are stored on the device.

## Workflow engine

`AgentWorkflowEngine` runs a fixed list of tool steps and reports each step's status as a `Flow`. Each step names a tool, builds its arguments from the outputs of earlier steps, can be skipped by a condition, and can retry:

```kotlin
val workflow = AgentWorkflow(
    id = "morning",
    name = "Morning briefing",
    description = "Read the weather page, then remind me",
    steps = listOf(
        WorkflowStep(
            id = "page",
            name = "Read the forecast",
            toolId = "web.fetch",
            argumentsBuilder = { mapOf("url" to "https://example.com/forecast") },
            retryPolicy = RetryPolicy(maxAttempts = 2, delayMs = 500),
        ),
        WorkflowStep(
            id = "remind",
            name = "Set a reminder",
            toolId = "reminder.create",
            argumentsBuilder = { outputs -> mapOf("title" to "Forecast: ${outputs["page"].orEmpty().take(80)}") },
            condition = { outputs -> outputs["page"]?.isNotBlank() == true },
        ),
    ),
    stopOnError = true,
)

val engine = AgentWorkflowEngine { toolId, arguments ->
    // run the tool however your app does; return its output text, or throw to fail the step
    runTool(toolId, arguments)
}
engine.execute(workflow).collect { step -> println("${step.stepId}: ${step.status}") }
```

Statuses are `PENDING`, `RUNNING`, `SUCCEEDED`, `FAILED` and `SKIPPED`. With `stopOnError`, a step that fails after its attempts ends the workflow. The engine runs whatever executor you give it, so permissions, confirmation and auditing apply only if your executor goes through them. `WorkflowRegistry` (set with `Builder.workflowRegistry`) keeps the workflows you register, and `WorkflowRepository` saves their name and description in `Settings`. The runtime does not start workflows by itself.

## Persistent memory

`AgentMemory` keeps short notes about the user in `Settings`, up to 200 entries of at most 500 characters each. Each note has a type (`PREFERENCE`, `HABIT`, `FAVORITE_APP`, `FREQUENT_TOOL`, `RECURRING_REMINDER`, `FACT` or `CUSTOM`), optional tags, and can be switched off without deleting it.

```kotlin
val memory = runtime.agentMemory

val note = memory.add("Prefers meetings after 10:00", MemoryType.PREFERENCE, tags = listOf("calendar"))
memory.search("meetings")                 // matches the text and the tags
memory.getByType(MemoryType.PREFERENCE)
memory.update(note.id, "Prefers meetings after 11:00")
memory.setEnabled(note.id, false)         // kept, but no longer used
memory.delete(note.id)
```

On every message the runtime adds the enabled notes to what the model sees (`buildContextBlock`, at most 15 notes and 600 characters, marked as persistent memory).
