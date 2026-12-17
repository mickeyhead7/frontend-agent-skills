---
name: no-regression
description: Do not allow code regression, including any unintended breakages to existing behaviour or tests.
---

Never allow a change that breaks existing functionality unless the break is explicitly intended and stated. Ignore style and new-feature correctness unless they affect existing behaviour. When a change is made, check for:

## Consumers

Find everything that uses the changed code (use `LSP` `findReferences`) and confirm each still works.

* Changed signatures, props, return values, or types, and any new `null`/`undefined`/throw paths.
* Renamed or removed exports, including re-exports and barrel files.
* Changed defaults, side effects, or shared state (context, stores, caches) that other code relied on.

## Dependencies

Check what the changed code relies on.

* Dependency bumps: read the changelog for breaking changes.

## Tests

Find deleted or weakened assertions, skipped tests, and changed behaviour with no test.

* Never delete, skip, or loosen a test to make a change pass.
* A changed expectation must be explained by an intended behaviour change.
* If the old behaviour had no test, add one before changing it (see [`test-coverage`](./test-coverage.md)).
