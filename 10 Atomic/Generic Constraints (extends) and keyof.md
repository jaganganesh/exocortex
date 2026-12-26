---
Date: "2026-12-26"
Tags:
  - typescript
  - generics
  - constraints
  - keyof
  - interview-essential
Linking Notes:
  - "[[TS 06 - Generics - From Basics to Mastery]]"
Reference:
  - "TypeScript Handbook — Generics"
---

## Idea

Use `<T extends Constraint>` to restrict `T` while preserving its exact specific type, and `K extends keyof T` for type-safe property lookups.

### Syntax & Clean Example

```ts
function getProperty<T, K extends keyof T>(obj: T, key: K): T[K] {
  return obj[key];
}

function findById<T extends { readonly id: string }>(
  items: readonly T[],
  id: string,
): T | undefined {
  return items.find((item) => item.id === id);
}
```

### Interview Quick-Check

> **Q:** What does `<T, K extends keyof T>(obj: T, key: K): T[K]` guarantee?
> **A:** `key` must exist on `obj` and the return type is the exact type of `obj[key]`.

## Related Ideas

- [[keyof, typeof, and Indexed Access Types]] — Deep dive into `keyof` and `T[K]`
- [[Object Utility Types - Partial, Required, Readonly, Pick, Omit, Record]] — How `Pick` works
