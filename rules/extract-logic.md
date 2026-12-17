---
name: extract-logic
description: Extract inline logic out of components into a function or hook with a single, testable concern.
---

Inline logic should be extracted into a separate function or hook so it can be tested in isolation. Discount simple, single-step logic.

## Discount simple logic

This example is single-step and does not need a unit test. Never extract simple logic like this:

```typescript
const hasTotal = total !== undefined;
```

## When to extract to a function

Extract to a function if the logic is a pure computation, with no React state, effects, or context.

This logic is hard to test inside a component:

```typescript
const total = items.reduce((sum, item) => sum + item.amount, 0);
```

Extract it into a standalone function that can be unit tested directly:

```typescript
const calculateTotal = (items: Array<Item>) => items.reduce((sum, item) => sum + item.amount, 0);
```

## When to extract to a hook

Extract to a hook if the logic uses React state, effects, or context, such as asynchronous logic that updates state and causes a re-render.

### Incorrect ❌ - Inline logic

```typescript
const Items = () => {
  const [loading, setLoading] = useState(true);
  const [error, setError] = useState<Error | undefined>(undefined);
  const [items, setItems] = useState<Array<Item>>([]);

  const fetchItems = useCallback(async () => {
    setLoading(true);
    setError(undefined);

    try {
      setItems(await fetchItemsFromApi());
    } catch (e) {
      setError(e instanceof Error ? e : new Error(String(e)));
    } finally {
      setLoading(false);
    }
  }, []);

  useEffect(() => {
    fetchItems();
  }, [fetchItems]);

  if (error) {
    return <ErrorComponent error={error} />;
  }

  if (loading) {
    return <Skeleton />;
  }

  return (
    <div>
      <ul>
        {items.map(item => (
          <li key={item.id}>{item.name} - {item.amount}</li>
        ))}
      </ul>
      <button onClick={fetchItems}>Refetch</button>
    </div>
  );
};
```

### Correct ✅ - Extracted logic

Extract it into a standalone, testable hook. The component is only concerned with rendering:

```typescript
const useItems = () => {
  const [loading, setLoading] = useState(true);
  const [error, setError] = useState<Error | undefined>(undefined);
  const [items, setItems] = useState<Array<Item>>([]);

  const fetchItems = useCallback(async () => {
    setLoading(true);
    setError(undefined);

    try {
      setItems(await fetchItemsFromApi());
    } catch (e) {
      setError(e instanceof Error ? e : new Error(String(e)));
    } finally {
      setLoading(false);
    }
  }, []);

  useEffect(() => {
    fetchItems();
  }, [fetchItems]);

  return { items, loading, error, fetchItems };
};

const Items = () => {
  const { items, loading, error, fetchItems } = useItems();

  if (error) {
    return <ErrorComponent error={error} />;
  }

  if (loading) {
    return <Skeleton />;
  }

  return (
    <div>
      <ul>
        {items.map(item => (
          <li key={item.id}>{item.name} - {item.amount}</li>
        ))}
      </ul>
      <button onClick={fetchItems}>Refetch</button>
    </div>
  );
};
```

Unmount and stale-response handling is omitted here for brevity. Real hooks must include it (see [`no-introduced-bugs`](./no-introduced-bugs.md)).
