---
Date: "2026-12-26"
Tags:
  - javascript
  - objects
  - cloning
  - memory
Linking Notes:
  - "[[JS 04 - Objects, Prototypes & Classes]]"
Reference:
  - "MDN Web Docs — structuredClone()"
---

## Idea

A **shallow copy** (`{ ...obj }`, `Object.assign({}, obj)`, `[...arr]`) duplicates only the top-level properties — any nested objects or arrays still share the **same memory reference** with the original. A **deep copy** recursively duplicates every nested level so mutations never leak back.

### Syntax & Clean Example

```js
const state = {
  user: "Nila",
  preferences: { theme: "dark", tags: ["js", "web"] },
  createdAt: new Date("2026-01-01"),
};

// 1. Shallow copy — nested `preferences` is STILL shared!
const shallow = { ...state };
shallow.preferences.theme = "light";
console.log(state.preferences.theme); // "light" (mutated original!)

// 2. Modern Deep Copy — built-in structuredClone() (ES2022 / Web Standard)
const deep = structuredClone(state);
deep.preferences.tags.push("node");
console.log(state.preferences.tags); // ["js", "web"] (untouched!)
console.log(deep.createdAt instanceof Date); // true (preserves Date, Map, Set, RegExp, circular refs)
```

### Under the Hood / How It Works

- **`structuredClone()` advantages over `JSON.parse(JSON.stringify(obj))`:**
  - Preserves `Date`, `Map`, `Set`, `RegExp`, `ArrayBuffer`, `BigInt`, and `undefined`.
  - Handles **circular references** without crashing.
- **`structuredClone()` limitations:** Throws a `DataCloneError` if the object contains **functions**, DOM nodes, or symbols; also strips class prototypes (turning class instances into plain objects).

### Common Pitfalls & Interview Traps

- **`JSON.parse(JSON.stringify(obj))` traps:** Silently drops `undefined`, functions, and `Symbol` keys; turns `Date` into an ISO string; turns `NaN`/`Infinity` into `null`; crashes on circular references and `BigInt`.

### Interview Quick-Check

> **Q:** Why is `structuredClone()` preferred over `JSON.parse(JSON.stringify(obj))`, and when does `structuredClone()` fail?
> **A:** `structuredClone()` preserves types like `Date`, `Map`, `Set`, `RegExp`, and handles circular references. It fails (throws `DataCloneError`) on non-cloneable values like functions or DOM elements, and does not preserve custom class prototypes.

## Related Ideas

- [[Primitive Types vs Reference Types]] — Why nested objects share references in shallow copies
- [[Coding Challenge - Deep Clone and Deep Equality]] — Writing a custom recursive deep clone handling circular refs
- [[JSON Serialization, Revivers, and Pitfalls]] — Understanding what `JSON.stringify` drops or mutates
