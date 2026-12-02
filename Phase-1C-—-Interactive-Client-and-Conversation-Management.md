# Phase 1C — Interactive Client and Conversation Management

## 1. Overview

Phase 1B established the core coding agent:

- Synchronous agent loop
- LLM provider abstraction
- Streaming response assembly
- Native tools and permission enforcement
- Run limits and diagnostic tracing

However, an agent engine alone is not a usable coding application.

Phase 1C transforms the headless engine into an interactive, local-first coding harness.

The main objective is to support continuous interaction with the agent without coupling the agent core to a specific user interface.

### Design in one sentence

Keep the existing agent engine simple and sequential; surround it with a responsive client, durable session storage, project guidance and safe execution boundaries.

The guiding question for each design is: **What problem are we solving, who should own the solution, why this approach, what do we give up, and what does the user get?**

Phase 1C is a functional MVP, not a fully optimized coding agent. Context compaction, cache telemetry, skills and parallel agents are not required for this phase.

---

## 2. The Problems

### Problem 1 — A synchronous agent blocks user interaction

An agent may spend considerable time waiting for:

- LLM responses
- Tool execution
- Shell commands
- User permission approval

Running everything directly inside the UI event loop would make the interface unresponsive.

However, making the entire agent engine asynchronous would introduce unnecessary concurrency and state-management complexity.

### Problem 2 — A single prompt is not a conversation

Phase 1B executes an individual user request.

A practical coding assistant must remember previous messages, tool calls and tool results across multiple user turns.

Reconstructing conversation history from displayed terminal text is unreliable because the rendered text does not preserve the complete model protocol.

### Problem 3 — Conversations disappear when the application exits

Without persistence, restarting GoCode loses the conversation.

The user should be able to continue working on an existing task without resending the entire conversation manually or re-executing historical tools.

### Problem 4 — The agent lacks project-specific guidance

Different repositories have different:

- Coding conventions
- Architecture decisions
- Testing requirements
- Development workflows

The agent needs to discover these instructions automatically.

### Problem 5 — Context grows continuously

Every user message, assistant response, reasoning block and tool result increases the context sent to the model.

Without measurement and limits, long conversations can consume excessive resources or exceed provider limits.

### Problem 6 — Raw streaming output is difficult to understand

Users need to distinguish:

- Waiting for the model
- Provider-exposed reasoning
- Assistant responses
- Tool requests
- Permission approvals
- Shell output
- Completed, failed and cancelled operations

These are different events and should not be treated as one undifferentiated text stream.

---

## 3. Architecture

```mermaid
flowchart TD
    User[User] --> TUI[Terminal UI]

    TUI --> Commands[Slash Command Dispatch]
    TUI --> Controller[Async Client Controller]
    TUI --> LocalIO[Local I/O Tasks]

    LocalIO --> Sessions[Session Store]
    LocalIO --> Instructions[Instruction Loader]

    Controller --> Agent[Synchronous Agent Core]
    Agent --> Provider[LLM Provider]
    Agent --> Executor[Tool Executor]

    Executor --> Permission[Permission Policy]
    Permission --> Tools[Native Tools]

    Executor -->|Approval request| Controller
    Controller -->|Approval response| Executor

    Agent -->|Normalized events| Queue[Bounded Event Queue]
    Queue --> TUI

    Agent -->|Completed conversation| Controller
    Controller --> LocalIO

    Commands --> LocalIO
```

The architecture separates three responsibilities:

| Layer | Responsibility |
|---|---|
| Client | User interaction, concurrency, rendering and persistence |
| Agent core | Model interactions, conversation orchestration and run limits |
| Infrastructure | Provider communication, native tools and process execution |

The agent core does not import the TUI.

This allows another client, such as a desktop GUI, to reuse the agent engine without rewriting its orchestration logic.

### Why these boundaries?

The UI should know how to display an approval request, but not how to decide whether a tool is permitted. The core should know how to run a conversation, but not how to render a terminal. The provider adapter should know the API protocol, but not manage local sessions.

