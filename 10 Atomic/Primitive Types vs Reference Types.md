---
Date: "2026-12-26"
Tags:
  - javascript
  - types
  - memory
  - foundations
Linking Notes:
  - "[[JS 01 - Foundations, Types & Coercion]]"
Reference:
  - "MDN Web Docs — JavaScript Data Structures"
  - "JavaScript: The Definitive Guide"
---

## Idea

JavaScript has **7 primitive types** (immutable, copied by value) and **1 reference type: Object** (mutable, copied by reference — including Arrays, Functions, Dates, Maps, Sets, and RegExps).

**The 7 Primitives:** `string`, `number`, `bigint`, `boolean`, `undefined`, `symbol`, `null`.

### Syntax & Clean Example

```js
// Primitives: copied by value (independent copies)
let scoreA = 10;
let scoreB = scoreA;
scoreB = 20;
console.log(scoreA, scoreB); // 10, 20

// Objects: copied by reference (both point to the same heap object)
const original = { theme: "dark" };
const alias = original;
alias.theme = "light";
console.log(original.theme); // "light"

// Safe non-mutating copy for flat objects
const copy = { ...original, theme: "solarized" };
console.log(original.theme, copy.theme); // "light", "solarized"
```

### Under the Hood / How It Works

- **Primitives are immutable:** String methods like `"hi".toUpperCase()` never modify `"hi"` — they allocate and return a new string `"HI"`.
- **Auto-boxing:** Calling a method on a primitive (like `"abc".length`) temporarily wraps it in its object wrapper (`String`) under the hood, reads the property, and discards the wrapper.
- **`typeof` quirks:** `typeof null === "object"` is a historic 1995 spec bug kept for backward compatibility. `typeof function() {} === "function"` is a convenient subtype of object.

### Common Pitfalls & Interview Traps

- **Checking for `null`:** Never rely on `typeof x === "object"` alone — always check `x !== null && typeof x === "object"`.
- **Checking for arrays:** `typeof []` returns `"object"`. Always use `Array.isArray(value)`.
- **Pass-by-value of references:** In JS, function arguments are always passed by value. For objects, that value is the _reference_ — mutating `obj.prop` affects the caller, but reassigning `obj = {}` inside the function does not.

### Interview Quick-Check

> **Q:** Why does `typeof null` return `"object"`, and how do you safely check for a plain object?
> **A:** It's a legacy bug from the original JS implementation where type tag `0` represented objects and `null` was the NULL pointer (`0x00`). Check `val !== null && typeof val === "object" && !Array.isArray(val)` (or `Object.getPrototypeOf(val) === Object.prototype` for strict plain objects).

## Related Ideas

- [[Shallow Copy vs Deep Copy (structuredClone)]] — How to clone reference types safely without shared mutation
- [[Variables - let, const, and var]] — How `const` interacts differently with primitives vs references
- [[Equality - Strict (===) vs Loose (==) vs Object.is]] — Why `{}` !== `{}` even with identical contents
- [[Garbage Collection and Common Memory Leaks]] — How heap objects are reclaimed when references disappear
