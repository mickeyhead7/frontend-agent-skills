---
name: risk
description: Assigns a risk to code changes, whether proposed or already made.
---

Rank each item by risk. An item is any code change, whether it is only proposed or has already been made.

1. [HIGH] - Items that touch critical, shared areas, or core features of the application
2. [MEDIUM] - Items that touch user-facing features; may affect user experience
3. [LOW] - Small items, e.g. visual or copy changes

## Applying the risk

Rank by the risk the item carries for existing behaviour. Define by the following criteria:

* Does the item touch a critical or shared area, such as code that many features rely on?
* Does the item touch a core feature that users depend on to complete their main tasks?
* Could the item alter or break behaviour that already works?
* Is the code in the item used widely, so that a mistake would spread to many places?
* Does the item affect what users see or do, or only code behind the scenes?
* Would a mistake in the item be easy to spot and easy to undo, such as in a visual or copy change?
