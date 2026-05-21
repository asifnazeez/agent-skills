---
name: subagent-driven-development
description: Executes implementation plans by dispatching fresh subagents per task, each with two-stage review (spec compliance then code quality). Use when executing a written plan across multiple tasks. Use when you want continuous forward progress without pausing between tasks for human check-ins.
---

# Subagent-Driven Development

## Overview

Fresh subagent per task, two-stage review. Each task dispatches a purpose-built implementer with precise, self-contained context. After implementation, a spec compliance reviewer confirms correctness, then a code quality reviewer confirms cleanliness. This separates execution from review and prevents accumulated context from degrading later tasks.

## When to Use

- Executing a plan from `planning-and-task-breakdown` across more than two tasks
- Any multi-file implementation where context drift between tasks is a risk
- When continuous forward progress is required without stopping for human review at every step

**When NOT to use:** Exploratory or experimental work where the approach is still being figured out. Use `spec-driven-development` first to define the plan.

## Process

### Setup

1. Extract all tasks from the plan upfront — each task needs full context (goal, inputs, outputs, constraints)
2. Resolve ambiguities before dispatching: any open question now becomes a blocker later

### Per-Task Cycle

```
Dispatch implementer → Answer clarifications → Self-review
        ↓
Spec compliance review (gate 1)
        ↓
Code quality review (gate 2)
        ↓
Fix and re-review if rejected → Mark complete
```

**Do not pause between tasks.** Execute all tasks from the plan without stopping unless a task returns `BLOCKED`.

### Task Status Codes

| Status | Meaning | Action |
|---|---|---|
| `DONE` | Task complete, reviews passed | Move to next task |
| `DONE_WITH_CONCERNS` | Complete but reviewer flagged non-blockers | Note concern, continue |
| `NEEDS_CONTEXT` | Implementer needs information | Provide answer, re-dispatch |
| `BLOCKED` | Task cannot proceed | Stop and escalate to human |

### Review Gates

**Gate 1 — Spec compliance:** Does the implementation match what the plan specified? Check against acceptance criteria, not personal style.

**Gate 2 — Code quality:** Is the code readable, tested, and free of obvious defects? Use `code-review-and-quality` for this review.

Never start gate 2 before gate 1 passes. When a reviewer finds issues, the same implementer fixes and resubmits — never skip the re-review.

### Model Selection

Match model to task complexity:
- Mechanical / boilerplate: economical model
- Integration / multi-file: standard model
- Architecture / design decisions: most capable model

### Final Step

After all tasks complete, run `finishing-a-development-branch` to verify, present options, and close out the branch.

## Common Rationalizations

| Rationalization | Reality |
|---|---|
| "This task is simple enough to skip review" | Simple tasks have simple bugs. Review takes 30 seconds; debugging takes 30 minutes. |
| "I'll batch reviews at the end" | Defects in task 2 propagate into tasks 3-6. Catch them at the gate. |
| "The implementer is confident it's correct" | Confidence without verification is assumption. Run the gate. |
| "I'll check in with the human between tasks" | Check-ins mid-plan add latency without value. Escalate only on `BLOCKED`. |

## Red Flags

- Skipping either review gate to move faster
- Asking the human to approve each task before continuing
- Starting gate 2 before gate 1 passes
- Not providing self-contained context to the implementer subagent
- Implementing across multiple tasks in a single subagent call

## Verification

After all tasks:
- [ ] Every task has a `DONE` or `DONE_WITH_CONCERNS` status
- [ ] Both review gates passed for each task
- [ ] Full test suite passes (see `verification-before-completion`)
- [ ] `finishing-a-development-branch` was invoked to close the branch
