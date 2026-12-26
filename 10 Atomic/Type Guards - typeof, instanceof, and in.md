---
Date: "2026-12-26"
Tags:
  - typescript
  - narrowing
  - type-guards
Linking Notes:
  - "[[TS 03 - Type Narrowing & Control Flow Analysis]]"
Reference:
  - "TypeScript Handbook — Narrowing"
---

## Idea

Control Flow Analysis automatically refines unions using runtime JavaScript checks (`typeof`, `instanceof`, `in`, `Array.isArray`).

### Syntax & Clean Example

```ts
type ApiPayload = string | Date | { items: string[] } | { error: string };

function formatPayload(payload: ApiPayload): string {
  if (typeof payload === "string") return payload.trim();
  if (payload instanceof Date) return payload.toISOString();
  if ("error" in payload) return `Error: ${payload.error}`;
  return payload.items.join(", ");
}
```

### Interview Quick-Check

> **Q:** Why doesn't `if (typeof x === "object")` eliminate `null` in TypeScript?
> **A:** Because in JS `typeof null === "object"`. Always pair it with `x !== null`.

## Related Ideas

- [[Discriminated Unions and Exhaustiveness Checking]] — Cleanest multi-variant object narrowing
- [[Custom Type Predicates (is) and Assertion Functions (asserts)]] — Reusable domain type guards
