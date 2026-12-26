---
Date: "2026-12-26"
Tags:
  - javascript
  - equality
  - operators
  - foundations
Linking Notes:
  - "[[JS 01 - Foundations, Types & Coercion]]"
Reference:
  - "MDN Web Docs — Equality Comparisons and Sameness"
  - "ECMAScript Specification"
---

## Idea

JavaScript has three main equality algorithms. Always default to **`===` (strict equality)** in everyday code; use **`Object.is()`** when `NaN` or `-0` matters; avoid **`==`** except for the intentional `x == null` idiom.

| Comparison            |    `==` (Loose)    | `===` (Strict) | `Object.is()` |
| :-------------------- | :----------------: | :------------: | :-----------: |
| `5` vs `"5"`          |  `true` (coerces)  |    `false`     |    `false`    |
| `null` vs `undefined` |       `true`       |    `false`     |    `false`    |
| `NaN` vs `NaN`        |      `false`       |    `false`     |  **`true`**   |
| `+0` vs `-0`          |       `true`       |     `true`     |  **`false`**  |
| `{}` vs `{}`          | `false` (diff ref) |    `false`     |    `false`    |

### Syntax & Clean Example

```js
// 1. Default to strict equality (===)
const statusCode = 200;
if (statusCode === 200) {
  console.log("OK");
}

// 2. The ONLY widely accepted use of == (checks both null and undefined)
function isNullish(value) {
  return value == null; // true ONLY for null or undefined
}

// 3. Use Object.is() for exact value identity (used by React state checks)
console.log(Object.is(NaN, NaN)); // true
console.log(Object.is(+0, -0)); // false
```

### Under the Hood / How It Works

- **`===` (IsStrictlyEqual):** Returns `false` immediately if types differ — zero coercion.
- **`==` (IsLooselyEqual):** If types match, behaves like `===`. If types differ, it prefers converting booleans and strings to **numbers** (`false == ""` -> `0 == 0` -> `true`).
- **`SameValueZero`:** Used internally by `Array.prototype.includes()`, `Map`, and `Set`. Like `Object.is()`, it treats `NaN` as equal to `NaN`, but treats `+0` and `-0` as equal.

### Common Pitfalls & Interview Traps

- **`[] == ![]` is `true`:** `![]` is `false` (arrays are truthy), then `[] == false` -> `"" == 0` -> `0 == 0` -> `true`.
- **Comparing objects:** `{ a: 1 } === { a: 1 }` is `false` because objects compare by memory reference, not structure.

### Interview Quick-Check

> **Q:** How does `Object.is(a, b)` differ from `a === b`?
> **A:** Only in two edge cases: `Object.is(NaN, NaN)` is `true` (whereas `NaN === NaN` is `false`), and `Object.is(+0, -0)` is `false` (whereas `+0 === -0` is `true`).

## Related Ideas

- [[Type Coercion and Truthy vs Falsy]] — Explains the coercion rules behind `==`
- [[Numbers, NaN, Floating Point Precision, and BigInt]] — Why `NaN !== NaN` and how `Number.isNaN` works
- [[Coding Challenge - Deep Clone and Deep Equality]] — How to compare objects by value instead of reference
