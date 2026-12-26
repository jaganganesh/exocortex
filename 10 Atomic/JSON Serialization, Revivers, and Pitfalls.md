---
Date: "2026-12-26"
Tags:
  - javascript
  - json
  - serialization
  - web-apis
Linking Notes:
  - "[[JS 08 - Browser DOM, Events & Web APIs]]"
Reference:
  - "MDN Web Docs — JSON.stringify & JSON.parse"
---

## Idea

`JSON.stringify()` converts JS values to a JSON text string, and `JSON.parse()` parses valid JSON back into JS values. JSON only supports **6 types**: objects, arrays, strings, finite numbers, booleans, and `null`.

### Syntax & Clean Example

```js
const payload = {
  id: 101,
  createdAt: new Date("2026-12-26T12:00:00Z"),
  password: "secret",
  missing: undefined, // Dropped automatically in objects!
};

// 1. Replacer function: strip sensitive fields & pretty-print with 2-space indent
const json = JSON.stringify(
  payload,
  (key, value) => (key === "password" ? undefined : value),
  2,
);

// 2. Reviver function: restore ISO date strings back into real Date objects
const ISO_DATE_RE = /^\d{4}-\d{2}-\d{2}T\d{2}:\d{2}:\d{2}(\.\d+)?Z$/;
const parsed = JSON.parse(json, (key, value) => {
  if (typeof value === "string" && ISO_DATE_RE.test(value)) {
    return new Date(value);
  }
  return value;
});

console.log(parsed.createdAt instanceof Date); // true
```

### Under the Hood / How It Works

- **`toJSON()` hook:** If an object defines a `.toJSON()` method (like `Date.prototype.toJSON`), `JSON.stringify()` calls it automatically before serializing.
- **What `JSON.stringify()` silently alters or drops:**
  - `undefined`, functions, and `Symbol` keys in objects -> **omitted**.
  - `undefined` or functions inside arrays -> converted to **`null`**.
  - `NaN`, `Infinity`, `-Infinity` -> converted to **`null`**.
  - `Map` and `Set` -> serialized as empty `{}`!
  - `BigInt` or circular references -> throws **`TypeError`**.

### Common Pitfalls & Interview Traps

- **Always wrap `JSON.parse()` in `try/catch`** when parsing external input (API responses, `localStorage`, URL params) because malformed JSON throws a `SyntaxError`.

### Interview Quick-Check

> **Q:** What does `JSON.stringify({ a: undefined, b: NaN, c: [undefined] })` return?
> **A:** `'{"b":null,"c":[null]}'` — `undefined` object properties are dropped, `NaN` becomes `null`, and `undefined` inside arrays becomes `null`.

## Related Ideas

- [[Shallow Copy vs Deep Copy (structuredClone)]] — Why `JSON.parse(JSON.stringify())` is a leaky deep clone
- [[Browser Storage - localStorage, sessionStorage, and Cookies]] — Safe JSON wrappers for storage
- [[Numbers, NaN, Floating Point Precision, and BigInt]] — Handling `BigInt` and `NaN` in JSON