Think of the client as a driver and the agent as an engine. Replacing the driver should not require rebuilding the engine.

**Result:** The one-shot CLI and interactive TUI use the same execution pipeline. A future desktop client can reuse the core. The dependency direction is enforced by architecture tests, not merely a diagram.

---

## 4. Synchronous Core, Asynchronous Client

The most important architectural decision in Phase 1C is to keep the agent core synchronous.

The client runs the agent inside a worker goroutine.

```text
UI event loop
      |
      | Start run
      v
Agent worker goroutine
      |
      | Emit events
      v
Bounded event queue
      |
      v
UI event loop
```

The controller is responsible for:

- Starting the worker
- Delivering events
- Requesting approval
- Receiving approval decisions
- Cancelling the run
- Collecting the terminal result

The agent remains responsible for executing its model-tool loop.

### Why not make the entire agent asynchronous?

The agent loop is naturally sequential:

1. Request a model response.
2. Assemble and validate the response.
3. Execute authorized tools.
4. Append tool results.
5. Request the next model response.

Adding concurrency to this entire workflow would make ordering, permissions and error handling more difficult.

Concurrency belongs at the boundary where it provides value.

### How goroutines and channels cooperate

The client starts a worker goroutine for one agent run. The UI continues processing keyboard and rendering events. A channel carries normalized events from the worker to the UI; the worker does not mutate UI state directly.

The controller uses a buffered event channel (capacity 16), a separate completion signal and a stored terminal result. Approval uses a separate one-decision mailbox.

In Go, a blocking channel operation parks the goroutine rather than requiring a busy-poll loop. A `select` can wait for either an event or cancellation; it executes one ready case, not all cases.

This resembles a small in-process queue, not Kafka: it is temporary, bounded and not durable. No external broker is needed for communication within a single local application.

The distinction matters: asynchronous UI does **not** imply parallel model or tool execution.

Tools currently run sequentially, making their ordering and side effects easier to reason about. Future parallel execution needs dependency and resource coordination.

### Backpressure

The event queue is bounded.

If the client consumes events more slowly than the agent produces them, the producer waits.

Event delivery uses the effective execution context, including the agent runtime deadline.

Cancellation and runtime expiry can release a blocked event producer.

The final run result is published independently of the event queue, allowing the worker to terminate even when the UI stops consuming intermediate events.

### Trade-off

- Predictable execution and simpler core logic
- Responsive user interface
- Bounded event memory
- Additional client lifecycle management
- Intermediate events may be dropped during cancellation
- Parallel agent execution is not implemented yet

**Result:** The user can scroll, inspect an approval or press Escape while a run is active. A slow consumer cannot grow the queue without bound. Cancellation can unblock a waiting producer, and the terminal result is available separately after the worker finishes.

An abandoned consumer must cancel or continue draining events; the queue is not a reliable durable log.

---

## 5. Event-Driven Terminal Interface

GoCode uses Bubble Tea for the terminal event loop, Lip Gloss for styling and Glamour for Markdown rendering.

The TUI consumes normalized events instead of interpreting raw provider responses.

Example events:

```text
RunStarted
ContextMeasured
ModelStarted
ReasoningDelta
TextDelta
ModelCompleted
ModelUsage
ToolRequested
ToolOutputDelta
ToolCompleted
RunCompleted
RunFailed
RunCancelled
RunLimitReached
```

Each event has a distinct purpose.

The UI translates these events into:

- Streaming Markdown
- Activity indicators and elapsed time
- Expandable reasoning
- Tool execution details
- Approval prompts
- Context usage indicators
- Final execution status

### Why an event-driven UI?

Bubble Tea separates `Model` (state), `Update` (serialized state transitions), `View` (rendering) and commands (`Cmd`, work that returns a message).

The UI owns its state.

A command receives one worker event and delivers it back to `Update`; the next receive is scheduled after handling that event. This avoids concurrent mutation of transcript or approval state.

Local filesystem work also runs outside the UI update loop. Even a slow session sync should not freeze keyboard interaction.

