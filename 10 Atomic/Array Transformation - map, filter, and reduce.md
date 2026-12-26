---
Date: "2026-12-26"
Tags:
  - javascript
  - arrays
  - fp
  - interview-essential
Linking Notes:
  - "[[JS 05 - Arrays, Collections & Iteration]]"
Reference:
  - "MDN Web Docs — Array"
  - "Eloquent JavaScript"
---

## Idea

`map`, `filter`, and `reduce` are the foundational trio of declarative, non-mutating array processing:

- **`map(fn)`:** Transforms every element 1-to-1 -> returns a new array of the **same length**.
- **`filter(pred)`:** Keeps elements where `pred` returns truthy -> returns a new array of **<= length**.
- **`reduce(fn, init)`:** Folds an array into a **single value** (number, object, Map, grouped structure, etc.).

### Syntax & Clean Example

```js
const orders = [
  { id: 1, item: "Keyboard", price: 80, paid: true },
  { id: 2, item: "Mouse", price: 40, paid: false },
  { id: 3, item: "Monitor", price: 300, paid: true },
];

// Readable pipeline: filter -> map -> reduce
const paidTotal = orders
  .filter((order) => order.paid)
  .map((order) => order.price)
  .reduce((sum, price) => sum + price, 0); // Always pass an initial value!

console.log(paidTotal); // 380

// Single-pass reduce (avoids intermediate arrays on very large datasets)
const summary = orders.reduce(
  (acc, order) => {
    if (order.paid) {
      acc.paidCount += 1;
      acc.revenue += order.price;
    }
    return acc;
  },
  { paidCount: 0, revenue: 0 },
);
```

### Under the Hood / How It Works

- **Sparse arrays:** `map`, `filter`, and `reduce` skip empty slots in sparse arrays (`new Array(3)`), whereas `for...of` visits them as `undefined`.
- **Efficiency note:** Chaining `.filter().map().reduce()` is super readable for normal arrays (<10k items). For hot loops over huge arrays, a single `for...of` or single `reduce` avoids allocating intermediate arrays.

### Common Pitfalls & Interview Traps

- **Omitting `initialValue` in `reduce()`:** `[].reduce((a, b) => a + b)` throws a `TypeError: Reduce of empty array with no initial value`! Always pass an explicit initial value (e.g., `0`, `{}`, `[]`).
- **Using `map()` for side effects:** Never use `map()` if you ignore its returned array — use `for...of` or `forEach()`.
- **Forgetting to `return acc` in `reduce()`:** Makes `acc` become `undefined` on the next iteration.

### Interview Quick-Check

> **Q:** What happens if you call `reduce()` on an empty array without providing an `initialValue`?
> **A:** It throws a `TypeError`. Passing an `initialValue` guarantees `reduce()` safely returns that initial value for empty arrays.

## Related Ideas

- [[Polyfill - Array map, filter, and reduce]] — Implementing all three from scratch for interviews
- [[Array Searching, Sorting, and Immutability Methods]] — Other essential array methods including `flatMap`, `toSorted`, and `find`
- [[Pure Functions, Immutability, and Side Effects]] — Why non-mutating pipelines prevent bugs
