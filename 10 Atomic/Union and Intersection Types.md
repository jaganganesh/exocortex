---
Date: "2026-12-26"
Tags:
  - typescript
  - unions
  - intersections
  - types
Linking Notes:
  - "[[TS 02 - Objects, Interfaces & Type Aliases]]"
Reference:
  - "TypeScript Handbook — Everyday Types"
---

## Idea

- **Union (`A | B`):** Either `A` or `B`; narrow before accessing variant-specific fields.
- **Intersection (`A & B`):** Must satisfy BOTH `A` and `B` simultaneously (possesses all properties from both).

### Syntax & Clean Example

```ts
type ID = string | number;

type Timestamped = { readonly createdAt: Date };
type Identifiable = { readonly id: string };
type AuditRecord = Identifiable & Timestamped & { action: string };
```

### Interview Quick-Check

> **Q:** Why does `{ a: number } & { b: string }` have BOTH `a` and `b` even though `&` is called an intersection?
> **A:** Types are sets of values; the intersection of "objects with `a`" and "objects with `b`" is the stricter set of objects possessing both `a` and `b`.

## Related Ideas

- [[Discriminated Unions and Exhaustiveness Checking]] — Tagged union patterns
- [[Type Guards - typeof, instanceof, and in]] — Narrowing union types
