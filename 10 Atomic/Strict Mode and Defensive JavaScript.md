---
Date: "2026-12-26"
Tags:
  - javascript
  - strict-mode
  - best-practices
  - control-flow
Linking Notes:
  - "[[JS 02 - Control Flow, Operators & Error Handling]]"
Reference:
  - "MDN Web Docs — Strict Mode"
  - "You Don't Know JS Yet"
---

## Idea

**Strict Mode** (`"use strict";`) opts into a safer, cleaner variant of JavaScript that turns silent failures into explicit errors and enables engine optimizations. **ES Modules (`import`/`export`) and ES6 `class` bodies are automatically in strict mode** — you never need to write `"use strict"` inside them.

### Syntax & Clean Example

```js
"use strict";

// 1. Prevents accidental global variables
function calculateTotal(price) {
  const total = price * 1.1; // Forgetting const/let throws ReferenceError instead of creating window.total
  return total;
}

// 2. Fails loudly when mutating frozen/read-only properties
const config = Object.freeze({ version: 1 });
// config.version = 2; // Throws TypeError in strict mode (fails silently in sloppy mode!)

// 3. Keeps standalone function `this` as undefined (not window/globalThis)
function showThis() {
  return this;
}
console.log(showThis()); // undefined
```

### Under the Hood / How It Works

Key changes enforced by Strict Mode:

1. Assigning to an undeclared variable throws a `ReferenceError`.
2. Writing to read-only, non-writable, or non-extensible properties throws a `TypeError`.
3. Duplicate parameter names (`function f(a, a) {}`) throw a `SyntaxError`.
4. `this` in plain function calls is `undefined` instead of auto-boxing to `globalThis`.
5. Disallows legacy footguns like `with`, octal literals (`010`), and deleting plain variables.

### Common Pitfalls & Interview Traps

- **Sloppy-mode `this` leak:** In non-strict mode, forgetting `new` on a constructor function silently attaches properties to `window`! Strict mode crashes immediately with `TypeError: Cannot set properties of undefined`.

### Interview Quick-Check

> **Q:** Do you need `"use strict";` at the top of an ES Module file?
> **A:** No. All ES Modules and all code inside ES6 `class` declarations run in strict mode automatically.

## Related Ideas

- [[The this Keyword - All 4 Binding Rules]] — How strict mode changes default `this` binding to `undefined`
- [[ES Modules (ESM) vs CommonJS (CJS)]] — ESM enables strict mode by default
- [[Objects, Property Descriptors, and Immutability]] — Why `Object.freeze` only throws in strict mode
