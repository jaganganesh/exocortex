---
Date: "2026-12-26"
Tags:
  - javascript
  - algorithms
  - cloning
  - interview-essential
Linking Notes:
  - "[[JS 10 - Technical Interview Patterns & Polyfills]]"
Reference:
  - "Frontend Interview Handbook"
  - "MDN Web Docs"
---

## Idea

Writing `deepClone` and `deepEqual` tests recursion, type checking, `Date`/`RegExp`/`Map`/`Set` handling, and **circular reference protection using a `WeakMap`**.

### Syntax & Clean Example

```js
// 1. Deep Clone handling primitives, arrays, objects, Date, RegExp, Map, Set & circular refs
function deepClone(value, seen = new WeakMap()) {
  if (value === null || typeof value !== "object") return value;
  if (seen.has(value)) return seen.get(value); // Breaks infinite circular loops!

  if (value instanceof Date) {
    const copy = new Date(value.getTime());
    seen.set(value, copy);
    for (const key of Reflect.ownKeys(value)) {
      copy[key] = deepClone(value[key], seen);
    }
    return copy;
  }

  if (value instanceof RegExp) {
    const copy = new RegExp(value.source, value.flags);
    copy.lastIndex = value.lastIndex;
    seen.set(value, copy);
    for (const key of Reflect.ownKeys(value)) {
      copy[key] = deepClone(value[key], seen);
    }
    return copy;
  }

  if (value instanceof Map) {
    const copy = new Map();
    seen.set(value, copy);
    for (const [k, v] of value.entries()) {
      copy.set(deepClone(k, seen), deepClone(v, seen));
    }
    return copy;
  }

  if (value instanceof Set) {
    const copy = new Set();
    seen.set(value, copy);
    for (const v of value.values()) {
      copy.add(deepClone(v, seen));
    }
    return copy;
  }

  const copy = Array.isArray(value)
    ? []
    : Object.create(Object.getPrototypeOf(value));
  seen.set(value, copy); // Register BEFORE recursing into children!

  for (const key of Reflect.ownKeys(value)) {
    copy[key] = deepClone(value[key], seen);
  }
  return copy;
}

// 2. Deep Equality (handles NaN via Object.is, arrays vs objects, and nested structures)
function deepEqual(a, b) {
  if (Object.is(a, b)) return true;
  if (
    a === null ||
    b === null ||
    typeof a !== "object" ||
    typeof b !== "object"
  ) {
    return false;
  }
  if (Array.isArray(a) !== Array.isArray(b)) return false;

  const keysA = Object.keys(a);
  const keysB = Object.keys(b);
  if (keysA.length !== keysB.length) return false;

  return keysA.every(
    (key) => Object.hasOwn(b, key) && deepEqual(a[key], b[key]),
  );
}
```

### Under the Hood / How It Works

- **Critical order for circular refs:** Always call `seen.set(value, copy)` **before** recursing into `value`'s properties. If you set it after recursing, circular references still trigger a stack overflow.
- **`Object.hasOwn(b, key)` in `deepEqual`:** Distinguishes `{ a: undefined }` from `{}` (without `Object.hasOwn`, both return `undefined` on `b["a"]` and would falsely match if another key existed!).

### Interview Quick-Check

> **Q:** Why does `deepEqual` check `Array.isArray(a) !== Array.isArray(b)` before comparing keys?
> **A:** Because `[1, 2]` and `{ "0": 1, "1": 2 }` have the exact same `Object.keys()` (`["0", "1"]`) and values, yet an array is NOT equal to a plain object!

## Related Ideas

- [[Shallow Copy vs Deep Copy (structuredClone)]] — Built-in `structuredClone()` for everyday code
- [[WeakMap and WeakSet for Memory-Safe Metadata]] — Why `WeakMap` is ideal for cycle tracking
- [[Equality - Strict (===) vs Loose (==) vs Object.is]] — Why `Object.is` handles `NaN` in `deepEqual`
