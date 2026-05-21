---
name: executing-plans
description: Implements a written plan systematically, with critical review before starting, halt triggers for blockers, and mandatory verification at each task boundary. Use when you have a written plan ready and are about to begin implementation. Use after planning-and-task-breakdown produces a plan document.
---

# Executing Plans

## Overview

Bridge between a written plan and working code. The key disciplines: read and critique the plan before touching code, work in an isolated workspace, stop immediately on blockers rather than guessing through them, and verify each task before moving to the next.

This skill connects `planning-and-task-breakdown` (upstream) to `subagent-driven-development` (the execution engine) and `finishing-a-development-branch` (downstream).

## When to Use

- A plan exists (from `planning-and-task-breakdown` or similar) and implementation is starting
- You've been handed a plan document and need to execute it
- After `spec-driven-development` produces a specification that was then planned

**When NOT to use:** Ad-hoc implementation without a plan. If no plan exists, create one first.

## Process

### Phase 1 — Load and critique the plan

Read the plan completely before writing a single line of code.

Ask and answer:
- Are the tasks in the right order? Does any task depend on work from a later task?
- Are there gaps — tasks that assume something not yet built?
- Are there ambiguous instructions that will block you mid-implementation?
- Does the plan conflict with the existing codebase?

If you find a critical gap or conflict: **stop and escalate** before starting. It's cheaper to fix the plan now than to discover the issue at task 4 of 8.

### Phase 2 — Set up an isolated workspace

Before writing any code, create an isolated workspace using `using-git-worktrees`.

**Never start implementation on `main` or `master`** without explicit user consent.

Verify the baseline: run the full test suite in the new workspace. If baseline tests fail, stop and resolve before proceeding.

### Phase 3 — Execute tasks

Use `subagent-driven-development` to dispatch each task with two-stage review (spec compliance → code quality).

At each task boundary:
- Run the relevant tests for that task
- Confirm the task's acceptance criteria are met (see `verification-before-completion`)
- Commit before moving to the next task

If a task cannot be completed: stop immediately. Do not guess through a blocker. See escalation triggers below.

### Phase 4 — Complete the branch

When all tasks are complete, invoke `finishing-a-development-branch` to verify, present integration options, and execute cleanup.

## Escalation Triggers

Stop and ask for help when:
- A dependency is missing and you can't resolve it
- Tests fail repeatedly with no clear path to a fix
- Plan instructions are unclear or contradictory
- A task cannot start because a prerequisite wasn't actually completed

Do not: implement a workaround, skip the task, or guess at the intent.

## Common Rationalizations

| Rationalization | Reality |
|---|---|
| "I'll read the plan as I go" | Plan gaps discovered mid-task waste the work done to that point. Read first. |
| "I'll work on main, it's just temporary" | Accidents happen. Work in isolation by default. |
| "The blocker seems minor, I'll push through" | Minor blockers compound. Stop and escalate. |
| "I'll verify at the end, not after each task" | Bugs in task 2 make tasks 3-6 wrong. Verify incrementally. |

## Red Flags

- Starting implementation without reading the full plan
- Working directly on `main` or `master`
- Guessing through an ambiguous instruction instead of asking
- Skipping task-boundary verification to move faster
- Continuing past a blocker

## Verification

After all tasks:
- [ ] Every task's acceptance criteria confirmed (fresh command output, not assumption)
- [ ] Full test suite passes in the isolated workspace
- [ ] No uncommitted changes remain
- [ ] `finishing-a-development-branch` invoked to close out the branch
