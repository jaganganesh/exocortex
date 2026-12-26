---
Date: "2026-12-26"
Tags:
  - typescript
  - mapped-types
  - type-level
  - interview-essential
Linking Notes:
  - "[[TS 07 - Type Manipulation & Type-Level Programming]]"
Reference:
  - "TypeScript Handbook — Mapped Types"
---

## Idea

Mapped types loop over keys (`[K in keyof T]`), add/remove `readonly` and `?` with `+`/`-`, and rename or filter keys with `as` remapping.

### Syntax & Clean Example

```ts
type MutableRequired<T> = { -readonly [K in keyof T]-?: T[K] };

type Getters<T> = {
  [K in keyof T as `get${Capitalize<string & K>}`]: () => T[K];
};

type PickByValue<T, V> = {
  [K in keyof T as T[K] extends V ? K : never]: T[K];
};
```

### Interview Quick-Check

> **Q:** How do you strip `readonly` from all properties of `T`?
> **A:** `type Mutable<T> = { -readonly [K in keyof T]: T[K] };`

## Related Ideas

- [[Template Literal Types and Intrinsic String Manipulation]] — Transforming key names in `as` clauses
