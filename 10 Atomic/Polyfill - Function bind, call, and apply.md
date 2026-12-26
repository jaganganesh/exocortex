---
Date: "2026-12-26"
Tags:
  - javascript
  - polyfills
  - this
  - interview-essential
Linking Notes:
  - "[[JS 10 - Technical Interview Patterns & Polyfills]]"
Reference:
  - "ECMAScript Function.prototype Specification"
  - "You Don't Know JS Yet"
---

## Idea

Implementing `call`, `apply`, and `bind` from scratch proves mastery of `this` binding, `Symbol` collision safety, partial application, and the `new` operator edge case.

### Syntax & Clean Example

```js
// 1. myCall — attaches function temporarily via a unique Symbol (never overwrites existing keys!)
function myCall(fn, context, ...args) {
  if (typeof fn !== "function") throw new TypeError("Expected a function");
  const target = context == null ? globalThis : Object(context);
  const tempKey = Symbol("myCall");
  target[tempKey] = fn;
  try {
    return target[tempKey](...args);
  } finally {
    delete target[tempKey];
  }
}

// 2. myApply — validates array-like args and delegates to myCall
function myApply(fn, context, argsArray = []) {
  if (
    argsArray !== undefined &&
    (argsArray === null ||
      (typeof argsArray !== "object" && typeof argsArray !== "function"))
  ) {
    throw new TypeError("CreateListFromArrayLike called on non-object");
  }
  return myCall(fn, context, ...Array.from(argsArray ?? []));
}

// 3. myBind — supports partial arguments AND works correctly if called with `new`!
function myBind(fn, context, ...boundArgs) {
  if (typeof fn !== "function") throw new TypeError("Expected a function");

  function bound(...callArgs) {
    // If invoked with `new bound()`, ignore `context` and use the newly created `this`!
    const isConstructed = this instanceof bound;
    return fn.apply(isConstructed ? this : context, [
      ...boundArgs,
      ...callArgs,
    ]);
  }

  // Preserve prototype chain for `new bound()` instances
  if (fn.prototype) {
    bound.prototype = Object.create(fn.prototype);
  }
  return bound;
}
```

### Under the Hood / How It Works

- **Why `Object(context)`?** If someone calls `fn.call(42)` with a primitive, boxing it via `Object(42)` lets us temporarily attach the `Symbol` key safely without crashing.
- **Why `try / finally`?** Guarantees `delete target[tempKey]` always runs even if `fn` throws an error — leaving zero garbage properties behind.

### Interview Quick-Check

> **Q:** Why use `Symbol()` instead of a string key like `target.__fn__ = fn` in a `call` polyfill?
> **A:** A unique `Symbol()` can never collide with or accidentally overwrite an existing property on `target`, and stays hidden from `Object.keys()`.

## Related Ideas

- [[Explicit Binding - call, apply, and bind]] — Usage and rules of built-in `call`/`apply`/`bind`
- [[The this Keyword - All 4 Binding Rules]] — Why `new` overrides `bind`
- [[Symbols and Well-Known Symbols]] — Collision-free temporary keys
