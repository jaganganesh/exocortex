---
Date: "2026-12-26"
Tags:
  - typescript
  - functions
  - signatures
Linking Notes:
  - "[[TS 04 - Functions, Overloads & Callables]]"
Reference:
  - "TypeScript Handbook — More on Functions"
---

## Idea

Type callbacks with function expressions, callable objects with call signatures, and class constructors with `new (...) => T`. Never use capital `Function`.

### Syntax & Clean Example

```ts
type Comparator<T> = (a: T, b: T) => number;

interface TaggedLogger {
  (message: string): void;
  readonly prefix: string;
}

type Constructor<T> = new (...args: unknown[]) => T;
```

### Interview Quick-Check

> **Q:** Why is `cb: Function` a code smell in TypeScript?
> **A:** `Function` acts like `(...args: any[]) => any`, bypassing all parameter and return checks.

## Related Ideas

- [[Function Overloads vs Union Parameters]] — Multiple input/output combinations
- [[Contextual Typing, this Parameters, and void Return Semantics]] — Callback typing rules