Rendering is derived from state, not from worker goroutines writing directly to the terminal.

Example: while a shell command is running, its output arrives as events and the UI can display a spinner, update the transcript and process cancellation without blocking on the command.

### Tool output

Shell stdout and stderr are streamed incrementally.

Each output delta is correlated with its tool call ID.

The transcript maintains one execution entry per tool call.

When the tool finishes, the authoritative outcome replaces provisional streamed output rather than duplicating it.

**Why both a delta and a final outcome?**

A command might print `Migration completed` and then fail to commit.

Live output is useful feedback, not proof of success.

`ToolOutputDelta` is provisional display data; the final structured outcome is authoritative.

Bounded output and a bounded transcript prevent unlimited memory growth.

Display truncation does not silently rewrite the model's normalized conversation.

### Reasoning

Provider-exposed reasoning is represented separately from answer text.

DeepSeek thinking mode is opt-in.

Reasoning required by the provider is preserved across tool interactions and subsequent requests.

Required current-turn reasoning must be preserved for subsequent DeepSeek tool-loop requests. The adapter rejects incompatible current-turn tool-call history before sending the next request; it does not fabricate missing reasoning.

Do not assume a later encoding error can undo a tool that already executed.

GoCode does not invent reasoning when a provider does not expose it.

Thinking is a model capability, not a second agent loop.

The adapter translates the provider's exposed reasoning into normalized events, so neither the core nor the TUI needs to understand DeepSeek's wire format.

Hiding reasoning is a display choice; it must not remove context that a provider needs.

Reasoning text is also not the model's KV cache (internal attention tensors).

**Result:** The user can inspect the progress of an operation instead of staring at an undifferentiated stream. The same core loop works with thinking enabled or disabled. Live credentialed thinking-mode behaviour still needs separate verification.

### Trade-off

- Better observability and user feedback
- Provider-independent event rendering
- More event types and transcript state
- Markdown rendering adds CPU and dependency overhead
- Terminal width, Unicode and navigation remain imperfect in the MVP

---

## 6. Permission Approval

The client does not own the permission policy.

Permission enforcement remains inside the tool executor.

### Problem and design

If permission checking lived only in the TUI, a future GUI or CLI could bypass it or accidentally implement different rules.

The executor is the mandatory gate for every tool invocation through the shared pipeline. The client only collects a human decision.

A tool first prepares an operation (validates and captures arguments without performing the requested side effect).

The executor checks policy, requests approval when necessary, checks cancellation again, and only then invokes the operation.

An approval belongs to one exact tool call, not to all future commands.

```mermaid
sequenceDiagram
    participant A as Agent
    participant E as Executor
    participant C as Client
    participant U as User

    A->>E: Tool request
    E->>E: Validate arguments and policy
    E->>C: Approval request
    C->>U: Display proposed action
    U->>C: Allow or deny
    C->>E: Approval response
    E->>E: Recheck cancellation
    E-->>A: Tool outcome
```

Approval requests are associated with individual tool calls.

Each request accepts at most one decision.

The executor remains the authority that decides whether an operation may execute.

This prevents different clients from implementing conflicting permission policies.

| Capability | Read-only mode | Default mode | Full-access mode |
|---|---|---|---|
| Read | Allow | Allow | Allow |
| Write/edit | Deny | Ask | Allow |
| Shell | Deny | Ask | Allow |

In default mode, an operation requiring approval is denied if no approver is available.

Full-access mode removes these approval prompts; it is not an OS sandbox or a bypass of argument validation.

**Example:** the agent prepares an edit and the TUI shows a diff. If the user presses Escape before approving, the approval wait exits and the proposed edit is not executed. The UI remains responsive because it is not running the agent loop itself.

**Result:** Permissions apply consistently across clients. An AGENTS.md file or a model response cannot grant itself more authority.

### Trade-off

- Centralized security policy
- Replaceable user interface
- More coordination between the worker and client
- Approval introduces a deliberate pause in execution

---

## 7. Conversation Management

Phase 1C extends the synchronous core with an explicit conversation boundary.

