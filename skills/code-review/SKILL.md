---
name: code-review
description: Use this skill to review frontend code changes for work that is unfinished or broken. Use when asked to "review my code", "review my branch", "check my changes". This skill checks the changes against the goal, looks for missing pieces and breakages, and recommends fixes.
---

# Start from fresh

Assume no prior knowledge of what is being reviewed. A review must be unbiased, so it must not be shaped by earlier work.

* Forget everything from earlier in this session about the feature, its code, and how it was planned or built. This includes any work done earlier in the session on acceptance criteria or a technical plan, and any code written or discussed.
* Do not rely on memory of earlier conversation as the review criteria. Use only what the developer provides for this review, and what is found in the code.
* Even if acceptance criteria or a technical plan are provided as review criteria, start the review from fresh. Read them as if seeing them for the first time, and form your own understanding of the change from the code itself. Do not assume the code does what the criteria or plan say it does.

# Step 0 - Gather review criteria

This review needs three things:

1. The acceptance criteria. These are the things the change must do to count as finished. They must be provided for this review, for example pasted or as a file. Do not use criteria remembered from earlier in the session. If they are not provided, ask for them before going any further.
2. The branch to review. If it is not provided, review the current branch.
3. The branch to compare against. If it is not provided, compare against the main branch.

# Step 1 - Perform the review

Get the changes with `git diff <base>...HEAD`, or read the named files. Look only at lines that were added or changed, plus enough nearby code to understand them.

Use the acceptance criteria as the measure of success. Read each one and find the code that delivers it. Then work through the checks below.

## Is anything unfinished?

Read the code for work that appears to be done but is not.

* Every acceptance criterion has matching code. Note any that are missing or only partly done.
* Everything new is connected and used by the rest of the code.
* No leftovers remain from development.
* Every outcome the code can produce is handled, not just the successful one.

## Is anything broken?

Read the code for things that would fail when it runs.

* The code does what the acceptance criteria say it should.
* Unusual or missing data is dealt with.
* Existing code that depends on the changes still works. Find everything that uses the changed code and confirm it was not harmed.

## Are the standards met?

Check the changes against the [`coding-standards`](../../rules/coding-standards.md) rule.

# Step 2 - Report findings

Rank each finding using the [`priority`](../../rules/priority.md) rule.

For each finding, say what is wrong, where it is, and why it matters to the person using the screen. Suggest a fix. If something might be unfinished but you cannot tell, say so and ask, rather than guessing.

Write the report using the [`laymans-terms`](../../rules/laymans-terms.md) rule.

# Step 3 - Implement changes

This final step is optional. Ask the developer for permission. Do not make any code changes unless explicit permission is given. The developer does not have to give permission and can use this as a report only.
