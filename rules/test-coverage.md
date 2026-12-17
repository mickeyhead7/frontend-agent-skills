---
name: test-coverage
description: Introduced or changed code must have tests covering expected outcomes, edge cases, and full user journeys.
---

Any introduced or changed code should have accompanying tests. Discount simple, single-step logic (see [`extract-logic`](./extract-logic.md)). Tests should cover:

# Unit tests

Test logic in isolation. Assert on observable behaviour (return values, rendered output, calls to boundaries), not internal state or implementation details.

* Happy path for every public function, hook, and component.
* Edge cases: empty, zero, one, many, and maximum values, plus `undefined`, `null`, and very long strings.
* Failure paths: rejected promises, thrown errors, and invalid input. Assert the correct error is surfaced, not swallowed.
* UI states: loading, error, empty, and populated.
* Do not mock the behaviour under test. Only mock boundaries (network, storage, time, randomness).

# E2E tests

Cover the critical user journeys (for example sign up, purchase, cancel) through the real UI.

* One test per journey. Push permutations down to unit tests.
* Cover the failure journey for critical flows, such as a failed payment.
* Use user-facing selectors (role, label, text) over test IDs, CSS classes, or DOM structure.
* Each test sets up and cleans up its own data and does not depend on test order.

# Bugs

A bug fix must include a test that fails without the fix and passes with it.

# Quality

* Tests are deterministic. Control time, randomness, and network. Never rely on sleeps.
* Each test has one reason to fail, and a name that describes the behaviour, not the function.
* Never skip, weaken, or delete a test to make a change pass (see [`no-regression`](./no-regression.md)).
* A test must be able to fail. Avoid tests that assert nothing or only prove the mock was called.

# Mocked data

When a test involves GraphQL fragments, queries, mutations, or subscriptions, use the shared mocks at all times. They must follow the [`graphql-mocks`](./graphql-mocks.md) rule. If they don't exist yet, generate them in the folder defined by the [`folder-structure`](./folder-structure.md) rule.
