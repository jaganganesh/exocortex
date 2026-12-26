---
Date: "2026-12-26"
Tags:
  - javascript
  - execution-context
  - call-stack
  - internals
Linking Notes:
  - "[[JS 06 - Execution Model, Event Loop & Async JS]]"
Reference:
  - "You Don't Know JS Yet"
  - "MDN Web Docs — Call Stack"
---

## Idea

JavaScript is **single-threaded** with a single **Call Stack** (Last-In, First-Out). Every time a script starts or a function is invoked, the engine pushes a new **Execution Context** onto the Call Stack and pops it when the function returns.

Each Execution Context runs in **two phases**:

1. **Creation Phase:** Creates the Lexical Environment, registers function declarations, initializes `var` to `undefined`, marks `let`/`const` as TDZ, and binds `this`.
2. **Execution Phase:** Runs code line-by-line, assigns values, and invokes nested functions.

### Syntax & Clean Example

```js
function multiply(a, b) {
  return a * b; // 3. Pushed -> returns 25 -> popped
}

function square(n) {
  return multiply(n, n); // 2. Pushed -> calls multiply
}

function printSquare(n) {
  const result = square(n); // 1. Pushed -> calls square
  console.log(result); // 4. Logs 25 -> popped
}

printSquare(5); // Global Execution Context at bottom of stack
```

### Under the Hood / How It Works

- **Stack Overflow:** Unbounded recursion keeps pushing frames until the engine hits its call stack limit (~10,000 frames in V8), throwing `RangeError: Maximum call stack size exceeded`.
- **Blocking the main thread:** Because JS only executes one Call Stack frame at a time, a heavy synchronous loop freezes UI rendering, clicks, and timers until the stack clears.

### Common Pitfalls & Interview Traps

- **Recursive algorithms on deep inputs (>5,000 levels):** Convert to an **iterative loop with an explicit array stack** to avoid stack overflow in JS (most JS engines do not implement Proper Tail Calls).

### Interview Quick-Check

> **Q:** What causes `RangeError: Maximum call stack size exceeded`, and how do you fix it on deeply nested data?
> **A:** Infinite recursion or recursion deeper than the engine's call stack limit. Fix by ensuring a reachable base case, or rewriting deep recursion iteratively using an explicit stack/queue array.

## Related Ideas

- [[The Event Loop - Call Stack, Microtasks, and Macrotasks]] — How async tasks wait for the Call Stack to empty
- [[Hoisting and the Temporal Dead Zone (TDZ)]] — What happens during the Creation Phase
- [[Lexical Scope and the Scope Chain]] — How Lexical Environments link across Execution Contexts
