---
name: using-git-worktrees
description: Sets up isolated git workspaces using worktrees for parallel branch development. Use when working on multiple branches simultaneously. Use when you need an isolated workspace for a plan before starting implementation to avoid polluting the main working tree.
---

# Using Git Worktrees

## Overview

Detect existing isolation first. Then use native tools. Then fall back to git. Never fight the harness.

Worktrees let you check out multiple branches simultaneously in separate directories, each with its own working tree and index. This enables parallel work without stashing or switching branches.

Pairs with `executing-plans` (which requires a worktree before starting) and `finishing-a-development-branch` (which handles cleanup).

## When to Use

- Before executing a plan that should be isolated from the current working tree
- When working on two features simultaneously
- When you need a clean baseline to verify tests before starting new work

**When NOT to use:** Single-branch work with no parallelism need. Worktrees add overhead; don't create them speculatively.

## Process

### Step 0 — Detect existing isolation

Before creating anything, check if you're already in an isolated workspace:

```bash
git rev-parse --git-dir
git rev-parse --git-common-dir
```

If these differ, you're already in a worktree — use it. If `git rev-parse --git-dir` returns a path inside a `.git/modules/` directory, you're in a submodule — treat as a normal repo, don't create a worktree.

### Step 1 — Choose creation method

**Priority order:**

1. **Native platform tools first** — if the environment provides a worktree creation mechanism (e.g., the harness has a built-in command), use it
2. **Git fallback** — only use `git worktree add` when no native tool exists

### Step 2 — Choose directory location

**Priority order:**

1. Project-local `.worktrees/` directory (preferred)
2. Project-local `worktrees/` directory
3. `~/.config/superpowers/worktrees/` (legacy global)
4. Directory specified in instructions
5. Default: `.worktrees/<branch-name>`

**Critical:** Before creating a worktree in a project-local directory, verify that directory is in `.gitignore`. If it isn't, add it and commit before proceeding. A worktrees directory that gets committed is a mistake.

```bash
# Verify ignored
git check-ignore -v .worktrees/
# If not ignored, add it
echo '.worktrees/' >> .gitignore
git add .gitignore
git commit -m "Ignore worktrees directory"
```

### Step 3 — Create the worktree

```bash
# Create a new branch and worktree in one step
git worktree add .worktrees/<branch-name> -b <branch-name>

# Or check out an existing branch
git worktree add .worktrees/<branch-name> <branch-name>
```

### Step 4 — Install dependencies

Auto-detect the package manager and run install in the new worktree:

| Detected file | Command |
|---|---|
| `package-lock.json` | `npm ci` |
| `yarn.lock` | `yarn install --frozen-lockfile` |
| `pnpm-lock.yaml` | `pnpm install --frozen-lockfile` |
| `Gemfile.lock` | `bundle install` |
| `requirements.txt` | `pip install -r requirements.txt` |
| `go.mod` | `go mod download` |

### Step 5 — Verify baseline

Before starting any work, confirm the worktree starts clean:

```bash
cd .worktrees/<branch-name>
<run test suite>
```

If the baseline is not clean (tests fail before you've changed anything), stop and investigate. Don't start implementation on a broken baseline.

## Common Rationalizations

| Rationalization | Reality |
|---|---|
| "I'll just stash and switch branches" | Stashes are fragile and easy to lose. Worktrees are explicit. |
| "The .worktrees/ directory doesn't need to be gitignored" | Committing worktree directories causes errors for other contributors. Always ignore them. |
| "I'll install dependencies later" | A worktree without dependencies will fail on the first test run. Install now. |

## Red Flags

- Creating a worktree directory that isn't gitignored
- Skipping the baseline verification step
- Running `git worktree remove` from inside the worktree being removed
- Creating worktrees in directories that are tracked by git

## Verification

- [ ] Confirmed not already in an isolated workspace before creating one
- [ ] Worktree directory is in `.gitignore` (and committed)
- [ ] Dependencies installed in the new worktree
- [ ] Baseline test run passes before any implementation starts
- [ ] `git worktree list` shows the new worktree
