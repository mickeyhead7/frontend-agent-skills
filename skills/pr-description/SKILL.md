---
name: pr-description
description: Creates a PR description. Use when asked "create a PR description", "generate a PR description". Generates a PR description for both agent and human consumption from an ingested acceptance criteria and technical plan. It only writes the description; it does not open the PR.
---

# Step 0 - Gather criteria

This skill requires three things to create a PR description:

1. Acceptance criteria - Ideally generated using the [`acceptance-criteria`](../acceptance-criteria/SKILL.md) skill. This should include a mission statement
2. Technical plan - Ideally generated using the [`technical-plan`](../technical-plan/SKILL.md) skill
3. Code changes - Derive from the codebase

The developer must provide the acceptance criteria and the technical plan. If either is missing, ask for it, naming which one. Stop if either cannot be provided.

Derive the changes actually made from `git diff <base>...HEAD`. Use the branch named by the developer as the base, or the main branch if none is given. Use the current branch as `HEAD`, unless the developer names another.

# Step 1 - Parse criteria

Work out three things:

* What was required - from the acceptance criteria
* What was actually changed - from the diff
* Where the change differs from the technical plan - compare the diff with the plan. Note anything planned but not done, anything done but not planned, and anything done differently
* Which acceptance criteria are covered - read each journey and edge case in the acceptance criteria and find the change that delivers it. Mark each one as covered, partly covered, or not covered. Do not guess: if you cannot tell, mark it as not covered and say why

For each change made:

* Provide a high-level description of the change using the [`laymans-terms`](../laymans-terms/SKILL.md) skill
* Tag the change with a level of impact using the [`priority`](../../rules/priority.md) rule. Here the level shows how much risk the change carries for existing behaviour, not that it is broken
* Describe the purpose of the change
* Describe how a human can test or verify the change

# Step 2 - Report

Provide the PR description in the format below. Do not open the PR.

```markdown
## Mission statement

<Short paragraph gathered from the acceptance criteria>

## Changeset

Ordered by impact, highest first.

### 1. <Short title of the change>

* **Impact:** [HIGH | MEDIUM | LOW]
* **What changed:** <High-level description in layman's terms>
* **Why:** <Purpose of the change>
* **How to verify:** <Steps a human can follow to test the change>

### 2. <Short title of the change>

...

## Acceptance criteria

List every journey and edge case from the acceptance criteria.

* [x] <Criterion> - Covered by change <number>
* [ ] <Criterion> - Partly covered by change <number>. <What is missing>
* [ ] <Criterion> - Not covered. <Why>

## Differences from the technical plan

<List each difference: planned but not done, done but not planned, or done differently, with the reason if known. Write "None" if the change matches the plan>
```
