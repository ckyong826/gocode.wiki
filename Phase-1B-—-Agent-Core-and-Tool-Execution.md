# Phase 1B — Agent Core and Tool Execution

## Overview

Phase 1B introduces the core coding agent, enabling
multi-turn model interactions, streaming response
assembly, permission-controlled tool execution and
conversation context management.

The core design follows three principles:

- Single Source of Truth
- Separation of Concerns
- Simple and extensible architecture

## Architecture

​```mermaid
flowchart TD
    Client --> Agent
    Agent --> Provider
    Provider --> Assembler
    Assembler --> Agent
    Agent --> Executor
    Executor --> Registry
    Executor --> Validation
    Validation --> Permission
    Permission --> Operation
    Operation --> Outcome
    Outcome --> Agent
​```

## Design Decisions and Trade-offs

### 1. Synchronous Agent Loop

The agent repeatedly calls the model, executes requested
tools and appends tool results to the conversation context.

Why:
- Predictable execution order.
- Easier cancellation, debugging and testing.
- Simple conversation state management.

Trade-off:
- Independent tools are not executed in parallel.
- Slow callbacks can block the agent.
- The client owns concurrency.

### 2. Provider Abstraction

All model providers implement a common streaming
interface and normalized message protocol.

Why:
- Avoid coupling the agent to a specific LLM provider.
- Support deterministic scripted providers for testing.
- Allow provider replacement without changing the core.

Trade-off:
- Each provider requires a protocol adapter.
- Provider-specific features need explicit support.

### 3. Streaming Response Assembler

The assembler reconstructs text and tool argument
fragments into a complete assistant response.

Why:
- Handle fragmented and interleaved tool calls.
- Reject incomplete responses after disconnection.
- Prevent premature tool execution.

Trade-off:
- Tools must wait until the response is fully completed.
- Additional buffering and protocol validation are needed.

### 4. Tool Registry

The registry maintains tool definitions, implementations
and trusted capability metadata.

Why:
- Single source of truth for available tools.
- Decouple tool lookup from the agent loop.
- Support extension without modifying orchestration.

Trade-off:
- Registration is immutable during runtime.
- Dynamic tool registration is deferred.

### 5. Argument Validation

Common JSON decoding is centralized, while individual
tools validate their own arguments.

Why:
- LLM-generated arguments cannot be trusted.
- Reject malformed, duplicate and unexpected fields.
- Avoid introducing a generic validation framework.

Trade-off:
- JSON schemas and runtime validation remain separate.
- Conformance tests are needed to prevent schema drift.

### 6. Capability-Based Permission Gate

Tools declare their required capability:

- Read
- Write
- Shell

Permission decisions depend on capabilities rather
than individual tool names.

| Mode | Read | Write | Shell |
| --- | --- | --- | --- |
| Read-only | Allow | Deny | Deny |
| Default | Allow | Ask | Ask |
| Full access | Allow | Allow | Allow |

Why:
- Decouple authorization from tool implementations.
- Centralize permission rules.
- New tools can reuse existing capability categories.

Trade-off:
- Permission categories are relatively coarse.
- Trusted implementations must declare capabilities
  correctly.
- Fine-grained permissions are deferred.

### 7. Prepare and Execute Separation

Each tool validates its arguments and returns a
prepared operation without performing the action.

Execution flow:

    Resolve
      -> Decode
      -> Prepare
      -> Authorize
      -> Execute
      -> Validate Outcome

Why:
- Separate validation from side effects.
- Enforce a common permission boundary.
- Avoid duplicated execution logic.

Trade-off:
- An additional operation abstraction is required.
- Preparation must remain free of requested side effects.

### 8. Structured Tool Outcome

Tool outcomes contain execution status, failure reason,
content, call ID and optional exit code.

Why:
- Provide a consistent execution result.
- Avoid interpreting raw error strings.
- Support model responses, UI events and future tracing.

Trade-off:
- More structured metadata than a simple string result.
- Outcome invariants must be validated.

### 9. Native Tools

The initial tools are:

- Read: bounded file reading.
- Write: create or replace files.
- Edit: unique exact text replacement.
- Shell: Bash or PowerShell execution.

Why:
- Provide essential coding capabilities.
- Centralize native filesystem safety checks.
- Support Linux and Windows.

Trade-off:
- Exact editing rejects ambiguous matches.
- Shell execution is not sandboxed.
- Filesystem race protection and Windows process-tree
  cleanup have documented limitations.

### 10. Execution Limits

The agent enforces default limits:

- 32 model turns.
- 64 tool calls.
- 5 minutes per run.

Why:
- Prevent uncontrolled agent loops.
- Bound execution time and resource consumption.
- Avoid executing tool batches exceeding the budget.

Trade-off:
- Complex tasks may require higher limits.
- Cancellation does not roll back completed operations.
- Total conversation-size budgeting remains outstanding.

## Testing Strategy

The implementation uses:

- Unit tests.
- Protocol and contract tests.
- Scripted multi-turn model responses.
- Real filesystem and subprocess integration tests.
- Cross-platform CI and Linux race detection.

The scripted provider removes unpredictable LLM behavior
while testing the actual agent and tool execution pipeline.

## Engineering Philosophy

Abstract around existing differences in responsibility,
rather than hypothetical future requirements.

Keep the agent loop simple. Introduce additional
mechanisms only when they solve a concrete problem.

## Remaining Phase 1B Work

- Real LLM provider adapter.
- Trace recorder integration.
- Final integration review.

## References

- [PR #8](https://github.com/ckyong826/gocode/pull/8)
- [Phase 1B Issue #3](https://github.com/ckyong826/gocode/issues/3)