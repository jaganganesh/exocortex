---
Date: "2026-12-26"
Tags:
  - javascript
  - scope
  - closures
  - functions
Linking Notes:
  - "[[JS 03 - Functions, Scope & Closures]]"
Reference:
  - "You Don't Know JS Yet: Scope & Closures"
---

## Idea

**Lexical (static) scope** means a variable's accessibility is determined by **where functions and blocks are written in source code**, NOT where they are called at runtime.

When JS looks up a variable, it walks the **Scope Chain** from the innermost block outward to enclosing functions and finally the global scope. If not found anywhere, it throws a `ReferenceError`.

### Syntax & Clean Example

```js
const appName = "Exocortex"; // Global / module scope

function createLogger(prefix) {
  // Outer function scope
  const formattedPrefix = `[${appName}:${prefix}]`;

  return function log(message) {
    // Inner function scope
    // Lookup order: log() -> createLogger() -> module/global
    console.log(`${formattedPrefix} ${message}`);
  };
}

const authLog = createLogger("AUTH");
authLog("User signed in"); // "[Exocortex:AUTH] User signed in"
```

### Under the Hood / How It Works

- **Lexical Environment:** Every execution context has a Lexical Environment consisting of an **Environment Record** (local variables) and a pointer to its **Outer Lexical Environment**.
- **Shadowing:** Declaring a variable with the same name in an inner scope hides the outer variable inside that inner block without modifying the outer variable.

### Common Pitfalls & Interview Traps

- **Confusing Lexical Scope with `this`:** Regular variables are **lexically scoped** (fixed at write time). `this` (in non-arrow functions) is **dynamically bound** (determined at call time).
- **Accidental shadowing:** Naming an inner callback parameter the same as an outer variable makes code harder to read and can hide bugs.

### Interview Quick-Check

> **Q:** If function `A` is defined in global scope and called inside function `B`, can `A` access `B`'s local variables?
> **A:** No. Because JavaScript uses lexical scoping, `A`'s scope chain is determined where `A` was _defined_ (global scope), not where it was _called_.

## Related Ideas

- [[Closures - How They Work and Practical Uses]] — Closures are a direct consequence of lexical scoping
- [[Variables - let, const, and var]] — Block scope vs function scope
- [[Execution Context and the Call Stack]] — How Lexical Environments are created during execution
