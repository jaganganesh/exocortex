---
Date: "2026-12-26"
Tags:
  - javascript
  - functions
  - es6
  - parameters
Linking Notes:
  - "[[JS 03 - Functions, Scope & Closures]]"
Reference:
  - "MDN Web Docs — Default Parameters & Rest Parameters"
---

## Idea

Modern JavaScript functions support **default parameter values**, **rest parameters (`...args`)**, and **Immediately Invoked Function Expressions (IIFEs)** for isolated one-off execution (including top-level `async` blocks in non-module scripts).

### Syntax & Clean Example

```js
// 1. Default parameters trigger ONLY on `undefined` (NOT null, 0, or "")
function createRequest(url, { timeout = 5000, retries = 2 } = {}) {
  return { url, timeout, retries };
}

console.log(createRequest("/api/users")); // { url: "/api/users", timeout: 5000, retries: 2 }

// 2. Rest parameters capture remaining args into a REAL Array
function sumAll(multiplier, ...numbers) {
  return numbers.reduce((acc, n) => acc + n, 0) * multiplier;
}
console.log(sumAll(2, 10, 20, 30)); // 120

// 3. Modern async IIFE (useful in CommonJS / inline scripts without top-level await)
(async () => {
  const ready = await Promise.resolve("Boot complete");
  console.log(ready);
})();
```

### Under the Hood / How It Works

- **Lazy default evaluation:** Default expressions are evaluated **fresh on every call** (unlike Python!). `function addItem(item, list = [])` creates a brand-new array each time — no shared mutable default bug.
- **Rest vs `arguments`:** Legacy `arguments` is an array-like object (missing `.map()`/`.reduce()`), unavailable in arrow functions, and hurts optimization. Always use `...rest`.
- **IIFEs today:** Historically used to simulate block scope and modules before ES6; today `{ const x = 1; }` blocks and ES Modules handle encapsulation cleanly, so IIFEs are mainly used for one-off `async` scopes or returning a computed `const`.

### Common Pitfalls & Interview Traps

- **Forgetting `= {}` on destructured options:** `function f({ a = 1 }) {}` crashes with `TypeError` if called as `f()` with no arguments. Always write `function f({ a = 1 } = {}) {}`.
- **Passing `null` to a default parameter:** `fn(null)` keeps `null` — defaults only activate for `undefined`.

### Interview Quick-Check

> **Q:** Does `function push(val, arr = []) { arr.push(val); return arr; }` share the same default array across calls?
> **A:** No! In JavaScript, default parameter expressions are re-evaluated on every call where the argument is `undefined`, creating a fresh `[]` each time.

## Related Ideas

- [[Destructuring Objects and Arrays]] — Combining defaults with destructuring cleanly
- [[Spread and Rest Operators (...)]] — Rest collects; spread expands
- [[ES Modules (ESM) vs CommonJS (CJS)]] — Why ESM replaced classic module-pattern IIFEs
