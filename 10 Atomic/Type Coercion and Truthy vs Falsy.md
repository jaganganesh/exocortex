---
Date: "2026-12-26"
Tags:
  - javascript
  - coercion
  - types
  - foundations
Linking Notes:
  - "[[JS 01 - Foundations, Types & Coercion]]"
Reference:
  - "You Don't Know JS Yet: Types & Grammar"
  - "MDN Web Docs — Type Coercion"
---

## Idea

**Type coercion** is converting a value from one type to another. **Explicit coercion** (`Number(x)`, `String(x)`, `Boolean(x)`) is clear and predictable; **implicit coercion** (`"5" - 1`, `if (val)`) happens automatically during operations and is a frequent source of bugs.

**The Complete List of Falsy Values (only 8 in all of JS):**
`false`, `0`, `-0`, `0n`, `""` (empty string), `null`, `undefined`, `NaN`.
_(Note: `document.all` is a legacy browser-only falsy quirk.)_
**Everything else is truthy** — including `"0"`, `"false"`, `[]`, `{}`, and `function() {}`.

### Syntax & Clean Example

```js
// Prefer explicit, readable conversions
const rawInput = "42";
const count = Number(rawInput); // 42 (not NaN)

// Guard against 0 being treated as missing!
function formatDiscount(discount) {
  // BAD: if (!discount) treats 0 as missing
  // GOOD: check specifically for null/undefined
  if (discount === null || discount === undefined) {
    return "No discount";
  }
  return `${discount}% off`;
}

console.log(formatDiscount(0)); // "0% off"
console.log(formatDiscount(null)); // "No discount"
```

### Under the Hood / How It Works

- **`+` operator is overloaded:** If _either_ operand is a string (after `ToPrimitive`), `+` performs **string concatenation** (`"5" + 1 === "51"`). Every other math operator (`-`, `*`, `/`) converts both operands to numbers (`"5" - 1 === 4`).
- **Object-to-primitive conversion (`ToPrimitive`):** JS checks `[Symbol.toPrimitive]()`, then `valueOf()`, then `toString()`. That's why `[1, 2] + [3, 4]` becomes `"1,23,4"`.

### Common Pitfalls & Interview Traps

- **`Boolean("false")` is `true`** because any non-empty string is truthy.
- **`[]` and `{}` are truthy**, so `if ([])` runs! Check `arr.length > 0` instead.
- **`Number("")` is `0` and `Number(null)` is `0`**, whereas `Number(undefined)` is `NaN`.

### Interview Quick-Check

> **Q:** What does `[] + []` and `Boolean("0")` evaluate to?
> **A:** `[] + []` evaluates to `""` (both arrays coerce via `toString()` to `""`, then concatenate). `Boolean("0")` is `true` because `"0"` is a non-empty string.

## Related Ideas

- [[Equality - Strict (===) vs Loose (==) vs Object.is]] — Loose equality `==` triggers complex implicit coercion rules
- [[Short-Circuiting, Nullish Coalescing, and Optional Chaining]] — Why `??` solves the falsy `0`/`` bug of `||`
- [[Numbers, NaN, Floating Point Precision, and BigInt]] — Handles `NaN` from failed numeric coercions
- [[Symbols and Well-Known Symbols]] — Customizing coercion via `Symbol.toPrimitive`
