# Phase 1D — Agent Evaluation and Benchmarking

## 1. Overview

Phase 1A–1C established a working coding harness.

However, having a working agent does not mean we have a good agent.

Phase 1D introduces an evaluation system to measure how effectively GoCode solves coding tasks.

The goal is to make future improvements measurable rather than relying on intuition.

---

## 2. Problems Behind

### Problem 1 — Non-deterministic behaviour

Unlike traditional software, an LLM may produce different solutions for the same task.

One successful execution does not prove that the agent is reliable.

We need repeated attempts under comparable conditions.

### Problem 2 — Reward hacking

An agent may modify a test instead of fixing the actual bug, then claim that all tests passed.

Therefore, we cannot rely solely on the agent's own verification.

The evaluator must independently determine whether the task was solved.

### Problem 3 — Unsafe execution

The agent can execute arbitrary shell commands.

Running autonomous coding experiments directly on the host introduces unnecessary risks to files, credentials and other applications.

### Problem 4 — No measurable baseline

Without benchmarking, we cannot determine whether adding skills, memory, subagents or context compaction actually improves the agent.

---

## 3. Architecture

```mermaid
flowchart TD
    A[Evaluation Dataset] --> B[Evaluation Runner]
    B --> C[Fresh Candidate Workspace]
    C --> D[GoCode Agent]
    D --> E[Isolated Docker Shell]
    D --> F[Candidate File Changes]
    F --> G[Change Inspector]
    G --> H[Independent Grader]
    I[Original Regression Tests] --> H
    J[Independent Acceptance Tests] --> H
    H --> K[Benchmark Report]
```

The evaluation system reuses the existing agent core, provider and native tools.

It does not introduce another agent implementation.

---

## 4. Key Design Decisions

### Isolated Execution

Each evaluation attempt starts with a fresh workspace.

Shell commands execute inside Docker with restricted filesystem access, disabled networking and resource limits.

The agent and provider remain on the trusted host.

This reduces execution risks and prevents previous attempts from affecting subsequent attempts.

### Independent Grading

After execution, the evaluator inspects the candidate's file changes.

Only permitted changes are transferred into a separate grading workspace.

The grader uses original regression tests and independent acceptance tests.

The agent cannot directly modify these trusted tests.

This reduces reward hacking, although it does not eliminate every possible form of cheating.

### Dependency Injection

The existing shell tool accepts an injected execution backend.

- Normal usage: Local shell execution.
- Evaluation: Isolated Docker execution.

The agent does not need to know which backend is being used.

This preserves a canonical agent implementation and avoids duplicated execution logic.

### Data-Driven Evaluation

Each fixture declares its own requirements:

- Task prompt
- Initial workspace
- Task type
- Allowed file changes
- Acceptance tests
- Required regression tests
- Reference solution

The evaluator interprets these requirements instead of hardcoding behaviour based on case IDs.

New tasks using existing grading policies can be added without changing the evaluator.

### Reproducibility

Each benchmark report records:

- Harness Git revision
- Dataset SHA-256 hash
- Executable SHA-256 hash
- Docker image identity
- Provider and model
- Execution limits

This allows meaningful comparisons between different versions of GoCode.

It does not guarantee identical LLM responses.

---

## 5. Benchmark Dataset

| ID | Task | Capability |
|---|---|---|
| E01 | Locate and explain a function | Code understanding |
| E02 | Fix an off-by-one bug | Debugging |
| E03 | Implement a function | Code generation |
| E04 | Fix a multi-file bug | Multi-file reasoning |
| E05 | Follow AGENTS.md and fix a bug | Instruction following |

E01 requires manual factual review.

E02–E05 use automated grading.

These are public synthetic smoke tests, not a comprehensive coding benchmark.

---

## 6. Evaluation Metrics

The evaluator records:

- Task success or failure
- Execution time
- Model requests
- Tool calls and errors
- Token consumption
- Estimated API cost
- Unauthorized file changes

Repeated attempts help measure reliability.

Missing token or cost information remains unknown rather than being treated as zero.

---

## 7. Trade-offs

| Design | Benefit | Trade-off |
|---|---|---|
| Docker isolation | Safer execution | Container startup overhead and Linux dependency |
| Independent grading | Reduces reward hacking | Additional testing and execution time |
| Repeated attempts | Measures reliability | Higher token usage and cost |
| Data-driven fixtures | Easier maintenance | Requires strict schema validation |
| Content hashing | Traceable benchmark conditions | Does not eliminate model randomness |
| Small benchmark dataset | Fast and inexpensive | Limited representation of real-world tasks |

Docker provides practical isolation for evaluation, but it is not an absolute security sandbox.

---

## 8. Testing Strategy

The evaluation system is tested using:

- Scripted providers
- Known reference solutions
- Incorrect candidate solutions
- Unauthorized file modifications
- Docker integration tests
- Spending limit tests
- Architecture dependency tests

Normal CI does not require paid model API calls.

Live benchmarking is explicitly opt-in and requires a spending budget.

Reference-solution success validates the evaluator, not the agent's actual coding ability.

---

## 9. What Phase 1D Achieves

GoCode now has a reusable evaluation infrastructure.

When introducing future capabilities such as:

- Context compaction
- Skills
- Memory
- Subagents
- MCP

We can compare their correctness, efficiency and resource consumption against the same benchmark.

The live model baseline remains to be collected.

Phase 1D does not make the agent smarter directly.

It gives us the ability to measure whether the agent is becoming smarter.

**Develop based on measurable evidence, not intuition.**
