---
name: priority
description: Provides an urgency ranking for any code change, review finding, or error.
---

Rank each item in order of urgency, defined by what is at stake if the item is wrong, unfinished, or left unaddressed. An item is anything that needs attention in the code, such as a code change, a review finding, or an error. This is separate from the [`risk`](./risk.md) rule, which ranks how sensitive the area touched by an item is.

1. [HIGH] - Broken features, critical issues or regression
2. [MEDIUM] - Questionable, incomplete, or fragile logic
3. [LOW] - Sub-optimal logic, which can optionally be improved

## Applying the ranking

Rank by how urgently the item needs attention. Define by the criteria in the [`risk`](./risk.md) rule, and by the following additional criteria:

* Is a feature already broken?
* How serious is the item if it reaches users?
* Does the item affect users often, or only in rare situations?

An item in a [HIGH] risk area should be ranked higher than the same item in a [LOW] risk area.
