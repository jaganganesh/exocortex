---
Date: "2026-12-26"
Tags:
  - javascript
  - hoisting
  - tdz
  - scope
Linking Notes:
  - "[[JS 03 - Functions, Scope & Closures]]"
Reference:
  - "You Don't Know JS Yet: Scope & Closures"
  - "MDN Web Docs — Hoisting"
---

## Idea

**Hoisting** is the engine's creation-phase behavior of registering declarations in their scope _before_ executing code line by line.

- **Function declarations** are hoisted with both name AND body (callable before their line).
- **`var`** is hoisted and initialized to `undefined`.
- **`let`, `const`, and `class`** ARE hoisted into their block scope, but remain **uninitialized** until execution reaches their declaration line. The period from block entry until initialization is the **Temporal Dead Zone (TDZ)** — accessing them there throws a `ReferenceError`.

### Syntax & Clean Example

```js
// 1. Function declaration works before its definition
console.log(add(2, 3)); // 5
function add(a, b) {
  return a + b;
}

// 2. TDZ demonstration: `let` IS hoisted (shadows outer x), but uninitialized
const x = "outer";
{
  // console.log(x); // ReferenceError: Cannot access 'x' before initialization!
  const x = "inner";
  console.log(x); // "inner"
}
```

### Under the Hood / How It Works

During the **Creation Phase** of an Execution Context, the JS engine scans the scope and allocates bindings in the Environment Record:

1. Function declarations -> bound to the function object immediately.
2. `var` declarations -> bound and initialized to `undefined`.
3. `let`/`const`/`class` -> bound as `<uninitialized>` (TDZ).

### Common Pitfalls & Interview Traps

- **Myth:** "`let` and `const` are not hoisted." **False!** If they weren't hoisted, the `console.log(x)` in the block above would print `"outer"` instead of throwing a `ReferenceError`.
- **Function expressions are NOT callable early:** `const fn = () => {}` follows `const` TDZ rules; `var fn = function() {}` is `undefined`, so calling `fn()` early throws `TypeError: fn is not a function`.

### Interview Quick-Check

> **Q:** What error is thrown when you access a `let` variable in its TDZ, and why?
> **A:** `ReferenceError: Cannot access '...' before initialization`. The binding exists in the scope from the start of the block, but JS forbids reading it before its initializer runs.

## Related Ideas

- [[Variables - let, const, and var]] — Comparison of declaration behaviors
- [[Execution Context and the Call Stack]] — The Creation Phase vs Execution Phase
- [[Function Declarations vs Expressions vs Arrow Functions]] — Hoisting differences across function types
