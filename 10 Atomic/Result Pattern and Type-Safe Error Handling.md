---
Date: "2026-12-26"
Tags:
  - typescript
  - patterns
  - errors
  - discriminated-unions
Linking Notes:
  - "[[TS 10 - Patterns, Performance & Interview Challenges]]"
Reference:
  - "Effective TypeScript"
---

## Idea

Return a discriminated `Result<T, E>` union for expected domain failures so the compiler forces callers to handle errors explicitly.

### Syntax & Clean Example

```ts
type Result<T, E> =
  | { readonly ok: true; readonly value: T }
  | { readonly ok: false; readonly error: E };

function parsePositiveInt(raw: string): Result<number, "INVALID"> {
  const n = Number(raw);
  return Number.isInteger(n) && n > 0
    ? { ok: true, value: n }
    : { ok: false, error: "INVALID" };
}
```

### Interview Quick-Check

> **Q:** When should you return `Result<T, E>` vs `throw`?
> **A:** Return `Result<T, E>` for expected, recoverable business errors; `throw` for unexpected programmer bugs or unrecoverable failures.

## Related Ideas

- [[Discriminated Unions and Exhaustiveness Checking]] — Core discriminated union pattern
