---
Date: "2026-12-26"
Tags:
  - javascript
  - objects
  - immutability
Linking Notes:
  - "[[JS 04 - Objects, Prototypes & Classes]]"
Reference:
  - "MDN Web Docs — Object.defineProperty & Object.freeze"
  - "JavaScript: The Definitive Guide"
---

## Idea

Every property on a JavaScript object has hidden metadata called a **Property Descriptor** with 4 attributes: `value`, `writable` (can value change?), `enumerable` (appears in `Object.keys`/`for...in`?), and `configurable` (can it be deleted or reconfigured?).

**Three levels of Object Immutability:**

1. **`Object.preventExtensions(obj)`:** Cannot add new properties.
2. **`Object.seal(obj)`:** Cannot add or delete properties (sets `configurable: false`), but existing writable values can still change.
3. **`Object.freeze(obj)`:** Cannot add, delete, OR modify properties (`writable: false, configurable: false`). **Shallow only!**

### Syntax & Clean Example

```js
const config = { apiUrl: "https://api.example.com", nested: { timeout: 3000 } };

// Inspect property descriptor
console.log(Object.getOwnPropertyDescriptor(config, "apiUrl"));
// { value: "https://api.example.com", writable: true, enumerable: true, configurable: true }

// Define a hidden, read-only internal property
Object.defineProperty(config, "version", {
  value: "1.0.0",
  writable: false,
  enumerable: false,
  configurable: false,
});

// Recursive deep freeze helper
function deepFreeze(obj) {
  if (obj === null || typeof obj !== "object") return obj;
  Object.freeze(obj);
  for (const key of Reflect.ownKeys(obj)) {
    const val = obj[key];
    if (val !== null && typeof val === "object" && !Object.isFrozen(val)) {
      deepFreeze(val);
    }
  }
  return obj;
}

deepFreeze(config);
```

### Under the Hood / How It Works

- **`Object.defineProperty` defaults to `false`:** If you omit `writable`, `enumerable`, or `configurable` when calling `Object.defineProperty()`, they default to `false` (unlike normal `obj.a = 1`, where all three default to `true`).
- **`Object.hasOwn(obj, key)` (ES2022):** Safe, modern replacement for `obj.hasOwnProperty(key)` that works even on null-prototype objects (`Object.create(null)`).

### Common Pitfalls & Interview Traps

- **`Object.freeze()` is shallow:** Freezing `config` above does NOT prevent `config.nested.timeout = 9999` unless you recursively freeze nested objects.
- **Sloppy mode silent failure:** Mutating a frozen object only throws a `TypeError` in Strict Mode.

### Interview Quick-Check

> **Q:** What is the difference between `Object.seal()` and `Object.freeze()`?
> **A:** Both prevent adding or removing properties. `Object.seal()` still allows modifying values of existing writable properties, while `Object.freeze()` makes them read-only as well (both are shallow).

## Related Ideas

- [[Variables - let, const, and var]] — `const` locks the binding; `Object.freeze` locks the object's properties
- [[Shallow Copy vs Deep Copy (structuredClone)]] — Creating immutable updates via cloning
- [[Getters, Setters, and Object Static Methods]] — Accessor descriptors (`get`/`set`) vs data descriptors
