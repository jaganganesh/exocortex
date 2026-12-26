---
Date: "2026-12-26"
Tags:
  - javascript
  - proxy
  - reflect
  - metaprogramming
Linking Notes:
  - "[[JS 07 - Modern ES6+ Syntax & Modules]]"
Reference:
  - "MDN Web Docs — Proxy & Reflect"
---

## Idea

A **`Proxy`** wraps any target object and intercepts fundamental operations (**traps**) like property reads (`get`), writes (`set`), `in` checks (`has`), and function calls (`apply`). **`Reflect`** provides the matching default forwarding methods so your traps behave cleanly with prototypes and getters.

### Syntax & Clean Example

```js
// Reactive / Validated object wrapper (the same core mechanism powering Vue 3 reactivity!)
function createValidatedObject(target, validators) {
  return new Proxy(target, {
    set(obj, prop, value, receiver) {
      const validate = validators[prop];
      if (validate && !validate(value)) {
        throw new TypeError(`Invalid value for "${String(prop)}": ${value}`);
      }
      // Always forward via Reflect to preserve proper `this` receiver & return boolean!
      return Reflect.set(obj, prop, value, receiver);
    },
    get(obj, prop, receiver) {
      if (!(prop in obj) && typeof prop === "string") {
        console.warn(`Accessed missing property: "${prop}"`);
      }
      return Reflect.get(obj, prop, receiver);
    },
  });
}

const profile = createValidatedObject(
  { age: 25 },
  { age: (v) => typeof v === "number" && v >= 0 && v <= 150 },
);

profile.age = 30; // Valid
// profile.age = -5; // Throws TypeError!
```

### Under the Hood / How It Works

- **Why pair `Proxy` with `Reflect`?** Every Proxy trap has an exact 1-to-1 `Reflect` method with the exact same arguments. Forwarding `Reflect.get(target, prop, receiver)` ensures inherited getters bind `this` to the `proxy` (`receiver`) instead of the raw `target`.
- **Revocable Proxies (`Proxy.revocable(target, handler)`):** Lets you revoke access to a sensitive object later (all future operations throw `TypeError`).

### Common Pitfalls & Interview Traps

- **Returning falsy from a `set` trap:** In Strict Mode, returning `false` (or forgetting to `return true` / `Reflect.set(...)`) throws a `TypeError`!
- **Performance overhead:** Proxies add indirection on every access — avoid wrapping tight inner-loop numeric arrays or performance-critical hot structures.

### Interview Quick-Check

> **Q:** Why should you use `Reflect.set(target, prop, value, receiver)` instead of `target[prop] = value` inside a Proxy `set` trap?
> **A:** `Reflect.set` returns the exact boolean expected by the `set` trap AND passes `receiver` properly so inherited setters see the proxy as `this` instead of bypassing it.

## Related Ideas

- [[Getters, Setters, and Object Static Methods]] — Getters handle single known properties; Proxies intercept dynamic/unknown properties
- [[Objects, Property Descriptors, and Immutability]] — Proxy invariants must respect non-configurable/non-writable properties
