---
Date: "2026-12-26"
Tags:
  - typescript
  - classes
  - private
  - interview-essential
Linking Notes:
  - "[[TS 05 - Classes, OOP & Access Control]]"
Reference:
  - "TypeScript Handbook"
  - "MDN Web Docs"
---

## Idea

TypeScript `private` is **compile-time only** (visible in `Object.keys()` and emitted JS). Native `#field` is enforced at **both compile time AND runtime**.

### Syntax & Clean Example

```ts
class TokenStore {
  #apiKey: string;
  constructor(apiKey: string) {
    this.#apiKey = apiKey;
  }
  getHeader(): string {
    return `Bearer ${this.#apiKey}`;
  }
}
```

### Interview Quick-Check

> **Q:** Can external JS read a TypeScript `private` field at runtime?
> **A:** Yes — `private` is erased during compilation. Use `#field` for true runtime encapsulation.

## Related Ideas

- [[Classes, Access Modifiers, and Parameter Properties]] — Overview of modifiers
