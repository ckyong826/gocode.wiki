# Phase 1A — Testing and Evaluation Foundation

**Status:** Completed ✅

[Issue #2](https://github.com/ckyong826/gocode/issues/2) | [PR #1](https://github.com/ckyong826/gocode/pull/1)

## 1. Why build this first?

An AI coding agent is a software system that depends on a non-deterministic LLM.

Testing every change against a real LLM is expensive, slow, and difficult to reproduce.

Before building the actual agent, we need:

- Deterministic testing
- Reproducible model interactions
- Execution observability
- Independent coding evaluations
- Automated regression testing

This allows us to develop the harness confidently without consuming API tokens during normal testing.

## 2. Architecture

```mermaid
flowchart TD
    A["Agent Core - Phase 1B"] --> P["Provider Interface"]
    P --> S["Scripted Provider"]
    P --> R["Real LLM Provider"]
    A --> E["Event Callback"]
    E --> T["Trace Recorder"]
    E --> U["Future TUI"]
    E --> M["Future Metrics Collector"]

    S --> X["Harness Tests"]
    F["Workspace Fixtures"] --> X
    H["Subprocess Helpers"] --> X
    T --> X

    D["Evaluation Dataset"] --> V["Fixture Validation"]
    D --> L["Live Evaluation - Phase 1D"]

    X --> C["CI Pipeline"]
    V --> C
```

## 3. Provider Abstraction

### Why?

Avoid tightly coupling the agent to a particular LLM provider.

### How?

Define a common Go interface that real and scripted providers implement.

```go
type Provider interface {
    Stream(ctx context.Context,
        req CompletionRequest) (Stream, error)
}

type Stream interface {
    Next() bool
    Event() StreamEvent
    Err() error
    Close() error
}
```

### Design

- Dependency Inversion Principle
- Iterator Pattern
- Pull-based streaming
- Context-based cancellation
- Caller-owned resource cleanup

We chose an iterator instead of channels to simplify stream lifecycle and concurrency management.

## 4. Scripted Provider

### Why?

Simulate LLM responses without making actual API calls.

### How?

Define expected requests and scripted responses for each model interaction.

```go
type Turn struct {
    Want    provider.CompletionRequest
    Events  []provider.StreamEvent
    OpenErr error
    EndErr  error
}
```

A sequence of turns allows us to simulate a complete agent interaction.

```mermaid
sequenceDiagram
    participant A as Agent
    participant P as Scripted Provider

    A->>P: Request 1
    P-->>A: Scripted Response 1
    A->>P: Request 2
    P-->>A: Scripted Response 2
    A->>P: Request 3
    P-->>A: Final Response
    A->>P: Verify()
```

### Design

- Test Double Pattern
- Dependency Injection
- Deterministic testing
- Structural request matching

The provider detects incorrect, missing and unexpected requests.

## 5. Workspace and Subprocess Fixtures

### Why?

Test real filesystem operations and process execution without modifying the actual repository.

### How?

Use Go's `t.TempDir()` to create isolated test workspaces with automatic cleanup.

For subprocess testing, launch the compiled Go test binary itself instead of depending on Bash or PowerShell.

### Design

- Arrange, Act, Assert
- Test isolation
- Automatic resource cleanup
- Cross-platform compatibility

Temporary workspaces are test fixtures, not security sandboxes.

## 6. Structured Tracing

### Why?

A single coding task may involve multiple model requests, tool executions, failures and retries.

We need to understand what happened throughout the execution.

### How?

Record structured execution events in JSONL format.

```text
run.started
    model.started
    model.delta
    model.completed
    tool.requested
    tool.completed
    model.started
    model.completed
run.completed
```

Each record contains:

- Schema version
- Run ID
- Sequence number
- Timestamp
- Event type
- Model turn
- Tool call ID, where applicable
- Execution status, where applicable

### Design

- Event-driven architecture
- State Machine Pattern
- Dependency Injection through io.Writer
- Privacy by design

The recorder validates event ordering and execution lifecycles. Run IDs are generated internally and external tool-call IDs are remapped before persistence.

Raw prompts, source code and command output are excluded.

The recorder is currently synchronous. Future clients may distribute events asynchronously to tracing, logging, metrics and UI consumers.

## 7. Evaluation Dataset

### Why?

Passing software tests does not necessarily mean an AI agent can solve coding problems.

We need to evaluate the actual outcome independently.

### How?

Prepare five synthetic coding tasks.

| ID | Task |
| --- | --- |
| E01 | Explore and explain code |
| E02 | Fix an off-by-one bug |
| E03 | Implement a new function |
| E04 | Fix a multi-file bug |
| E05 | Follow AGENTS.md instructions |

Each fixture defines:

- User prompt
- Initial workspace
- Existing regression tests
- Independent acceptance tests or rubric
- Allowed file changes
- Reference solution for coding tasks

For repair tasks, we validate that:

1. Original regression tests pass.
2. The broken implementation fails acceptance checks.
3. The reference solution passes acceptance checks.
4. Original regression tests still pass.

### Design

- Evaluation-Driven Development
- Independent grading
- Positive and negative controls
- Separation of agent and evaluator

The current public dataset is a smoke suite rather than a secret benchmark. Live model evaluation and isolated candidate grading belong to Phase 1D.

## 8. Continuous Integration

### Why?

Prevent regressions and ensure GoCode remains cross-platform.

### How?

GitHub Actions runs automated checks on Windows and Linux.

| Check | Linux | Windows |
| --- | --- | --- |
| Go formatting | Yes | Yes |
| Go tests | Yes | Yes |
| Go vet | Yes | Yes |
| Race detector | Yes | No |

Architecture tests also prevent production packages from importing test-only dependencies.

No LLM credentials or paid API calls are required during normal CI.

## 9. Key Architecture Decisions

| Decision | Reason |
| --- | --- |
| Modular monolith | Keep the architecture simple |
| Standard library first | Minimize unnecessary dependencies |
| Iterator-based streaming | Predictable stream lifecycle |
| Synchronous agent callbacks | Keep concurrency outside the core |
| Scripted provider | Reproducible and inexpensive tests |
| Structured JSONL | Lightweight local observability |
| Independent evaluation | Verify actual coding outcomes |
| Cross-platform CI | Support Windows and Linux |

## 10. Testing vs Evaluation

| | Harness Testing | Live Evaluation |
| --- | --- | --- |
| Purpose | Verify software correctness | Verify coding effectiveness |
| LLM | Scripted | Real |
| Behaviour | Deterministic | Non-deterministic |
| API cost | None | Variable |
| Frequency | Every code change | On demand |

## 11. Result

Phase 1A establishes the testing and evaluation foundation required to build GoCode.

All Phase 1A CI checks passed before merging.

The actual agent loop, real LLM adapter, native tools, permissions and agent instrumentation will be implemented in Phase 1B.

## References

- [Architecture Documentation](https://github.com/ckyong826/gocode/blob/main/docs/architecture.md)
- [Evaluation Specification](https://github.com/ckyong826/gocode/blob/main/docs/phase-1a-evaluation.md)
- [CI Results](https://github.com/ckyong826/gocode/actions/runs/46286947710)
- [Next: Phase 1B](https://github.com/ckyong826/gocode/issues/3)