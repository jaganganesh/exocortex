---
Date: "2026-12-26"
Tags:
  - javascript
  - functions
  - fp
  - callbacks
Linking Notes:
  - "[[JS 03 - Functions, Scope & Closures]]"
Reference:
  - "Eloquent JavaScript — Chapter 5: Higher-Order Functions"
---

## Idea

Because functions in JavaScript are **first-class citizens** (values you can store in variables, pass as arguments, and return), a **Higher-Order Function (HOF)** is any function that either:

1. **Takes one or more functions as arguments** (e.g., `map`, `filter`, `addEventListener`), OR
2. **Returns a new function** (e.g., `debounce`, `memoize`, middleware factories).

### Syntax & Clean Example

```js
// HOF that wraps any function to measure execution time (Decorator pattern)
function withTiming(label, fn) {
  return function timed(...args) {
    const start = performance.now();
    try {
      return fn.apply(this, args);
    } finally {
      const elapsed = (performance.now() - start).toFixed(2);
      console.log(`${label} took ${elapsed}ms`);
    }
  };
}

const sumRange = (n) => {
  let total = 0;
  for (let i = 1; i <= n; i += 1) total += i;
  return total;
};

const timedSum = withTiming("sumRange", sumRange);
console.log(timedSum(100_000));
```

### Under the Hood / How It Works

- **Preserving `this` and arguments:** Notice `fn.apply(this, args)` inside `timed`. Using a regular wrapper function (not an arrow) ensures that if `withTiming` wraps an object method, `this` is faithfully forwarded.
- **Abstraction over actions:** Regular functions abstract over _values_; HOFs abstract over _behaviors_ (eliminating duplicated boilerplate like logging, retries, caching, and auth checks).

### Common Pitfalls & Interview Traps

- **Callback Hell:** Deeply nested asynchronous callbacks hurt readability and error handling. Use Promises or `async`/`await` for async workflows instead of nested callbacks.
- **Inversion of Control:** Passing a callback to a third-party utility trusts it to call your callback once, on time, and with the right arguments.

### Interview Quick-Check

> **Q:** Why does our `withTiming` wrapper return a regular `function` instead of an arrow function?
> **A:** If someone attaches `timedFn` as a method on an object, a regular function preserves the caller's `this` and forwards it via `fn.apply(this, args)`. An arrow function would lose the object's `this`.

## Related Ideas

- [[Array Transformation - map, filter, and reduce]] — Built-in HOFs used every day
- [[Closures - How They Work and Practical Uses]] — HOFs returning functions rely on closures
- [[Currying, Partial Application, and Function Composition]] — Advanced HOF techniques
- [[Debounce vs Throttle]] — Classic HOF interview questions
