---
Date: "2026-12-26"
Tags:
  - typescript
  - zod
  - validation
  - security
Linking Notes:
  - "[[TS 09 - Modules, Declaration Files & Ecosystem]]"
Reference:
  - "Zod Documentation"
  - "Effective TypeScript"
---

## Idea

Validate all external boundaries (API JSON, env vars, forms, `localStorage`) at runtime with Zod so your runtime validator and static TS type stay synced as one source of truth.

### Syntax & Clean Example

```ts
function safeJsonParse(raw: string): unknown {
  try {
    return JSON.parse(raw) as unknown;
  } catch {
    return null;
  }
}
```

### Interview Quick-Check

> **Q:** Why is `(await res.json()) as User` unsafe?
> **A:** `as User` performs zero runtime validation — if the API payload changes, it crashes silently later instead of failing loudly at the boundary.

## Related Ideas

- [[Custom Type Predicates (is) and Assertion Functions (asserts)]] — Manual runtime guards