```go
type ConversationInput struct {
    History         []provider.Message
    Instructions    string
    Prompt          string
    MaxContextBytes int
}
```

The agent receives completed history, project instructions, a new user prompt and a context budget.

It returns coherent conversation history:

```go
type ConversationResult struct {
    Messages     []provider.Message
    Usage        provider.Usage
    ContextBytes int
}
```

Conversation history includes normalized:

- User messages
- Assistant text
- Provider reasoning
- Tool calls
- Tool results

Historical tool calls are context, not executable requests.

The agent validates message ordering and tool-call correlation before continuing.

### Why an explicit conversation boundary?

Each model request needs structured messages, not a screenshot or formatted terminal log.

The canonical request builder adds project instructions, completed history, the current prompt and ordered tool definitions.

During the loop, the agent appends assistant messages and correlated tool results.

The completed result is returned to the client for persistence; failed turns do not become completed history.

A tool result with call ID `001` must refer to a preceding assistant tool call with ID `001`.

If that relationship is broken, history is invalid.

This is why future context trimming must understand conversation structure instead of deleting random messages.

### Why not save the UI transcript?

Rendered output is a presentation of the conversation.

It is not the authoritative conversation itself.

For example, the UI may collapse tool output, truncate text or hide reasoning.

Persisting the normalized conversation preserves the information required by the provider.

### Trade-off

- Reliable multi-turn continuation
- Provider-independent conversation representation
- Additional validation requirements
- Increasing memory and context usage as history grows

**Result:** Follow-up prompts can refer to earlier completed work without re-executing earlier tool calls. UI display limits and formatting do not determine what the model remembers.

---

## 8. Local Session Persistence

Sessions are stored locally using versioned JSONL records.

```text
gocode/
├── settings.json
├── AGENTS.md
└── sessions/
    └── <session-id>.jsonl
```

The default location is the operating system's user configuration directory.

The session log supports four record types:

| Record | Purpose |
|---|---|
| header | Session identity, workspace and version |
| begin | Beginning of a user turn |
| complete | Successfully completed conversation turn |
| abort | Failed or interrupted turn |

Only completed, coherent conversation turns become resumable model history.

### Why JSONL instead of JSON or a database?

JSONL stores one independent JSON record per line.

We can append a new record without parsing and rewriting a large nested JSON document.

SQLite would offer transactions and indexing, but our MVP only needs local, sequential session journaling.

JSONL avoids an additional database dependency.

Example of the record sequence (illustrative, not the exact wire schema):

```jsonl
{"kind":"header","version":1,"id":"..."}
{"kind":"begin","prompt":"Explain auth.go"}
{"kind":"complete","messages":["..."]}
{"kind":"begin","prompt":"Fix the failing test"}
{"kind":"abort"}
```

The `begin` record is appended and synced **before** the agent runs.

This makes an interrupted attempt detectable after a crash.

A `complete` record commits a successful turn; an `abort` record closes an unsuccessful or cancelled attempt.

A `begin` without either terminal record indicates an interrupted turn.

Only completed turns are restored into model history.

### Write versus durability

`file.Write()` may only transfer data into the operating system's page cache.

`file.Sync()` requests synchronization to persistent storage, subject to filesystem and hardware guarantees.

We sync session records because returning success before durable persistence could mislead a user.

If an append fails, the store attempts to truncate back to the prior valid offset and sync the repair; if that fails, durability is uncertain.

A partial last line can be repaired because records are newline-delimited.

A malformed complete record is not silently ignored.

Records are validated for format, session/workspace identity and coherent history.

### Why not persist every token or tool result?

A streaming delta may not be a complete model token, message or tool call.

Persisting every delta would require more writes and a more complex recovery protocol.

Turn-level persistence provides a simple coherent recovery boundary.

Even persisting every token would not restore provider-owned KV cache or guarantee exactly-once side effects.

**Example:** three file reads finish, an edit awaits approval, and the user cancels.

The current turn is aborted; the three read results are not restored into the next session. Previous completed turns remain.

