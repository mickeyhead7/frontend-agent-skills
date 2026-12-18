---
name: build-feature
description: Use this skill to build a feature. Use when asked to "build a feature", "build this plan". This skill builds a feature by following a technical plan, meeting the coding standards, and checking the result against the plan.
---

# Step 0 - Gather the plan

Building a feature needs a technical plan. It should have been created using the [`create-technical-plan`](../create-technical-plan/SKILL.md) skill.

If there is no plan, ask for one. Do not go any further without it. Offer to create one with the `create-technical-plan` skill.

# Step 1 - Build the feature

Build the feature by following the plan, one step at a time, in the order given.

* Meet the [`coding-standards`](../../rules/coding-standards.md) rule as you go, rather than fixing it afterwards.
* Write the tests that the plan calls for alongside the code they test.
* Keep to the plan. Do not add extra features, and do not change things the plan does not mention.
* Stop and ask the developer if a step is unclear, if the plan looks wrong, or if the code does not match what the plan expects. Do not guess, and do not quietly change the plan.
* Finish and check each step before starting the next.

# Step 2 - Check the result

When every step is done, check the work.

* Run the project's tests, type checks, and code style checks. Fix any problems that your changes caused.
* Go through the plan's list of acceptance criteria and edge cases. Confirm that each one is delivered by the code and covered by a test.
* Confirm that nothing was left unfinished, such as placeholder text, fake data, or debugging code.

# Step 3 - Report

Report what was built using the [`laymans-terms`](../laymans-terms/SKILL.md) skill. Include:

1. `Built` - What was built, with links to the main code.
2. `Differences from the plan` - Anything done differently, and why.
3. `Not done` - Anything left out or still failing, and why.

Suggest running the [`code-review`](../code-review/SKILL.md) skill next.
