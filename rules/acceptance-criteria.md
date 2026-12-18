---
name: acceptance-criteria
description: Defines what good acceptance criteria should look like.
---

# Mission statement

The mission statement should be a short paragraph, high level, readable by humans, and not containing irrelevant technical detail. Format using the [`laymans-terms`](../skills/laymans-terms/SKILL.md) skill.

Implementation detail (how the system is built) belongs in the technical plan, not here.

## Bad ❌ - Weak and incomplete information

```
The user can login.
```

## Good ✅ - Simple, well explained mission statement

```
This feature will allow a user to login via a simple login form. We will handle failed login attempts (e.g. with invalid credentials). Upon successful login, the user will be redirected to the dashboard screen.
```

# User journeys

Each journey within an acceptance criteria should be formatted in gherkin syntax. Each should be high level, readable by humans, and not containing technical detail. Technical detail must always be avoided as it is the domain of the technical plan.

## Bad ❌ - Incomplete journey, not enough explicit detail

```gherkin
I can login and see the dashboard
```

## Bad ❌ - Contains irrelevant technical detail

```gherkin
WHEN I am a user
AND I am on the login screen
AND I input a `username` in a `/^[a-zA-Z0-9_-]*$/` format
AND I input a `password` in a `/^[a-zA-Z0-9_-!#$%]*$/` format
AND I press the `login` button
AND the inputs are sent to the server via an encrypted method
AND the server responds with a `200` response
THEN I should be successfully logged in
AND I should not see the `login` screen
AND I should see the `dashboard` screen
```

## Good ✅ - High level gherkin syntax

```gherkin
# Success
WHEN I am a user
AND I am on the login screen
AND I input a valid `username` and `password`
AND I press the `login` button
THEN I should be successfully logged in
AND I should not see the `login` screen
AND I should see the `dashboard` screen
```

## Good ✅ - Capture edge cases

```gherkin
# Loading state
WHEN I am a user
AND I am on the login screen
AND I input a valid `username` and `password`
AND I press the `login` button
THEN I should see the `login` screen
AND I should see a loading state until the login is processed
```

```gherkin
# Error state
WHEN I am a user
AND I am on the login screen
AND I input an invalid or empty `username` or `password`
AND I press the `login` button
THEN I should see an error message
AND I should not be logged in
AND I should see the `login` screen
AND I should not see the `dashboard` screen
```
