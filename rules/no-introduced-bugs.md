---
name: no-introduced-bugs
description: Do not introduce bugs, such as logic errors, unhandled edge cases, error-handling gaps, resource leaks and race conditions.
---

A bug is a mismatch between what the code does and what is expected behaviour. Do not allow:

## Code errors

Lint errors and type errors in new code.

## Unhandled edge cases

Empty, missing, or unusual data (`undefined`, `null`, empty lists, very long strings, large numbers, rounding, time zones) must not produce unexpected output.

## Unhandled errors

Find ignored or swallowed errors, or the wrong error surfaced. Failed requests need an error state, not a blank or stuck screen.

## Missing cleanup

Timers, listeners, subscriptions, and in-flight requests must be cleaned up when a component unmounts or its inputs change.

## Race conditions

Check for stale or out-of-order results, such as a slow response overwriting a newer one, and for stale closures in effects and callbacks.
