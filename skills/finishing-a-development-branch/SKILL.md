---
name: finishing-a-development-branch
description: Guides structured completion of a development branch — verifying tests, detecting environment, presenting merge options, executing the chosen action, and cleaning up. Use when development work on a branch is complete and ready to integrate or discard.
---

# Finishing a Development Branch

## Overview

Structured branch completion in five steps: verify tests → detect environment → identify base branch → present options → execute and clean up. Never merge failing tests. Never discard work without explicit confirmation.

Works with `using-git-worktrees` if the branch lives in a worktree, and requires `verification-before-completion` before declaring tests green.

## When to Use

- Development work on a branch is done and needs to be integrated, submitted for review, or closed out
- After all tasks in `subagent-driven-development` are complete
- When you need to hand off work or archive a branch cleanly

## Process

### Announce

State upfront: "I'm using the finishing-a-development-branch skill to complete this work."

### Step 1 — Verify tests

Run the full test suite. If tests fail, **stop**. Report the failures. Do not advance to step 2 until tests pass.

See `verification-before-completion` for the standard: fresh run, full output, zero failures.

### Step 2 — Detect environment

Determine your workspace state:
- **Normal repo:** `GIT_DIR` and `GIT_COMMON_DIR` are the same (or `GIT_COMMON_DIR` is unset)
- **Named-branch worktree:** `GIT_DIR` differs from `GIT_COMMON_DIR`
- **Detached HEAD worktree:** HEAD is not on a named branch

Environment determines which options to present and how to clean up.

### Step 3 — Identify base branch

Determine the branch this work diverged from (typically `main` or `master`). Confirm with: `git merge-base HEAD <base-branch>`.

### Step 4 — Present options

**Normal repo / named-branch worktree — 4 options:**

1. Merge locally into base branch
2. Push branch and create a pull request
3. Keep as-is (leave branch, take no action)
4. Discard branch and all changes

**Detached HEAD worktree — 3 options:**

1. Create a named branch and push for a PR
2. Keep as-is
3. Discard all changes

Present options clearly and wait for selection. Do not default to any option.

### Step 5 — Execute and clean up

Execute the chosen action. Verify success before cleanup.

**Cleanup applies only to options 1 (merge) and 4 (discard).** For options 2 and 3, preserve the worktree.

When removing a worktree, only remove it if you created it (path is under `.worktrees/`, `worktrees/`, or `~/.config/superpowers/worktrees/`). Never remove externally-managed worktrees.

Always `cd` to the main repo root before running `git worktree remove`. Never run removal from inside the worktree being deleted.

## Critical Safeguards

- **Never merge failing tests** — step 1 is a hard gate
- **Never discard without typed confirmation** — option 4 requires explicit "yes, discard" from the user
- **Never remove externally-managed worktrees** — only remove what you created

## Common Rationalizations

| Rationalization | Reality |
|---|---|
| "Tests are mostly passing, close enough" | Mostly passing is failing. Fix them first. |
| "I'll skip presenting options and just merge" | The human decides the integration strategy, not you. |
| "The worktree cleanup is optional" | Leaving ghost worktrees accumulates tech debt. Clean up what you created. |

## Red Flags

- Proceeding to merge without running the test suite
- Defaulting to merge without presenting all options
- Removing a worktree without confirming you created it
- Running `git worktree remove` from inside that worktree

## Verification

- [ ] Test suite ran fresh and passed (zero failures)
- [ ] Options were presented and user explicitly chose one
- [ ] Chosen action executed and verified successful
- [ ] Cleanup performed only for options 1 and 4
- [ ] Only self-created worktrees were removed
