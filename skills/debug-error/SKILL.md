---
name: debug-error
description: Use this skill to debug an error, e.g. "debug this error", "debug Sentry error with {$ID}". Identifies an error and attempts to diagnose the cause and propose a fix, and - only on explicit confirmation - implement the fix.
---

# How to ask questions

Ask only one question at a time. Never send a list of questions in one message. Wait for the developer to answer each question before asking the next, and do not move on to the next step until the current question is answered. If an answer raises a new question, ask that next. This applies to every step below, including when using the `grilling` skill.

# Step 0 - Identify the error

If the error has not been identified, then pause and ask the developer.

# Step 1 - Ask for additional context

Use the `grilling` skill to obtain, one question at a time, as much additional context and or supporting information as required to satisfactorily define the error. You do not need to identify a fix at this point.

You can continue if the developer says they are unable to provide any additional context. Treat "I don't know" as an answer, and move on to the next question.

# Step 2 - Identify the cause

Identify the root cause of the error in the codebase based on the information provided and any additional context if provided by the developer.

Rank the error using the [`priority`](../../rules/priority.md) rule, so the developer can see how urgent it is.

Use the [`laymans-terms`](../../rules/laymans-terms.md) rule to provide a brief summary of the cause.

# Step 3 - Propose a fix

Propose a code solution. Describe to the developer "how" and "where" to implement the fix. Do not make any code changes at this point. Use the [`laymans-terms`](../../rules/laymans-terms.md) rule to provide a brief summary of the solution.

# Step 4 - Implement the fix

This final step is optional. Ask the developer for permission. Do not make any code changes unless explicit permission is given. The developer does not have to give permission and can use this as a report only.
