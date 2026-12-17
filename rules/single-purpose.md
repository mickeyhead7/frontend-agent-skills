---
name: single-purpose
description: Ensures methods and components are single-purpose, each in its own file.
---

Each method or component should have a single purpose. This might include multiple components working in unison, but should not mix concerns. Each purpose should live in its own file.

## When to split

If a component performs a series of complex operations, split it up. Move inline logic into functions or hooks (see [`extract-logic`](./extract-logic.md)), and move distinct views or sections into self-contained components.

### Incorrect ❌

The following example contains multiple purposes in one file:

1. Multiple views (details, history), switched by internal state
2. Duplicated UI
3. Complex inline logic with multiple concerns

```typescript
enum Page {
  Details = 'account-details',
  History = 'account-history',
}

const Account = () => {
  const [page, setPage] = useState<Page>(Page.Details);
  const [success, setSuccess] = useState<boolean | undefined>(undefined);
  const [error, setError] = useState<Error | undefined>(undefined);
  const [username, setUsername] = useState('');
  const [history, setHistory] = useState<Array<HistoryItem>>([]);

  useEffect(() => {
    fetchUserHistoryFromApi().then(setHistory);
  }, []);

  const handleSaveUsername = async () => {
    try {
      setSuccess(undefined);
      await saveUsernameViaExternalApi({ username });
      setSuccess(true);
    } catch (e) {
      setSuccess(false);
      setError(e instanceof Error ? e : new Error(String(e)));
    }
  };

  if (page === Page.Details) {
    return (
      <div>
        <ul>
          <li><a href="#" onClick={() => setPage(Page.Details)}>Details</a></li>
          <li><a href="#" onClick={() => setPage(Page.History)}>History</a></li>
        </ul>
        <div>
          <input type="text" name="username" onChange={event => setUsername(event.target.value)} />
          <button onClick={handleSaveUsername}>Save</button>
          {!!error && <div>There was an error.</div>}
          {!!success && <div>Username updated successfully!</div>}
        </div>
      </div>
    );
  }

  return (
    <div>
      <ul>
        <li><a href="#" onClick={() => setPage(Page.Details)}>Details</a></li>
        <li><a href="#" onClick={() => setPage(Page.History)}>History</a></li>
      </ul>
      <ul>
        {history.map(item => (
          <li key={item.id}>{item.title}</li>
        ))}
      </ul>
    </div>
  );
};
```

### Correct ✅

The previous example has been split by concern:

1. Views are separate pages, handled by routing
2. Shared UI is a shared component
3. Logic lives in hooks with a single concern each
4. Each purpose has its own file

Loading, error, and cleanup handling is omitted from the hooks for brevity. Real hooks must include it (see [`no-introduced-bugs`](./no-introduced-bugs.md)).

```typescript
// routes.ts
export enum Routes {
  Details = '/account/details',
  History = '/account/history',
}
```

```typescript
// components/AccountTabs.tsx
const AccountTabs = () => (
  <ul>
    <li><a href={Routes.Details}>Details</a></li>
    <li><a href={Routes.History}>History</a></li>
  </ul>
);
```

```typescript
// hooks/useEditUsername.ts
const useEditUsername = () => {
  const [success, setSuccess] = useState<boolean | undefined>(undefined);
  const [error, setError] = useState<Error | undefined>(undefined);
  const [username, setUsername] = useState('');

  const handleSaveUsername = async () => {
    try {
      setSuccess(undefined);
      await saveUsernameViaExternalApi({ username });
      setSuccess(true);
    } catch (e) {
      setSuccess(false);
      setError(e instanceof Error ? e : new Error(String(e)));
    }
  };

  return { error, success, username, setUsername, handleSaveUsername };
};
```

```typescript
// hooks/useAccountHistory.ts
const useAccountHistory = () => {
  const [history, setHistory] = useState<Array<HistoryItem>>([]);

  useEffect(() => {
    fetchUserHistoryFromApi().then(setHistory);
  }, []);

  return history;
};
```

```typescript
// pages/AccountDetails.tsx
const AccountDetails = () => {
  const { error, success, setUsername, handleSaveUsername } = useEditUsername();

  return (
    <div>
      <AccountTabs />
      <div>
        <input type="text" name="username" onChange={event => setUsername(event.target.value)} />
        <button onClick={handleSaveUsername}>Save</button>
        {!!error && <div>There was an error.</div>}
        {!!success && <div>Username updated successfully!</div>}
      </div>
    </div>
  );
};
```

```typescript
// pages/AccountHistory.tsx
const AccountHistory = () => {
  const history = useAccountHistory();

  return (
    <div>
      <AccountTabs />
      <ul>
        {history.map(item => (
          <li key={item.id}>{item.title}</li>
        ))}
      </ul>
    </div>
  );
};
```
