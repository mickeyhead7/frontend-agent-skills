---
name: acceptance-criteria
description: Use this skill to create acceptance criteria. Use when asked to "create acceptance criteria", "write acceptance criteria", "draft acceptance criteria", "define what done looks like". This skill starts from a mission statement, then works with the developer to build out journeys, edge cases, and a complete set of acceptance criteria.
---

# How to ask questions

Ask only one question at a time. Never send a list of questions in one message. Wait for the developer to answer each question before asking the next, and do not move on to the next step until the current question is answered. If an answer raises a new question, ask that next. This applies to every step below, including when using the `grilling` skill.

# Step 0 - Gather the mission statement

Every set of acceptance criteria starts with a mission statement. It is a short, high-level, human-centric description of what the feature is for. It does not require technical detail. It will guide every journey that follows.

If the user has not provided one, ask for it. Use the `grilling` skill to draw it out: who is the user, what are they trying to do, and why does it matter? Do not invent a mission statement for the user. You may propose a draft from what they have told you, but they must confirm it.

Do not continue until the mission statement is confirmed. If one cannot be established, exit.

Use the [`acceptance-criteria`](../../rules/acceptance-criteria.md) rule for definitions of a good mission statement.

# Step 1 - Define the scope

Use the `grilling` skill to establish the boundaries of the mission statement. Ask about each of the following in turn, one question at a time:

* Who are the users or roles involved?
* What is in scope? What is explicitly out of scope?
* What must already be true before the feature is used (preconditions)?
* Are there existing designs, tickets, or documents to work from?

Summarise the scope back to the developer and get confirmation before moving on.

# Step 2 - Identify the journeys

From the mission statement and scope, propose a list of the human-centric journeys (use cases) the feature must support. Start with the main (happy) path, then list any alternative paths. Give each journey a short name only at this stage.

Confirm the list with the developer. Add, remove, or merge journeys until they agree it is complete.

# Step 3 - Build out each journey

For each confirmed journey, work with the developer to write explicit, logical steps, including inputs and desired outcomes that can be tested. Write them using the [`acceptance-criteria`](../../rules/acceptance-criteria.md) rule. Ask questions one at a time if anything is unclear; never fill a gap with a guess.

Each criterion must be testable: someone must be able to say pass or fail without asking what was meant.

# Step 4 - Discover edge cases

Look for steps, inputs, or outcomes that have not been covered. Consider things like loading states, error handling, empty inputs, invalid inputs, repeated actions, and interruptions.

Confirm each edge case with the developer one at a time; they may not be needed. Complete and refine each one that is needed. Ask questions one at a time if needed.

# Step 5 - Provide the acceptance criteria

Provide the finished acceptance criteria using the [`laymans-terms`](../../rules/laymans-terms.md) rule for the prose parts. Use the [`acceptance-criteria`](../../rules/acceptance-criteria.md) rule for definitions of good user journeys and edge cases. Provide the acceptance criteria in the following format:

1. `Mission statement` - The confirmed, human-centric desired outcome of the feature
2. `Scope` - Users involved, what is in scope, and what is out of scope
3. `Use cases and journeys` - Each journey, including its edge cases
4. `Open questions` - Anything that is still undecided. Do not drop these; list them so they can be resolved
