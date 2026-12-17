---
name: optimise-memoization
description: Memoize expensive computations in React components, and remove memoization that gives no performance benefit.
---

Use memoization wisely. Add it where there is a measurable performance benefit, remove it where there is not. Never change a dependency array to gain performance. Dependencies must always be complete and correct.

## Expensive computation

When a value is expensive to compute (large lists, heavy filtering, sorting, or arithmetic) and is recomputed on every render, memoize it with `useMemo`.

### Incorrect ❌

This example filters and sorts the whole list on every render, even when `products` and `query` have not changed:

```typescript
const Products = ({ products, query }: Props) => {
  const visible = products
    .filter(product => product.name.includes(query))
    .sort((a, b) => a.price - b.price);

  return <ProductList products={visible} />;
};
```

### Correct ✅

This example only recomputes when `products` or `query` change:

```typescript
const Products = ({ products, query }: Props) => {
  const visible = useMemo(
    () =>
      products
        .filter(product => product.name.includes(query))
        .sort((a, b) => a.price - b.price),
    [products, query],
  );

  return <ProductList products={visible} />;
};
```

Do not use `useMemo` or `useCallback` to avoid repeated network requests. Requests are side effects, so use an effect or a data hook (see [`extract-logic`](./extract-logic.md)).

## Overuse

Do not memoize cheap expressions, such as simple boolean, number, or string results. Only memoize a callback when it is passed to a memoized child (`React.memo`) or is a dependency of another hook. Memoization is also pointless when a dependency changes on every render.

### Incorrect ❌

This example memoizes a callback that is only passed to a native `button`. It also changes whenever `count` changes, so the overhead gives no performance benefit, and may even be negative:

```typescript
const Counter = () => {
  const [count, setCount] = useState(0);

  const increment = useCallback(() => {
    setCount(count + 1);
  }, [count]);

  return (
    <>
      <div>{count}</div>
      <button onClick={increment}>Increment</button>
    </>
  );
};
```

### Correct ✅

This example does not memoize the callback, because nothing benefits from it staying the same between renders:

```typescript
const Counter = () => {
  const [count, setCount] = useState(0);

  const increment = () => {
    setCount(count + 1);
  };

  return (
    <>
      <div>{count}</div>
      <button onClick={increment}>Increment</button>
    </>
  );
};
```
