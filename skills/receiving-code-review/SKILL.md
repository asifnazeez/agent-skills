---
name: receiving-code-review
description: Evaluates incoming code review feedback with technical rigor — verifying before implementing, clarifying before assuming, and pushing back when warranted. Use when you receive code review comments. Use when review feedback is unclear, potentially wrong, or conflicts with architectural decisions.
---

# Receiving Code Review

## Overview

Treat every review comment as a hypothesis, not a verdict. Your job is READ → UNDERSTAND → VERIFY → EVALUATE, then either implement or push back with technical reasoning. Never accept feedback performatively or implement without understanding.

For the other direction — requesting and conducting reviews — see `code-review-and-quality`.

## When to Use

- Receiving review comments from a human partner or external reviewer
- Deciding whether to implement a suggestion or push back
- Processing ambiguous or potentially incorrect feedback
- Working through multi-item review batches

## Protocol

### Step 1 — Read completely

Read all feedback before responding to any of it. Related items may clarify each other.

### Step 2 — Restate requirements

For each piece of feedback, confirm your understanding by restating the requirement in your own words. If you can't restate it, you don't understand it — ask for clarification before proceeding.

### Step 3 — Verify against the codebase

Check whether the feedback is technically sound:
- Does implementing it break existing functionality?
- Do you understand the original rationale for the current approach?
- Does the reviewer have full context (or are they missing something)?

For external reviewers especially: grep the codebase for actual usage before accepting suggestions about "missing professional features" — you may already have it (YAGNI).

### Step 4 — Evaluate

**Implement if:** The feedback is technically correct, you understand why, and it doesn't conflict with established architecture.

**Clarify if:** The feedback is ambiguous. Stop. Ask. Do not implement partial understanding, especially for multi-step suggestions where items may depend on each other.

**Push back if:** The feedback is technically incorrect for your stack, breaks functionality, violates YAGNI, or conflicts with a documented architectural decision. Push back with reasoning, not preference.

### Step 5 — Respond

Use concrete acknowledgment, not social affirmation:

| Instead of | Use |
|---|---|
| "You're absolutely right! Great point!" | "Fixed. Moved token validation to middleware layer." |
| "That's a really good suggestion!" | "Clarification needed: does this apply to the refresh token endpoint too?" |
| "I see what you mean, I'll think about it" | "Declining: this pattern conflicts with our existing auth architecture. The current approach is intentional because [reason]." |

## Processing Multi-Item Feedback

Order of operations:
1. Clarify all unclear items first
2. Address blocking issues (correctness, security)
3. Apply simple fixes
4. Tackle complex refactoring last
5. Test each change individually — don't batch and test once at the end

## Grounds for Pushback

- Implementation breaks existing functionality
- Reviewer lacks context about a constraint or prior decision
- Suggestion violates YAGNI (grep shows the feature isn't used)
- Technically incorrect for this language/framework/stack
- Conflicts with a documented architectural decision (see `documentation-and-adrs`)

## Common Rationalizations

| Rationalization | Reality |
|---|---|
| "They're senior, so they're probably right" | Authority is not correctness. Verify. |
| "I'll implement it to avoid conflict" | Implementing wrong suggestions ships bugs. Push back. |
| "I'll figure out what they meant as I go" | Ambiguity compounds. Ask first. |
| "I tested my original code, so their suggestion must be wrong" | Check their concern specifically. Don't dismiss without verifying. |

## Red Flags

- Responding with gratitude before verifying technical soundness
- Implementing without being able to restate what you're implementing and why
- Making multiple review changes in one commit (can't isolate regressions)
- Accepting external suggestions without checking for actual usage in the codebase
- Skipping pushback to avoid friction

## Verification

After processing a review:
- [ ] Every feedback item has been explicitly handled (implemented, clarified, or pushed back with reasoning)
- [ ] No ambiguous items were implemented without first clarifying
- [ ] Each change was tested individually
- [ ] Full test suite passes (see `verification-before-completion`)
