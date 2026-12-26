---
Date: "2026-12-26"
Tags:
  - typescript
  - type-guards
  - narrowing
  - interview-essential
Linking Notes:
  - "[[TS 03 - Type Narrowing & Control Flow Analysis]]"
Reference:
  - "TypeScript Handbook — Narrowing"
---

## Idea

- **Type Predicate (`x is T`):** Returns `boolean`; narrows inside `if` and `.filter()`.
- **Assertion Function (`asserts x is T`):** Throws on failure; narrows `x` for all subsequent lines in scope.

### Syntax & Clean Example

```ts
interface User {
  id: string;
  name: string;
}

function isDefined<T>(value: T | null | undefined): value is T {
  return value !== null && value !== undefined;
}

const cleanIds: string[] = ["a", null, "b"].filter(isDefined);

function assertIsUser(value: unknown): asserts value is User {
  if (
    typeof value !== "object" ||
    value === null ||
    typeof (value as Record<string, unknown>).id !== "string" ||
    typeof (value as Record<string, unknown>).name !== "string"
  ) {
    throw new TypeError("Invalid User");
  }
}
```

### Interview Quick-Check

> **Q:** What is the difference between `x is User` and `asserts x is User`?
> **A:** `x is User` returns a boolean for conditionals/filters; `asserts x is User` throws on invalid input and narrows `x` for the rest of the enclosing scope.

## Related Ideas

- [[Type Guards - typeof, instanceof, and in]] — Built-in guards
- [[Runtime Validation at Boundaries (Zod and Type-Safe JSON)]] — Schema validation instead of manual guards