The user may ask the agent to inspect current files again, but no historical command is automatically replayed.

### Interrupted sessions

If the application crashes or a run is cancelled:

- Previously completed history remains available.
- An incomplete trailing record may be repaired.
- An unfinished turn is marked as interrupted.
- Historical tools are not executed again.

### Session locking: why a Go mutex is insufficient

Two GoCode processes have separate address spaces.

A `sync.Mutex` only coordinates callers sharing the same instance.

Both processes could acquire their own mutex and write conflicting histories to the same session.

GoCode instead uses a lock-file protocol based on atomic filesystem creation:

```go
os.OpenFile(lockPath, os.O_CREATE|os.O_EXCL|os.O_WRONLY, 0600)
```

Only one cooperating process can create the lock file.

A second process is rejected instead of writing concurrently.

Normal close removes the lock.

A crash can leave a stale lock: do not blindly delete it while another process may own it.

Kernel-managed file locking (for example, Linux `flock` or Windows `LockFileEx`) is a possible future alternative, not the current implementation.

Session writes are synced to disk. Failed appends are repaired when possible; unrecoverable failures report uncertain durability rather than claiming success.

### Asynchronous local I/O

Session preparation, persistence and switching execute outside the TUI update loop.

The local I/O task temporarily owns the session.

The UI receives the result after the task completes.

Shutdown joins outstanding work before releasing resources.

### Crash recovery is not rollback

Suppose the agent edits a file and then crashes during testing, before recording `complete`.

The file is already modified even though the conversation is not committed.

Replaying the edit or shell command could repeat a side effect.

Think of a payment service that crashes after a gateway charges a customer but before saving the success record: it should inspect the current state rather than blindly charge again.

**Result:** GoCode restores the last durable completed turn, warns about interrupted execution and leaves existing workspace changes alone.

It cannot guarantee atomicity between arbitrary filesystem/shell side effects and the session journal.

Undo/checkpoints would be a separate feature.

### Trade-off

- Simple local persistence without a database
- Recoverable session history
- Explicit ownership and durability semantics
- Additional filesystem latency
- OS filesystem operations may not be immediately interruptible
- Stale locks may require manual recovery
- Session contents are sensitive and not encrypted

A failed conversation turn may already have modified files.

Conversation rollback is not filesystem rollback.

---

## 9. AGENTS.md and Configuration

GoCode automatically loads project guidance before each prompt.

Instructions are loaded in increasing precedence:

```text
Global AGENTS.md
        ↓
Repository-root AGENTS.md
        ↓
Workspace-root AGENTS.md
```

Repository-root discovery does not widen the workspace available to tools.

Project instructions guide the model but cannot grant additional permissions.

### Configuration and instructions have different authority

| Source | Purpose |
|---|---|
| `settings.json` / flags / environment | Configure the actual harness: model, provider, permission mode, context budget and related settings |
| `AGENTS.md` | Tell the model about project conventions, architecture, tests and collaboration preferences |

For example, if global guidance says to use Java and repository guidance says to use Go, the more specific repository guidance wins (unless the workspace provides more specific guidance).

But if repository guidance says to approve all shell commands, the executor still applies its trusted policy.

Loading configuration centrally resolves precedence and validates values once, then injects relevant settings into components.

This is dependency injection and a single source of truth, not a global Singleton: tests may instantiate independent configurations and agents.

Configuration precedence is:

```text
CLI flags
        ↓
Environment variables
        ↓
settings.json
        ↓
Built-in defaults
```

API keys remain environment-only.

The supported provider key variables are removed from child shell environments.

This is not equivalent to OS-level secret isolation.

**Why filter credentials?**

A child shell normally inherits its parent's environment.

Removing supported API key variables reduces accidental leakage through scripts, logs and commands.

It does not prevent an OS user or uncontained process from accessing other resources.

**Result:** Users need not repeat repository conventions or model settings on every startup; the provider and executor do not need to read configuration files themselves.

Instruction discovery remains deterministic, which also helps preserve stable model input prefixes when the files are unchanged.

### Trade-off

