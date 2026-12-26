---
Date: "2026-12-26"
Tags:
  - javascript
  - numbers
  - bigint
  - foundations
Linking Notes:
  - "[[JS 01 - Foundations, Types & Coercion]]"
Reference:
  - "MDN Web Docs — Number & BigInt"
  - "IEEE 754 Standard"
---

## Idea

All standard JavaScript numbers are **64-bit IEEE 754 floating-point values** (no separate `int` or `float`). Safe exact integers range from `-(2^53 - 1)` to `2^53 - 1` (`Number.MAX_SAFE_INTEGER = 9007199254740991`). For larger exact integers, use **`BigInt`**.

### Syntax & Clean Example

```js
// 1. Floating-point precision trap: 0.1 + 0.2 === 0.30000000000000004
function almostEqual(a, b) {
  const tolerance = Number.EPSILON * Math.max(1, Math.abs(a), Math.abs(b));
  return Math.abs(a - b) <= tolerance;
}
console.log(almostEqual(0.1 + 0.2, 0.3)); // true

// 2. For money, ALWAYS compute in integer minor units (cents/paise)
const priceCents = 1999;
const taxCents = 160;
const totalDollars = (priceCents + taxCents) / 100; // 21.59

// 3. Always use Number.isNaN(), NOT global isNaN()
console.log(Number.isNaN(NaN)); // true
console.log(Number.isNaN("hello")); // false (global isNaN("hello") returns true!)

// 4. BigInt for arbitrary-precision integers (suffix n)
const hugeId = 9007199254740993n;
console.log(hugeId + 1n); // 9007199254740994n
```

### Under the Hood / How It Works

- **Binary fractions:** Just as `1/3` repeats forever in base 10 (`0.333...`), `0.1` and `0.2` repeat forever in base 2, causing tiny rounding errors.
- **`NaN` ("Not-a-Number"):** Has `typeof NaN === "number"` and is the only JS value not equal to itself (`NaN !== NaN`).
- **`BigInt` isolation:** You cannot mix `BigInt` and `Number` directly (`1n + 1` throws a `TypeError`), and `JSON.stringify(1n)` throws unless you provide a custom replacer.

### Common Pitfalls & Interview Traps

- **Global `isNaN()` coerces first:** `isNaN("abc")` coerces `"abc"` to `NaN` and returns `true`. Always use `Number.isNaN()` and `Number.isFinite()`.
- **`parseInt` radix:** Always pass radix `10`: `parseInt("08", 10)` (and beware `["1", "2", "3"].map(parseInt)` returning `[1, NaN, NaN]` because `map` passes `(value, index)` as `(string, radix)`!).

### Interview Quick-Check

> **Q:** Why does `["1", "2", "3"].map(parseInt)` return `[1, NaN, NaN]`?
> **A:** `Array.prototype.map` invokes the callback with `(element, index, array)`. `parseInt` takes `(string, radix)`, so it executes `parseInt("1", 0)` (`1`), `parseInt("2", 1)` (`NaN`, invalid radix 1), and `parseInt("3", 2)` (`NaN`, digit 3 invalid in base 2). Fix: `arr.map((s) => Number.parseInt(s, 10))`.

## Related Ideas

- [[Equality - Strict (===) vs Loose (==) vs Object.is]] — Why `NaN !== NaN` and how `Object.is` handles it
- [[Array Transformation - map, filter, and reduce]] — Understanding callback arguments passed by `map`
- [[JSON Serialization, Revivers, and Pitfalls]] — Handling `BigInt` and `NaN` during JSON serialization
