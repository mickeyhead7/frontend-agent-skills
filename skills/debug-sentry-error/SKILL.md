---
name: debug-sentry-error
description: Use this skill to debug an error reported in Sentry, e.g. "debug Sentry error {$ID}". fetches the error and attempts to diagnose the cause and propose a fix, and - only on explicit confirmation - implement the fix.
---

# Step 0 - Ingest the Sentry error

Use the Sentry MCP to ingest the details of the Sentry error, via the error `$ID`. Request the `$ID` from the developer if not provided. Exit if an `$ID` cannot be provided.

# Step 1 - Debug error

Use the [`debug-error`](../debug-error/SKILL.md) skill to complete this task, passing the given Sentry error.
