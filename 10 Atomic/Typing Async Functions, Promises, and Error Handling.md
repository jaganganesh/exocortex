---
Date: "2026-12-26"
Tags:
  - typescript
  - async
  - promises
  - errors
Linking Notes:
  - "[[TS 04 - Functions, Overloads & Callables]]"
Reference:
  - "TypeScript Handbook — Async Functions"
---

## Idea

Every `async` function returns `Promise<T>`, and under `strict: true`, `catch (err)` types `err` as **`unknown`**.

### Syntax & Clean Example

```ts
function getErrorMessage(err: unknown): string {
  if (err instanceof Error) return err.message;
  if (typeof err === "string") return err;
  return "Unknown error";
}
```

### Interview Quick-Check

> **Q:** Why does `strict: true` type `catch (err)` as `unknown` instead of `Error`?
> **A:** JavaScript allows throwing any value, not just `Error` instances, so `err` must be narrowed safely.

## Related Ideas

- [[Result Pattern and Type-Safe Error Handling]] — Making expected errors explicit in return types
- [[Function & Promise Utilities - ReturnType, Parameters, Awaited]] — Unwrapping Promises with `Awaited<T>`
