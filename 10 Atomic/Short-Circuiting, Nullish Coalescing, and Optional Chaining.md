---
Date: "2026-12-26"
Tags:
  - javascript
  - operators
  - es2020
  - control-flow
Linking Notes:
  - "[[JS 02 - Control Flow, Operators & Error Handling]]"
Reference:
  - "MDN Web Docs — Optional Chaining & Nullish Coalescing"
---

## Idea

Modern JavaScript gives you three concise, bug-resistant operators for defaults and safe property access:

- **`??` (Nullish Coalescing):** Falls back ONLY when the left side is `null` or `undefined` (preserves `0`, `""`, and `false`).
- **`?.` (Optional Chaining):** Safely accesses nested properties, array elements, or methods, short-circuiting to `undefined` instead of throwing a `TypeError`.
- **`&&` / `||` (Logical Short-Circuiting):** Return one of their _actual operands_, not necessarily a boolean.

### Syntax & Clean Example

```js
const config = {
  port: 0,
  retries: null,
  theme: "",
  logger: {
    info: (msg) => console.log(`[INFO] ${msg}`),
  },
};

// ?? preserves valid falsy values (0, "") unlike ||
const port = config.port ?? 3000; // 0  (with || this would wrongly be 3000!)
const retries = config.retries ?? 3; // 3
const theme = config.theme ?? "light"; // ""

// Optional chaining on properties, arrays, and function calls
const logLevel = config.logger?.level ?? "warn"; // "warn"
const firstTag = config.tags?.[0]; // undefined (no crash)
config.logger?.info?.("Server ready"); // safely calls if function exists

// Logical assignment operators (ES2021)
const cache = {};
cache.timeout ??= 5000; // Assigns 5000 only if cache.timeout is nullish
```

### Under the Hood / How It Works

- **`a && b`:** Evaluates `a`; if falsy, returns `a` immediately without evaluating `b`. Otherwise returns `b`.
- **`a || b`:** Evaluates `a`; if truthy, returns `a` immediately. Otherwise returns `b`.
- **`?.` short-circuiting:** Once any link before `?.` is `null` or `undefined`, the _entire_ rest of the chain stops evaluating (preventing side effects in later expressions).

### Common Pitfalls & Interview Traps

- **Mixing `??` with `&&` or `||` without parentheses** throws a `SyntaxError` to prevent precedence bugs: always write `(a || b) ?? c`.
- **Overusing `?.`:** Don't slap `?.` on variables that _must_ exist — hiding missing required data turns loud bugs into silent `undefined` bugs later.

### Interview Quick-Check

> **Q:** What is the difference between `count || 10` and `count ?? 10` when `count` is `0`?
> **A:** `0 || 10` evaluates to `10` because `0` is falsy. `0 ?? 10` evaluates to `0` because `??` only falls back on `null` or `undefined`.

## Related Ideas

- [[Type Coercion and Truthy vs Falsy]] — Explains why `||` fails on `0`, ``, and `false`
- [[Destructuring Objects and Arrays]] — Default values in destructuring also only trigger on `undefined`
- [[Error Handling - try, catch, finally, and Custom Errors]] — Avoiding `TypeError: Cannot read properties of undefined`
