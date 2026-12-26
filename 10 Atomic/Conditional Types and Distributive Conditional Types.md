---
Date: "2026-12-26"
Tags:
  - typescript
  - conditional-types
  - type-level
  - interview-essential
Linking Notes:
  - "[[TS 07 - Type Manipulation & Type-Level Programming]]"
Reference:
  - "TypeScript Handbook — Conditional Types"
---

## Idea

A conditional type (`T extends U ? X : Y`) **distributes** over union members when `T` is a naked generic parameter. Wrap in `[T] extends [U]` to disable distribution.

### Syntax & Clean Example

```ts
type OnlyStrings<T> = T extends string ? T : never;
type IsNever<T> = [T] extends [never] ? true : false;
```

### Interview Quick-Check

> **Q:** Why does `type IsNever<T> = T extends never ? true : false` return `never` for `IsNever<never>`?
> **A:** Distributing over the empty union `never` executes zero branches and returns `never`. Wrap in `[T] extends [never]`.

## Related Ideas

- [[The infer Keyword for Type Extraction]] — Extracting inner types inside conditionals
- [[Union Utility Types - Exclude, Extract, and NonNullable]] — Built-in distributive conditional utilities
