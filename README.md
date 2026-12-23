# frontend-agent-skills

This repository contains skills and rules that guide an artificial intelligence coding assistant. They are written for software engineers.

The skills are currently aimed at people who build what users see on a screen (frontend engineers). This may widen in future.

## How it fits together

A skill is a set of steps the assistant follows to do a job, such as reviewing code. A rule is a standard the assistant must meet while doing that job, such as "do not break things that already work". Skills use rules, and some skills use other skills.

## The skills

### [`acceptance-criteria`](skills/acceptance-criteria/SKILL.md)

Writes the list of things a feature must do before it counts as finished, starting from nothing. It first asks you for a short mission statement that says what the feature is for. It then asks questions to build out the scope, each journey a user might take, and the unusual situations. You get a finished list, plus any questions that are still open.

### [`technical-plan`](skills/technical-plan/SKILL.md)

Turns a finished list of things a feature must do into a step-by-step plan for building it. The list must already exist, made with the `acceptance-criteria` skill. First it settles any open questions in the list and looks for missing steps and unusual situations, and asks you about anything unclear. The plan shows which step delivers each requirement. It does not build anything.

### [`build-feature`](skills/build-feature/SKILL.md)

Builds a new feature by following a plan made by the `technical-plan` skill. It works one step at a time, meets the coding standards, writes the tests, and checks the result against the plan. It stops and asks you if the plan is unclear or looks wrong.

### [`pr-description`](skills/pr-description/SKILL.md)

Writes the description for a pull request, for both people and assistants to read. It needs the finished list of things the feature must do (from the `acceptance-criteria` skill), the plan (from the `technical-plan` skill), and the changes on your branch. It reports the mission statement, a short summary of what changed, why, where, and the behaviour to expect as a result, and where the work differs from the plan. It only writes the description. It does not open the pull request.

### [`code-review`](skills/code-review/SKILL.md)

Reads the changes on a branch and looks for work that is unfinished or broken in code that builds what users see on a screen. It checks the changes against your goals and the coding standards. It then reports what it found, most serious problems first. It only changes code if you say yes.

### [`challenge-review`](skills/challenge-review/SKILL.md)

Takes the report from the `code-review` skill and tests whether each finding is really true. It also checks that each finding was ranked fairly. It gives a verdict on each finding, such as agree or disagree. It only changes code if you say yes.

### [`debug-error`](skills/debug-error/SKILL.md)

Helps you find out why something is going wrong. It asks you questions, finds the cause, ranks how urgent the error is, and suggests a fix. It only applies the fix if you say yes.

### [`debug-sentry-error`](skills/debug-sentry-error/SKILL.md)

Does the same job as `debug-error`, but starts from an error that was recorded in Sentry, a tool that collects errors from live apps. You give it the error's identification number.

### [`explain`](skills/explain/SKILL.md)

Explains something in short, simple sentences that anyone can follow. Use it when something is too technical or you do not understand it. It asks what you want explained if you have not said, then answers using the `laymans-terms` rule.

## The rules

### [`coding-standards`](rules/coding-standards.md)

The main list of standards. It brings together the rules below so that skills can use them all at once.

### [`acceptance-criteria`](rules/acceptance-criteria.md)

Describes what a good list of "things a feature must do" looks like. It has a short mission statement that anyone can read, and each user journey is written in plain steps, with no technical detail.

### [`code-comments`](rules/code-comments.md)

Sets how notes inside code are written. A note explains why something is done, not what the code does. It is kept short, and notes that are out of date or commented-out code are removed.

### [`extract-logic`](rules/extract-logic.md)

Moves complicated working-out code out of screen components and into its own small, testable pieces. Very simple one-line logic is left where it is.

### [`folder-structure`](rules/folder-structure.md)

Sets out where code lives. Each part of an app is split into areas run by a product team, called domains. Every domain uses the same set of folders, such as components, screens, utilities, and GraphQL files.

### [`graphql`](rules/graphql.md)

GraphQL is how an app asks a server for data. This rule sets how those requests are named and written. Requests always use fragments, which are small, reusable lists of the fields wanted, instead of repeating field lists.

### [`graphql-mocks`](rules/graphql-mocks.md)

A mock is a pretend response used in place of a real server. This rule sets how mocks of GraphQL requests are made. They use fake but realistic data, and they are fully typed so mistakes are caught early. They can be reused in tests and stories.

### [`laymans-terms`](rules/laymans-terms.md)

Makes the assistant explain things in short, simple sentences that anyone can follow. Skills use it when they report back to you.

### [`no-higher-order-functions`](rules/no-higher-order-functions.md)

Avoids wrapping one component inside another function to give it extra features. Hooks, which are small reusable pieces of logic, are used instead, because they are easier to follow.

### [`no-introduced-bugs`](rules/no-introduced-bugs.md)

Makes sure new code does not add mistakes. This covers unusual data, errors that are ignored, and things that are not cleaned up when a component goes away.

### [`no-regression`](rules/no-regression.md)

Makes sure a change does not break something that already worked. It checks the code that uses the change, and it makes sure no tests were removed or weakened to hide a problem.

### [`optimise-memoization`](rules/optimise-memoization.md)

Memoization means remembering the result of slow work so it is not repeated. This rule uses it where it saves time, and removes it where it only adds clutter.

### [`priority`](rules/priority.md)

Sorts any code change, review finding, or error into high, medium, and low urgency, so the most serious items come first. It builds on the `risk` rule, adding questions about how serious the item is and how often it affects users.

### [`risk`](rules/risk.md)

Sorts code changes into high, medium, and low risk, based on how sensitive the part of the app they touch is. It works for changes that are only proposed as well as changes that have already been made. Changes to critical or shared areas rank highest, and small visual or wording changes rank lowest.

### [`single-purpose`](rules/single-purpose.md)

Keeps each piece of code to one job, and each job in its own file. Big components that do many things are split into smaller ones.

### [`test-coverage`](rules/test-coverage.md)

Asks for tests on new and changed code. The tests check normal use, unusual cases, and the full journeys a person takes through the app. Tests that involve GraphQL use the shared mocks.

### [`typescript-preferences`](rules/typescript-preferences.md)

Asks for values that are fully and correctly described in TypeScript, instead of shortcuts that switch the checking off.
