---
Date: "2026-12-26"
Tags:
  - typescript
  - tuples
  - functions
  - variadic
Linking Notes:
  - "[[TS 04 - Functions, Overloads & Callables]]"
Reference:
  - "TypeScript 4.0 Release Notes"
---

## Idea

Variadic Tuple Types (`[...T, ...U]`) preserve exact element positions across generic tuple concatenation and partial application.

### Syntax & Clean Example

```ts
function concatTuples<
  T extends readonly unknown[],
  U extends readonly unknown[],
>(first: T, second: U): [...T, ...U] {
  return [...first, ...second];
}

const combined = concatTuples([1, "a"] as const, [true] as const); // [1, "a", true]
```

### Interview Quick-Check

> **Q:** Why does `const args = [1, 2]; fn(...args)` fail when `fn` takes `(a: number, b: number)`?
> **A:** `args` is inferred as `number[]` (unknown length). Use `as const` or `[number, number]`.

## Related Ideas

- [[Primitive, Literal, Tuple, and Enum Types]] — Readonly tuples
