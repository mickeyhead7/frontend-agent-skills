---
name: code-comments
description: Defines how code comments should be used.
---

# When to comment

* Explain why the code does something, not what it does
* Do not restate what the code already says
* Delete commented-out code
* Update or remove comments when the code they describe changes

# Format

Keep code comments succinct. Keep a comment to one line if it fits within the line length limit. If a comment needs multiple lines then use a single comment block.

* Use `/** */` only to document a declaration, such as a function or type
* Use `/* */` for any other multiple line comment

### Incorrect ❌ - Multiple lines as separate line comments

```typescript
// This is a multiple line comment.
// Do not spread it over separate line comments.
```

### Correct ✅ - Documenting a declaration

```typescript
/**
 * Prices are held in pence, so that totals do not
 * pick up floating point rounding errors.
 */
const calculateTotal = (items: Array<Item>) => items.reduce((sum, item) => sum + item.amount, 0);
```

### Correct ✅ - Any other multiple line comment

```typescript
/*
 * The server returns the oldest item first,
 * so reverse the list to show the newest at the top.
 */
const newestFirst = [...items].reverse();
```