- Consistent project-specific behavior
- Instructions refresh before each prompt
- No need to repeatedly explain repository conventions
- Instructions consume context
- Nested per-file instruction discovery is deferred

---

## 10. Context Management

GoCode measures the serialized normalized model request using the same request-construction logic used by the agent.

This includes:

- Project instructions
- Conversation history
- Current prompt
- Tool definitions
- Tool results

The default normalized context budget is 2 MiB.

The client also displays provider-reported input and output token usage when available.

These measurements serve different purposes:

| Measurement | Purpose |
|---|---|
| Normalized request bytes | Local resource budget |
| Provider-reported tokens | Actual reported model usage |

The byte budget is not an exact tokenizer or a model-specific context-window calculation.

A request exceeding the configured budget is rejected before transmission.

No manual or automatic conversation compaction is implemented in Phase 1C.

### Why check before every model interaction?

A single user prompt can cause many model requests and tool results.

Checking only at the first prompt would miss context growth later in the agent loop.

The current policy is **construct → measure → reject if over budget → otherwise send**.

Bytes are a simple provider-independent resource limit, not a token count: the same number of bytes may tokenize differently across languages, code and model tokenizers.

A request below our byte limit may still exceed a provider's actual token window.

The displayed provider usage is reported by the model after an interaction; it is not an exact prediction of the next request's context size.

### Why defer automatic compaction?

Compaction introduces difficult questions:

- Which information should be retained?
- Which tool results can be discarded?
- How do we preserve architectural decisions?
- How do we avoid invalid tool-call history?

Silent history deletion can make the agent less reliable.

For the MVP, explicit limits and starting a new session are preferable.

### Prefix caching: what we already have and what is missing

The harness constructs requests; the provider owns the actual KV cache.

Stable instructions, deterministic tool ordering and append-only conversation history make our existing request construction naturally cache-friendly.

```text
Request 1: [Instructions] [Tools] [User]
Request 2: [Instructions] [Tools] [User] [Tool call] [Result]
Request 3: [Instructions] [Tools] [User] [Tool call] [Result] [More...]
```

This is a conceptual token-prefix diagram, not a guarantee about provider serialization.

The provider may reuse the common prefix rather than recomputing it.

Cached tokens still occupy the context window; caching does not replace compaction.

Avoid inserting volatile timestamps early in prompts or arbitrarily reordering tools.

Do not keep obsolete context just to improve cache hits.

Our current usage contract records input/output tokens, not cache hit/miss statistics.

Provider-side reuse is possible, but GoCode has not measured actual cache efficiency.

