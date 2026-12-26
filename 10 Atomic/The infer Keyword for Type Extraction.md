---
Date: "2026-12-26"
Tags:
  - typescript
  - infer
  - conditional-types
  - type-level
  - interview-essential
Linking Notes:
  - "[[TS 07 - Type Manipulation & Type-Level Programming]]"
Reference:
  - "TypeScript Handbook — Conditional Types"
---

## Idea

`infer R` pattern-matches and extracts nested types inside a conditional type's `extends` clause.

### Syntax & Clean Example

```ts
type MyReturnType<T> = T extends (...args: any[]) => infer R ? R : never;
type ElementOf<T> = T extends readonly (infer Item)[] ? Item : T;
type Head<T extends readonly unknown[]> = T extends readonly [
  infer First,
  ...unknown[],
]
  ? First
  : never;
```

### Interview Quick-Check

> **Q:** Where is `infer` legally allowed in TypeScript?
> **A:** Only inside the `extends` clause of a conditional type, and referenced only in its true branch.

## Related Ideas

- [[Function & Promise Utilities - ReturnType, Parameters, Awaited]] — Built-in utilities powered by `infer`
