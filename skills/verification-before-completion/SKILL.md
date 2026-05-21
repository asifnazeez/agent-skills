---
name: verification-before-completion
description: Mandates fresh command execution and full output review before any completion claim. Use before claiming a task is done, tests pass, a build succeeds, or a bug is fixed. Use before committing, creating a PR, or handing off to another agent.
---

# Verification Before Completion

## Overview

**No completion claims without fresh verification evidence.**

A claim is only as good as the evidence behind it. "Should work," "probably passes," and "confident it's correct" are not evidence. Running the command and reading the full output is evidence.

## When to Use

Every time you are about to assert any of the following:
- "Tests pass"
- "The build succeeds"
- "The bug is fixed"
- "The linter is clean"
- "This is ready to commit / review / merge"

No exceptions. No shortcuts.

## The Verification Gate

Before making any completion claim:

1. **Identify** the command that proves the claim (e.g., `npm test`, `npm run build`, `npm run lint`)
2. **Execute** it completely — a fresh run, not a cached result
3. **Read** the full output, including exit code
4. **Confirm** the output supports the claim (zero failures, exit 0)
5. **Then** make the claim

## Standards by Claim Type

| Claim | Required evidence |
|---|---|
| "Tests pass" | Test command output showing 0 failures, 0 errors |
| "Build succeeds" | Build command exiting with code 0 |
| "Linter is clean" | Linter output showing 0 errors, 0 warnings |
| "Bug is fixed" | A test that previously failed now passes |
| "Ready to commit" | All of the above, as applicable |

## Prohibited Rationalizations

These are never acceptable substitutes for running the command:

- "I'm confident the tests still pass" — run them
- "I only changed one line, the build should be fine" — build it
- "I manually verified this earlier" — that was before your last change
- "The similar test passes, this one probably does too" — run the specific test
- "I'm tired, I'll verify in the next iteration" — verify now

**Different words do not change the rule.** Paraphrasing "I'm sure it works" as "I have high confidence" still violates this standard.

## Scope

This gate applies before:
- Committing code
- Creating or updating a pull request
- Delegating a completed task to another agent
- Moving to the next task in a plan
- Claiming a review round is complete

## Common Rationalizations

| Rationalization | Reality |
|---|---|
| "I just ran this 2 minutes ago" | Did you change anything since? If yes, re-run. |
| "The reviewers will catch it if something's wrong" | Your job is to not send broken code to review. |
| "Running tests takes too long" | Shipping broken code takes longer to fix. |
| "I can see from the code that it's correct" | Code reading is not test execution. Run the test. |

## Red Flags

- Claiming completion without showing command output
- Skipping verification because "nothing relevant changed"
- Verifying a subset of tests and claiming all tests pass
- Running tests once and not re-running after a subsequent fix

## Verification

This skill is self-referential: following it IS the verification. There is no checklist item beyond:

- [ ] The command was run freshly
- [ ] The full output was read
- [ ] The output supports the claim being made
