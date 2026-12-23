---
name: technical-plan
description: Use this skill to run a planning session and create a technical plan for building a feature. Use when asked to "create a technical plan", "plan this feature". This skill gathers requirements, looks for missed criteria and edge cases, and then produces a plan that a developer or agent can follow.
---

# How to ask questions

Ask only one question at a time. Never send a list of questions in one message. Wait for the developer to answer each question before asking the next, and do not move on to the next step until the current question is answered. If an answer raises a new question, ask that next. This applies to every step below, including when using the `grilling` skill.

# Step 0 - Gather requirements

This planning session needs one thing: the acceptance criteria, created previously using the [`acceptance-criteria`](../acceptance-criteria/SKILL.md) skill.

If they are missing, ask for them before going any further. Do not write them as part of this session. Point the developer to the `acceptance-criteria` skill instead.

# Step 1 - Find missed criteria and edge cases

Read the acceptance criteria and check them for anything that would stop a plan being written.

* Resolve every item listed under `Open questions` with the developer, one at a time.
* Look for gaps, missing steps, and unusual situations that the criteria do not cover.
* Agree any changes with the developer, one at a time, before using them.

Use the refined criteria for the rest of this session.

# Step 2 - Find out more

Look for anything still unknown that the plan depends on.

* Read the existing code that the feature will touch, so the plan fits what is already there.
* Use the `grilling` skill to ask the developer, one question at a time, about anything that cannot be answered from the code, such as choices between different approaches, limits, or things outside this codebase.
* Pause and ask rather than guessing. Do not continue until every question that would change the plan is answered, each one asked and answered before the next.

# Step 3 - Produce the plan

Write the plan as logical steps that a developer or agent can follow to deliver the feature. Each step should be small enough to be built and checked on its own. Put the steps in the order they should be done.

Include the following:

1. `Summary` - A short plain description of what will be built and why.
2. `Approach` - The chosen approach, and any other approaches that were considered and why they were not chosen.
3. `Steps` - The ordered steps. For each one, say what will be added or changed, and link to the relevant code or documentation.
4. `Criteria and edge cases` - Show which step delivers each acceptance criterion and each edge case. Every criterion and edge case must belong to at least one step.
5. `Tests` - What will be tested, following the [`test-coverage`](../../rules/test-coverage.md) rule.
6. `Risks and open questions` - Anything that could go wrong, or is still undecided, and who needs to decide it.

Make sure the plan meets the [`coding-standards`](../../rules/coding-standards.md) rule.

Present the plan in a way that is easy for a person to read. Use the [`laymans-terms`](../../rules/laymans-terms.md) rule for the summary and the risks. The steps may use technical detail where it is needed.

# Step 4 - Confirm the plan

Ask the developer to review the plan and say what should change. Update it until they are happy. Do not start building. The plan can be handed to the [`build-feature`](../build-feature/SKILL.md) skill.
