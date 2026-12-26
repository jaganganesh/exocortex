---
Date: "2026-12-26"
Tags:
  - javascript
  - variables
  - foundations
Linking Notes:
  - "[[JS 01 - Foundations, Types & Coercion]]"
Reference:
  - "MDN Web Docs — Declarations"
  - "You Don't Know JS Yet: Scope & Closures"
---

## Idea

JavaScript provides three variable declarations, but in modern code you should default to **`const`**, use **`let`** only when reassignment is needed, and avoid **`var`**.

| Feature                     | `const`      | `let`        | `var` (Legacy)         |
| :-------------------------- | :----------- | :----------- | :--------------------- |
| **Scope**                   | Block (`{}`) | Block (`{}`) | Function (or Global)   |
| **Reassignable**            | No           | Yes          | Yes                    |
| **Redeclare in same scope** | No           | No           | Yes (bug-prone)        |
| **Hoisted & Initialized?**  | Hoisted, TDZ | Hoisted, TDZ | Hoisted as `undefined` |
| **Attaches to `window`?**   | No           | No           | Yes (in global script) |

### Syntax & Clean Example

```js
// Default to const for values that should not be reassigned
const MAX_RETRIES = 3;
const user = { name: "Asha", role: "engineer" };

// const prevents REASSIGNMENT, NOT mutation of object properties
user.role = "staff engineer"; // Valid

// Use let when the binding itself must change
let attempts = 0;
while (attempts < MAX_RETRIES) {
  attempts += 1;
}
```

### Under the Hood / How It Works

- **`const` locks the binding, not the value:** The variable identifier always points to the same memory reference. For primitives, that makes the value immutable; for objects/arrays, the contents can still mutate unless frozen with `Object.freeze()`.
- **Block scoping prevents loop leaks:** Every iteration of a `for (let i = 0; ...)` loop creates a fresh lexical binding for `i`, solving the classic async loop closure bug caused by `var`.

### Common Pitfalls & Interview Traps

- **Code smell:** Using `let` everywhere when variables are never reassigned hides intent and increases mutation bugs.
- **Legacy `var` in loops:** `for (var i = 0; i < 3; i++) setTimeout(() => console.log(i), 0)` logs `3, 3, 3` because all callbacks share one function-scoped `i`. Using `let` logs `0, 1, 2`.

### Interview Quick-Check

> **Q:** Can you mutate an array declared with `const`? Why?
> **A:** Yes. `const` prevents reassigning the variable identifier to a new reference, not mutating the object or array stored at that reference.

## Related Ideas

- [[Hoisting and the Temporal Dead Zone (TDZ)]] — Explains what happens when `let`/`const` are accessed before their declaration line
- [[Primitive Types vs Reference Types]] — Clarifies why `const` objects can still be mutated
- [[Objects, Property Descriptors, and Immutability]] — Shows how to make object properties truly read-only with `Object.freeze`
- [[Lexical Scope and the Scope Chain]] — Explains block scope vs function scope