[Issue #11 — Cache-aware context construction and token usage observability](https://github.com/ckyong826/gocode/issues/11) tracks future work: normalized optional cache statistics, stable-prefix tests, cost reporting, live benchmarking and interaction with compaction.

The precise future phase remains undecided.

**Result:** Context growth is bounded and failures are explicit, with no silent deletion of user requirements. For now, start a fresh session when necessary.

Accurate token estimation, manual/automatic compaction and retention policy remain future work.

### Trade-off

- Predictable local resource bounds
- No silent information loss
- Simple, testable implementation
- Long conversations eventually require a fresh session
- Exact token budgeting and compaction remain future work

---

## 11. Slash Commands

Slash commands are intercepted by the client rather than sent to the model.

### Why handle commands locally?

`/status` should read actual session state and usage, not ask the LLM to guess.

Slash commands represent deterministic application operations; normal prompts represent tasks that may require model reasoning.

Local dispatch avoids unnecessary API calls, latency and hallucinations.

A future skill system may use a command as an entry point, but skills themselves are not implemented here.

Current commands:

| Command | Purpose |
|---|---|
| /help | List supported commands |
| /new | Start a new session |
| /resume ID | Restore an existing session |
| /model | Inspect or change the current model |
| /thinking | Configure DeepSeek thinking mode |
| /status | Display session and context information |
| /exit | Close the client |

The command dispatch mechanism establishes a future extension point for skills.

However, slash commands and skills are not the same thing.

Phase 1C implements built-in commands.

Skill discovery, loading and invocation are deferred.

**Trade-off and result:** Built-in commands are fast and predictable, but each command requires explicit client-side implementation and validation. The MVP does not yet offer a full slash-command picker or advanced autocomplete.

---

## 12. Process Lifecycle Management

Shell execution must not leave uncontrolled child processes behind after a run ends.

### Problem: cancellation is not process termination

A Go context signals cancellation; it does not automatically kill an arbitrary OS process or all of its descendants.

Even `exec.CommandContext` normally kills the direct child, which may leave subprocesses running.

A test runner or compiler could still modify files or consume resources after the UI reports cancellation.

The controller requests cancellation, the context propagates through the agent and executor, and each component releases the resources it owns.

The shell module coordinates OS process cleanup and waits before reporting completion.

Linux uses a separate process group for managed shell processes; signalling the group targets its members rather than only the original shell.

Deliberately detached descendants may escape this group. Other OS implementations may have only direct-process cancellation.

Linux uses process-group ownership.

Windows uses Job Objects:

1. Start the process suspended.
2. Assign it to a Job Object.
3. Check cancellation before resuming it.
4. Execute the process.
5. Clean up descendants on completion or cancellation.

Starting Windows processes suspended is essential: if the shell runs before it is assigned to the Job Object, it might spawn descendants outside the job.

Assign first, resume second.

The job uses kill-on-close behaviour and the implementation verifies cleanup within its defined bounds.

If the OS rejects assignment, execution fails rather than knowingly running unmanaged.

**Result:** Cancellation is a request to stop; cleanup is the work of stopping; the terminal result confirms the run has ended.

These are separate stages.

Cancelling does not undo edits or committed external effects.

The agent does not manage platform-specific process details.

These responsibilities belong to the tool infrastructure.

### Trade-off

- Better cancellation and descendant cleanup
- Platform-specific implementation complexity
- Some host process policies may prevent execution
- Process containment is not a security sandbox
- Cancellation cannot roll back completed side effects

---

## 13. Engineering Principles

### Single Source of Truth

Each important responsibility has one authoritative owner.

| Responsibility | Owner |
|---|---|
| Model interaction | Agent core |
| Provider wire protocol | Provider adapter |
| Permission policy | Tool executor |
| Tool execution outcome | Tool executor |
| Conversation history | Normalized conversation result |
| Durable session | Session store |
| Context measurement | Canonical request construction |
| UI state | Terminal client |

### Canonical Implementation

One-shot CLI and interactive TUI reuse the same agent execution pipeline.

The client does not implement a second agent loop.

Tool streaming does not introduce another execution path.

### Deep Modules

The session store hides persistence, record validation, locking and recovery.

The provider adapter hides transport-specific streaming and reasoning requirements.

The client controller hides goroutines, backpressure and approval coordination.

### Separation of Concerns

Rendering is not orchestration.

Orchestration is not transport.

Approval interaction is not permission policy.

Persisted conversation history is not rendered terminal output.

### What these principles mean in practice

- **SSOT is not Singleton:** one authoritative implementation or state owner does not require globally shared mutable state.
- **Deep modules:** expose a small useful interface while hiding complex details, such as session locking, validation and append recovery behind the session store.
- **Locality:** provider wire fields stay in the adapter; OS process details stay in the shell infrastructure; UI event state stays in the client.
- **Enforceable architecture:** test real consumers and shared execution paths; avoid building duplicate wrappers or a second agent loop merely for a new client.

---

## 14. Testing Strategy

The implementation is verified using:

- Scripted model providers
- Fake HTTP/SSE servers
- Real temporary workspaces
- Native shell integration tests
- Session persistence fault injection
- Cancellation and backpressure tests
- TUI update and transcript tests
- Architecture dependency tests

CI runs on Windows and Linux, with Linux race detection.

Ordinary CI does not require paid model API calls.

Real-terminal usability and live reasoning-mode compatibility require separate manual verification.

### Evidence and verification boundary

The Phase 1C walkthrough reviewed the implementation and offline regression tests.

Earlier reviewed CI passed on Linux and Windows, including CLI smoke and vet, with race detection on Linux.

This document is not a new CI run or a claim that every real-world terminal/provider scenario is verified.

See [PR #10](https://github.com/ckyong826/gocode/pull/10) for the current review and checks.

Live DeepSeek thinking, real terminal usability and actual provider cache performance remain separate verification work.

---

## 15. MVP Limitations

The following are intentionally deferred:

- Codex-style slash command autocomplete
- Improved terminal text wrapping and Unicode handling
- Advanced multiline editor
- Individual expandable tool cards
- Interactive session selector
- Model-specific token estimation
- Manual and automatic context compaction
- Cache usage telemetry and measured optimization ([Issue #11](https://github.com/ckyong826/gocode/issues/11))
- Improved stale-lock recovery and optional checkpoints
- Learned memory
- Skills
- Subagents
- MCP
- Background agent tasks
- Desktop GUI

The objective of Phase 1C is a functional, testable client architecture, not a production-quality terminal interface.

---

## 16. What Phase 1C Achieves

Before Phase 1C, GoCode was a headless coding agent engine.

After Phase 1C, GoCode is an interactive, local-first coding harness capable of:

- Accepting continuous user prompts
- Streaming model responses and supported reasoning
- Requesting user approval
- Executing tools and streaming shell output
- Cancelling active execution
- Persisting and restoring conversations
- Loading project instructions
- Measuring context usage
- Dispatching built-in commands

The agent engine remains reusable and independent of the user interface.

### End-to-end example: fix a failing authentication test

| Step | What happens | Owner |
|---|---|---|
| 1 | Resolve configuration, construct dependencies, open/lock session | Client |
| 2 | Load instructions, restore completed history, persist `begin` | Client / session store |
| 3 | Launch worker goroutine, keep UI responsive | Controller |
| 4 | Build context and enforce budget before requesting model | Agent |
| 5 | Translate provider streaming events and assemble response | Provider / agent |
| 6 | Read files, append correlated results | Executor / agent |
| 7 | Prepare edit, apply policy and request approval if needed | Executor / controller / UI |
| 8 | Execute approved edit, run authorized tests and stream bounded output | Executor / shell |
| 9 | Generate final response and return completed conversation | Agent |
| 10 | Persist `complete` and sync; update UI after save | Session store / client |

If the user presses Escape at step 7, the controller cancels the context, the approval wait ends, the edit is not executed, and the interrupted turn is marked `abort` if persistence succeeds.

Earlier completed turns remain resumable; the current turn's reads are not restored.

No previous tool calls are replayed.

If cancellation happens during a shell command, the shell module cleans up managed processes.

Any already completed filesystem changes remain.

### Final design summary

| Problem | Design choice | Why / trade-off | Result |
|---|---|---|---|
| Agent blocks UI | Synchronous core, async client | Concurrency at the boundary; lifecycle coordination needed | Responsive interface |
| Slow event consumer | Bounded channel, separate terminal result | Backpressure; some events can be omitted on cancel | Bounded memory and reliable terminal state |
| Conflicting permission policies | Executor-owned policy | Central authority; human approval can pause execution | Consistent authorization |
| Lost conversation | Normalized JSONL journal, turn commits | Simple durable recovery; partial turn not retained | Resume without replay |
| Concurrent session writers | Exclusive lock file | Local OS coordination; stale lock possible | One cooperating writer |
| Project-specific conventions | Deterministic AGENTS.md loading | Useful guidance; consumes context | Consistent project behaviour |
| Context grows | Byte budget and bounded output | Simple explicit limits; no compaction | Predictable resource bounds |
| Provider differences | Adapter and normalized events | More translation logic; no provider logic in UI | Reusable agent core |
| Shell descendants survive | Platform process containment | Platform complexity; not a sandbox | Safer cleanup |

The next objective is Phase 1D: evaluating how effectively GoCode performs actual coding tasks.

A reliable coding agent is more valuable than a perfect terminal interface.