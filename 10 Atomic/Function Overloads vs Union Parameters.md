---
Date: "2026-12-26"
Tags:
  - typescript
  - functions
  - overloads
Linking Notes:
  - "[[TS 04 - Functions, Overloads & Callables]]"
Reference:
  - "TypeScript Handbook"
  - "Effective TypeScript — Item 50"
---

## Idea

Prefer unions or generics when return types match. Use overloads only when the return type strictly depends on input type.

### Syntax & Clean Example

```ts
function parseValue(input: string): string[];
function parseValue(input: number): number[];
function parseValue(input: string | number): string[] | number[] {
  return typeof input === "string" ? input.split(",") : [input];
}
```

### Interview Quick-Check

> **Q:** Can external callers invoke the implementation signature directly?
> **A:** No — only the overload signatures above the implementation are publicly callable.

## Related Ideas

- [[Conditional Types and Distributive Conditional Types]] — Alternative to brittle overloads
