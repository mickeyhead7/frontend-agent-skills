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

# Step 1 - Summarise the changes

Work out the following:

* What was required - from the acceptance criteria
* What was actually changed - from the diff
* Where the change differs from the technical plan - compare the diff with the plan. Note anything planned but not done, anything done but not planned, and anything done differently

Do not describe every change. Roll them into one short summary. Rank the changes using the [`priority`](../../rules/priority.md) rule, where the level shows how much risk a change carries for existing behaviour, not that it is broken, and give the most weight in the summary to the highest-ranked ones.

Write all prose using the [`laymans-terms`](../laymans-terms/SKILL.md) skill.

# Step 2 - Report

Provide the PR description in the format below. Do not open the PR.

```markdown
## Mission statement

<Short paragraph gathered from the acceptance criteria>

## Summary of changes

* **What:** <What changed, in a few sentences>
* **Why:** <The purpose of the changes>
* **Where:** <The areas of the codebase touched, e.g. folders, screens, or domains>
* **Expected behaviour:** <What a user or developer should now see or experience because of the changes, in a few sentences>

## Differences from the technical plan

<List each difference in a line: planned but not done, done but not planned, or done differently. Write "None" if the change matches the plan>
```
