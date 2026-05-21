---
name: writing-skills
description: Creates new agent skills using test-driven principles — running pressure scenarios before writing, writing minimal documentation to address observed failures, then iterating. Use when adding a new skill to agent-skills. Use when editing an existing skill that has a documented failure mode.
---

# Writing Skills

## Overview

Writing skills is TDD applied to process documentation. Document observed failures first, then write the minimal skill that addresses those specific failures. Never write a skill without first knowing what failure it prevents.

## When to Use

- Adding a new skill to this project
- Editing an existing skill after observing an agent failure it should have prevented
- Auditing whether an existing skill is pulling its weight

**When NOT to use:** Documenting a one-off solution or a project-specific convention. Skills capture broadly applicable techniques, not local decisions.

## What Qualifies as a Skill

A skill earns its place when:
- The technique is not intuitively obvious to a capable agent
- It applies across multiple projects and contexts
- Others would repeatedly benefit from having it written down

Skip writing a skill for:
- One-off solutions to a specific problem
- Project-specific conventions (put those in `CLAUDE.md`)
- Techniques already covered by an existing skill (reference it instead)

## Process

### Step 1 — Establish the failing baseline (RED)

Before writing a word of the skill, run a pressure scenario without it:

1. Give an agent the task the skill is meant to handle
2. Observe how it fails naturally (the specific failure mode, not a general weakness)
3. Document the exact failure: what did the agent do? What should it have done?

This is the test. The skill exists to make this test pass.

### Step 2 — Write minimal skill content (GREEN)

Write the smallest skill that addresses the documented failures — not everything you know about the topic.

**Structure** (from `skill-anatomy.md` if it exists, otherwise follow existing skills):

```yaml
---
name: <kebab-case-name>
description: <What it does, third person>. Use when <trigger condition>. Use when <second trigger>.
---
```

Followed by sections: Overview, When to Use, Process, Common Rationalizations, Red Flags, Verification.

**Description rules:**
- Third person statement of what the skill does, then trigger conditions ("Use when...")
- Focus on triggering conditions — this is what Claude uses to decide whether to invoke the skill
- Never summarize the workflow in the description — that's what the skill body is for

### Step 3 — Test the skill (REFACTOR)

Run pressure scenarios again with the skill in place:
- Does the agent now avoid the original failure?
- Did the skill introduce new failure modes or loopholes?
- Are there edge cases the skill doesn't address that it should?

Iterate until the skill reliably prevents the documented failure without overcorrecting.

## Skill Types and Their Tests

| Type | Test approach |
|---|---|
| Discipline-enforcing (e.g., TDD) | Pressure scenario: give agent a reason to skip the step and verify it doesn't |
| Technique (e.g., incremental implementation) | Application test: give agent a multi-step task, verify it applies the technique |
| Pattern (e.g., dispatching parallel agents) | Recognition test: give agent a scenario where the pattern applies, verify it chooses it |
| Reference (e.g., git workflow) | Retrieval test: ask specific questions, verify answers match skill content |

## Avoiding Anti-Patterns

| Anti-pattern | Why it fails |
|---|---|
| Writing the skill before observing failure | You're documenting assumptions, not proven solutions |
| Making the description a workflow summary | Agents follow the description and skip the body |
| Including narrative examples | Long prose buries the actionable guidance |
| Duplicating content from another skill | Creates drift; reference the other skill instead |
| Writing for multiple languages/stacks | Dilutes focus; write language-specific notes as addenda |

## Common Rationalizations

| Rationalization | Reality |
|---|---|
| "I know what the skill should say" | You know what you'd write. You don't know what agents fail on. Run the baseline first. |
| "I'll test it after it's deployed" | Deployed untested skills fail in production. Test before merging. |
| "The description can summarize the skill" | Summaries replace reading. Trigger conditions encourage reading. |

## Red Flags

- Writing a skill based on intuition without a baseline failure scenario
- Description that starts with "This skill covers..." instead of what it does or "Use when..."
- Skill content that duplicates another skill in this project
- No verification section
- Content so long it would never be read in practice (split or trim)

## Verification

- [ ] Baseline failure scenario documented before writing started
- [ ] Skill addresses those specific failures (not hypothetical ones)
- [ ] Pressure scenario run with skill in place — failure no longer occurs
- [ ] YAML frontmatter valid: `name` and `description` fields present
- [ ] Description starts with third-person statement, ends with "Use when..." triggers
- [ ] No content duplicated from an existing skill (referenced instead)
