---
Date: "2026-12-26"
Tags:
  - javascript
  - strings
  - unicode
  - foundations
Linking Notes:
  - "[[JS 01 - Foundations, Types & Coercion]]"
Reference:
  - "MDN Web Docs — String"
  - "Eloquent JavaScript"
---

## Idea

JavaScript strings are **immutable sequences of UTF-16 code units**. Prefer **template literals** (`` `...` ``) for interpolation and multiline strings, and be aware of surrogate pairs when counting characters containing emojis.

### Syntax & Clean Example

```js
const user = "Kiran";
const items = 3;

// Template literal: cleaner than '+' concatenation
const summary = `${user} has ${items} item${items === 1 ? "" : "s"} in cart.`;

// Modern string methods (clearer than indexOf !== -1)
const filename = "report_2026.pdf";
const isPdf = filename.endsWith(".pdf");
const hasYear = filename.includes("2026");

// Unicode / Emoji length pitfall
const rocket = "🚀";
console.log(rocket.length); // 2 (UTF-16 code units!)
console.log([...rocket].length); // 1 (Unicode code points)

// For complex grapheme clusters (flags, skin tones), use Intl.Segmenter
const segmenter = new Intl.Segmenter("en", { granularity: "grapheme" });
const graphemeCount = [...segmenter.segment("👨‍👩‍👧‍👦")].length; // 1
```

### Under the Hood / How It Works

- **Immutability:** Every string operation returns a new string. Building a huge string in a loop is still fast in modern V8 (using rope/cons strings), though `Array.prototype.join()` is clean and explicit for collections.
- **Tagged template literals:** A function placed before a template literal (`tag\`Hello ${name}\``) receives `(stringsArray, ...values)`— powering libraries like`styled-components` and safe SQL/HTML sanitizers.

### Common Pitfalls & Interview Traps

- **`slice()` vs `substring()` vs `substr()`:** Always use **`slice(start, end)`** (supports negative indices cleanly). Never use deprecated `substr()`.
- **`replace()` vs `replaceAll()`:** `"a-b-c".replace("-", "_")` only replaces the _first_ match (`"a_b-c"`). Use `replaceAll("-", "_")` or regex `/g`.

### Interview Quick-Check

> **Q:** Why does `"😀".length` return `2` in JavaScript, and how do you safely reverse a string with emojis?
> **A:** JS strings use UTF-16; emojis above `U+FFFF` require a 2-unit surrogate pair. Splitting with `"".split("")` breaks surrogate pairs. Use `[...str].reverse().join("")` (or `Intl.Segmenter` for combined emojis).

## Related Ideas

- [[Primitive Types vs Reference Types]] — Strings are immutable primitives with auto-boxed methods
- [[Regular Expressions (RegExp) Essentials]] — Pattern matching and replacement on strings
- [[Iterators, Iterables, and Generators]] — Why `[...str]` iterates by Unicode code points instead of UTF-16 units
