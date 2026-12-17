---
name: typescript-preferences
description: Do not use `as` or `any` to bypass the type checker. Use fully typed values.
---

Do not use discouraged TypeScript that creates "code smell", type mismatches, or incomplete data.

## Do not use `as` or `any`

Do not use `as` or `any` as a cheap way to bypass the type checker, for example to mock data in tests. They hide missing or incorrectly typed properties.

Use `unknown` only for genuinely unknown input (such as external data), and narrow it before use. Never use it to avoid typing a value you control.

### Incorrect ❌

```typescript
interface Account {
  id: string;
  name: string;
  dateOfBirth: string;
}

const partialAccount = { id: '1234' } as Account;
const anyAccount: any = { id: '1234' };
const unknownAccount: unknown = { id: '1234' };
```

### Correct ✅

Use correctly-typed, complete values.

```typescript
interface Account {
  id: string;
  name: string;
  dateOfBirth: string;
}

const account: Account = { id: '1234', name: 'John Smith', dateOfBirth: '2000-01-01' };
```
