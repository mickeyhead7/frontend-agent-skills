---
name: no-higher-order-functions
description: Never use higher-order components (functions that wrap a component). Use hooks instead.
---

Never write or use higher-order components (HOCs), which are functions that take a component and return a wrapped one. They hide where props come from, are hard to type, and scatter logic away from the component that uses it. Use a hook instead.

Array methods such as `map`, `filter`, and `reduce` are not covered by this rule.

## Incorrect ❌

```typescript
const withAccount = Component => props => {
  const account = useAccount();

  return <Component {...props} account={account} />;
};

const Account = ({ account }) => {
  return (
    <div>
      {account.firstname} {account.lastname}
    </div>
  );
};

export default withAccount(Account);
```

## Correct ✅

```typescript
const Account = () => {
  const account = useAccount();

  return (
    <div>
      {account.firstname} {account.lastname}
    </div>
  );
};

export default Account;
```
