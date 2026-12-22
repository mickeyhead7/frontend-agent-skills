---
name: priority
description: Ranks items such as code changes, review findings, and errors in priority order.
---

Rank each item in order of risk. This applies to code changes, review criteria and findings, and errors being debugged. Risk means what is at stake if the item is wrong, unfinished, or left unfixed:

1. [HIGH] - Broken features, critical issues or regression
2. [MEDIUM] - Questionable, incomplete, or fragile logic
3. [LOW] - Sub-optimal logic, which can optionally be improved

## Applying the ranking

* **Code changes** - Rank by the risk the change carries for existing behaviour. A [HIGH] change is one that touches critical behaviour or could cause a regression, not one that is known to be broken.
* **Review criteria and findings** - Rank by how serious the problem is if it ships. A [HIGH] finding is a broken feature or regression, and should be fixed first.
* **Errors** - Rank by how much the error harms users and how often it happens. A [HIGH] error stops users completing a core task, or is happening widely.

List items from highest to lowest. Report all rankings using the `laymans-terms` skill.
