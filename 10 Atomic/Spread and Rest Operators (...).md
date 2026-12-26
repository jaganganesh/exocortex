---
Date: "2026-12-26"
Tags:
  - javascript
  - spread
  - rest
  - es6
Linking Notes:
  - "[[JS 07 - Modern ES6+ Syntax & Modules]]"
Reference:
  - "MDN Web Docs — Spread Syntax & Rest Parameters"
---

## Idea

The `...` syntax does two opposite jobs depending on **where it appears**:

- **Spread (right-hand side / call arguments):** **Expands** an iterable or object into individual elements/properties.
- **Rest (left-hand side / parameter list / destructuring):** **Collects** remaining elements/properties into a new Array or Object.

### Syntax & Clean Example

```js
// 1. Immutable array updates with Spread
const base = [1, 2, 3];
const appended = [...base, 4]; // [1, 2, 3, 4]
const merged = [...base, ...[4, 5]]; // [1, 2, 3, 4, 5]

// 2. Immutable object updates (later keys overwrite earlier keys!)
const defaults = { theme: "light", fontSize: 14 };
const userPrefs = { theme: "dark" };
const finalConfig = { ...defaults, ...userPrefs }; // { theme: "dark", fontSize: 14 }

// 3. Omit a property cleanly without `delete` mutation using Rest!
const user = { id: 1, name: "Ria", passwordHash: "secret123" };
const { passwordHash, ...publicUser } = user;
console.log(publicUser); // { id: 1, name: "Ria" }
```

### Under the Hood / How It Works

- **Shallow copy only:** `{ ...obj }` and `[...arr]` only copy one level deep.
- **Object spread copies only own enumerable properties** (skipping inherited prototype properties and non-enumerable properties).

### Common Pitfalls & Interview Traps

- **Rest must always be LAST:** `const [...first, last] = arr` is a `SyntaxError`.
- **Spreading huge arrays into function calls (`Math.max(...millionItems)`):** Can throw `RangeError: Maximum call stack size exceeded` because arguments are pushed onto the call stack! Use a `for...of` loop for massive arrays.

### Interview Quick-Check

> **Q:** How do you remove a single key from an object without mutating the original object?
> **A:** Use object rest destructuring: `const { keyToRemove, ...cleanCopy } = originalObj;`.

## Related Ideas

- [[Destructuring Objects and Arrays]] — Pairing rest with destructuring
- [[Shallow Copy vs Deep Copy (structuredClone)]] — Remembering spread is strictly a shallow copy
- [[Pure Functions, Immutability, and Side Effects]] — Using spread for immutable state updates
