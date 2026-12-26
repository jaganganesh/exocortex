---
Date: "2026-12-26"
Tags:
  - typescript
  - type-challenges
  - interviews
  - type-level
Linking Notes:
  - "[[TS 10 - Patterns, Performance & Interview Challenges]]"
Reference:
  - "type-challenges (GitHub)"
---

## Idea

Canonical interview utility implementations + compile-time `Expect<Equal<A, B>>` type assertions.

### Syntax & Clean Example

```ts
type MyPick<T, K extends keyof T> = { [P in K]: T[P] };
type MyExclude<T, U> = T extends U ? never : T;
type MyOmit<T, K extends keyof T> = {
  [P in keyof T as P extends K ? never : P]: T[P];
};
type MyReturnType<T extends (...args: any[]) => unknown> = T extends (
  ...args: any[]
) => infer R
  ? R
  : never;
type MyAwaited<T> = T extends PromiseLike<infer U> ? MyAwaited<U> : T;
```

### Interview Quick-Check

> **Q:** How do you unit-test custom TypeScript utility types?
> **A:** Use `Expect<Equal<Actual, Expected>>` compile-time assertions (or Vitest `expectTypeOf`) checked by `tsc --noEmit`.

## Related Ideas

- [[Mapped Types, Modifiers, and Key Remapping (as)]] — Powers `MyPick` and `MyOmit`
- [[The infer Keyword for Type Extraction]] — Powers `MyReturnType` and `MyAwaited`
