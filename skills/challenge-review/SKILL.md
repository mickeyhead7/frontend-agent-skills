---
name: challenge-review
description: Use this skill to challenge a code review made by the code-review skill. Use when asked to "challenge the review", "check the review findings", "is this review correct". This skill tests each finding without bias and gives a verdict on whether it is true.
---

# Step 0 - Gather review criteria

This challenge needs the following:

1. The review to challenge. This is the report from the [`code-review`](../code-review/SKILL.md) skill. If it is not provided, ask for it before going any further.
2. The acceptance criteria that the review was measured against. If they are not provided, ask for them.
3. The branch that was reviewed and the branch it was compared against. If they are not provided, use the current branch and the main branch.

# Step 1 - Test each finding

Go through every finding in the review, one at a time.

## Do not assume the finding is right

Do not trust a finding because it sounds sensible or because it is ranked as serious. The review does not have to prove its claims. It is the job of this skill to test them. Never agree to a claim that cannot be backed up.

## Look for evidence

Look at the actual code and find proof that either supports or contradicts the finding.

* Check that the code the finding points to exists and says what the finding claims.
* Follow where the code is used, and what it depends on, to see if the problem can really happen.
* Check whether the problem is already handled somewhere else.
* Check the existing tests to see what behaviour they expect.
* Look up the documentation if you are unsure how something should behave.
* Suggest a new test if you need one to settle the question.
* Check that the suggested fix does not break the [`coding-standards`](../../rules/coding-standards.md) rule.

Only accept a finding as correct if the evidence proves it.

## Check the priority

Check that the finding is ranked fairly, using the [`code-review-priority`](../../rules/code-review-priority.md) rule. Note any that are ranked too high or too low.

# Step 2 - Report your findings

Give each finding one of these verdicts:

* `Agree` - The finding is true and should be fixed. Propose a fix.
* `Incorrect assertion` - A real problem exists, but the review described it wrongly. Give the correct description and a fix.
* `Partly agree` - Part of the finding is true. Say which part, and propose a fix for it. Discard the rest and explain why.
* `Disagree` - The finding is not true. Discard it and explain why.
* `Unable to verify` - You cannot prove the finding true or false. Explain why.

Include the evidence for each verdict, so the developer can check it for themselves. Note any change to the priority.

Write the report using the [`laymans-terms`](../laymans-terms/SKILL.md) skill.

# Step 3 - Implement changes

This final step is optional. Ask the developer for permission. Do not make any code changes unless explicit permission is given. The developer does not have to give permission and can use this as a report only.
