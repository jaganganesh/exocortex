---
Date: "2026-12-26"
Tags:
  - typescript
  - generics
  - interview-essential
Linking Notes:
  - "[[TS 06 - Generics - From Basics to Mastery]]"
Reference:
  - "TypeScript Handbook — Generics"
  - "Total TypeScript"
---

## Idea

Generics are type-level variables linking inputs to outputs without `any`. **Rule of Two:** only introduce `<T>` if it appears in at least two places in a signature.

### Syntax & Clean Example

```ts
function firstElement<T>(items: readonly T[]): T | undefined {
  return items[0];
}

interface ApiResponse<TData, TMeta = Record<string, unknown>> {
  readonly data: TData;
  readonly meta?: TMeta;
}
```

### Interview Quick-Check

> **Q:** What is the "Rule of Two" for generics?
> **A:** A type parameter `<T>` is only justified if it connects at least two positions (e.g., parameter -> return type). Otherwise use `unknown` or a concrete type.

## Related Ideas

- [[Generic Constraints (extends) and keyof]] — Restricting `<T>` cleanly
- [[Default Generic Parameters and Const Type Parameters]] — Defaults & `<const T>`
