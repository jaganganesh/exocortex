---
Date: "2026-12-26"
Tags:
  - javascript
  - destructuring
  - es6
  - syntax
Linking Notes:
  - "[[JS 07 - Modern ES6+ Syntax & Modules]]"
Reference:
  - "MDN Web Docs — Destructuring Assignment"
---

## Idea

**Destructuring** unpacks values from arrays (by **position**) or properties from objects (by **key name**) into distinct variables in one clean, readable expression — supporting **renaming**, **default values**, and **nested extraction**.

### Syntax & Clean Example

```js
const response = {
  status: 200,
  data: {
    user: { id: 7, name: "Dev" },
    roles: ["admin", "editor", "viewer"],
  },
};

// Object destructuring: rename (status -> statusCode), nested, and default value
const {
  status: statusCode,
  data: {
    user: { name: userName, title = "Member" },
    roles: [primaryRole, ...otherRoles],
  },
} = response;

console.log(statusCode, userName, title, primaryRole, otherRoles);
// 200, "Dev", "Member", "admin", ["editor", "viewer"]

// Clean variable swap without a temp variable
let a = 1;
let b = 2;
[a, b] = [b, a]; // a = 2, b = 1
```

### Under the Hood / How It Works

- **Array destructuring works on ANY iterable** (Strings, Sets, Maps, Generators), not just arrays.
- **Defaults only activate on `undefined`:** Just like default function parameters, `const { port = 3000 } = { port: null }` gives `port === null`, NOT `3000`.

### Common Pitfalls & Interview Traps

- **Destructuring `null` or `undefined` throws a `TypeError`:** Guard nested optional objects with `= {}` (e.g., `const { host = "localhost" } = config.db ?? {};`).
- **Over-nesting hurts readability:** If destructuring goes more than 2 levels deep, split it into two clear lines.

### Interview Quick-Check

> **Q:** What happens in `const { a = 10 } = { a: null }`?
> **A:** `a` is `null`. Destructuring default values only trigger when the property is strictly `undefined` (or missing).

## Related Ideas

- [[Spread and Rest Operators (...)]] — Using `...rest` inside destructuring
- [[IIFE, Default Parameters, and Rest Arguments]] — Destructuring function options objects with `= {}`
- [[Short-Circuiting, Nullish Coalescing, and Optional Chaining]] — Handling `null` vs `undefined`
