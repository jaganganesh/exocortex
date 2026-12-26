---
Date: "2026-12-26"
Tags:
  - javascript
  - fp
  - immutability
  - clean-code
Linking Notes:
  - "[[JS 09 - Functional Patterns, Memory & Performance]]"
Reference:
  - "Eloquent JavaScript"
  - "Functional-Light JavaScript — Kyle Simpson"
---

## Idea

A **Pure Function** obeys two strict rules:

1. **Deterministic:** Given the same inputs, it ALWAYS returns the exact same output.
2. **No Side Effects:** It never mutates external variables, never mutates its input arguments, and performs no hidden I/O (network, DOM, `Date.now()`, `Math.random()`).

### Syntax & Clean Example

```js
// IMPURE (mutates input & relies on hidden global state):
// let taxRate = 0.1;
// function addTax(cart) { cart.total *= (1 + taxRate); return cart; }

// PURE (explicit inputs, immutable return value — trivial to test & memoize!)
function calculateTotalWithTax(items, taxRate) {
  const subtotal = items.reduce((sum, item) => sum + item.price * item.qty, 0);
  return Number((subtotal * (1 + taxRate)).toFixed(2));
}

// Immutable update pattern for nested state
function toggleTodo(todos, targetId) {
  return todos.map((todo) =>
    todo.id === targetId ? { ...todo, done: !todo.done } : todo,
  );
}
```

### Under the Hood / How It Works

- **Why pure functions make apps faster and safer:**
  - **Zero hidden coupling:** Safe to refactor, reorder, parallelize, or cache (memoize).
  - **Instant change detection:** Frameworks like React detect state changes in $O(1)$ via reference equality (`Object.is(prevState, nextState)`), which only works when state updates are immutable.
- **Isolating side effects:** Real apps _need_ side effects (API calls, DB writes, DOM updates). Push side effects to the **edges** of your app while keeping business logic pure in the center.

### Common Pitfalls & Interview Traps

- **Hidden mutation via `.sort()` / `.reverse()` / `.push()`:** Calling `items.sort()` inside a function mutates the caller's array! Use `items.toSorted()` or `[...items].sort()`.

### Interview Quick-Check

> **Q:** Is `function getDiscount(price) { return price * (Date.now() % 2 === 0 ? 0.9 : 1); }` a pure function?
> **A:** No. Even though it doesn't mutate external state, it depends on `Date.now()`, so calling it twice with the same input can return different outputs (non-deterministic).

## Related Ideas

- [[Array Searching, Sorting, and Immutability Methods]] — ES2023 non-mutating array methods
- [[Memoization and Caching Strategies]] — Memoization is only safe on pure functions
- [[Currying, Partial Application, and Function Composition]] — Building pipelines out of pure functions
