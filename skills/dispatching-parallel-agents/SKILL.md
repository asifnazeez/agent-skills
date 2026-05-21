---
name: dispatching-parallel-agents
description: Coordinates independent investigations or tasks across multiple agents running concurrently. Use when multiple failures or problems span genuinely independent domains with no shared state. Use when serial investigation would be wasteful because root causes are clearly separable.
---

# Dispatching Parallel Agents

## Overview

Dispatch one agent per independent problem domain and let them work concurrently. Your role becomes coordination: define the tasks, provide self-contained context, then integrate results. This preserves your own context for synthesis while letting specialist agents focus narrowly.

## When to Use

- Multiple test failures in unrelated subsystems
- Parallel investigation of independent hypotheses
- Simultaneous implementation of non-overlapping features from a plan
- Research across independent areas of the codebase

**When NOT to use:**
- Failures where fixing one likely resolves others (related root causes)
- Exploratory debugging where the problem is still undefined
- Tasks that share state or files — agents will conflict
- Situations where full system understanding is required before any task can begin

## Process

### Step 1 — Group into independent domains

Cluster the problems or tasks by domain. Independence means: an agent can complete its task without needing results from another agent's task.

```
Example: 6 test failures
  Domain A: auth tests (3 failures) → Agent A
  Domain B: payment tests (2 failures) → Agent B
  Domain C: notification tests (1 failure) → Agent C
```

### Step 2 — Write focused, self-contained prompts

Each agent prompt must include everything the agent needs to succeed independently:

- **Narrow scope** — one domain, one clear problem
- **All necessary context** — file paths, error messages, relevant code snippets
- **Explicit output spec** — what to produce, what format, what constraints
- **No cross-agent dependencies** — never "wait for agent B's result"

**Bad prompt:** "Fix it"

**Good prompt:** "The auth tests in `tests/auth/` are failing with `TokenExpiredError`. The token refresh logic is in `src/auth/refresh.ts`. Investigate root cause, fix, and verify `npm test -- tests/auth/` passes. Do not touch files outside `src/auth/` and `tests/auth/`."

### Step 3 — Dispatch concurrently

Send all agents in a single message. Do not wait for one to complete before dispatching the next.

### Step 4 — Integrate results

Once all agents report back:
1. Review each summary
2. Check for conflicts (do any changes overlap on the same files?)
3. Run the full test suite — not just each agent's subset
4. Merge or reconcile if conflicts exist

## Common Rationalizations

| Rationalization | Reality |
|---|---|
| "I'll just run them serially, it's safer" | Safe and slow. If domains are independent, parallelism has no downside. |
| "The prompts don't need to be self-contained" | Agents that share context hallucinate cross-dependencies. Contain them. |
| "I'll dispatch one and see how it goes" | You've already paid the analysis cost. Dispatch all at once. |

## Red Flags

- Agents given vague scope that could overlap
- Dispatching on problems that share a root cause (parallel agents will produce conflicting fixes)
- Not verifying the full test suite after integrating results
- Providing an agent context about what another concurrent agent is doing

## Verification

After integration:
- [ ] Full test suite passes, not just each agent's subset
- [ ] No file conflicts between agent outputs
- [ ] Each agent's result was reviewed, not just accepted
- [ ] No cross-agent dependencies existed (if they did, results may be inconsistent)
