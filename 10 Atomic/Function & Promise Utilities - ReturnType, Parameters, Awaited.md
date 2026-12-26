---
Date: "2026-12-26"
Tags:
  - typescript
  - utilities
  - functions
  - promises
Linking Notes:
  - "[[TS 08 - Built-in Utility Types & Custom Utilities]]"
Reference:
  - "TypeScript Handbook — Utility Types"
---

## Idea

Extract parameter tuples, return types, and resolved Promise values directly from runtime functions with `Parameters<typeof fn>`, `ReturnType<typeof fn>`, and `Awaited<T>`.

### Syntax & Clean Example

```ts
async function fetchOrders(userId: string, limit = 20) {
  return [{ orderId: "o_1", userId, limit }];
}
type OrdersList = Awaited<ReturnType<typeof fetchOrders>>;
type FetchArgs = Parameters<typeof fetchOrders>;
```

### Interview Quick-Check

> **Q:** How do you extract the resolved value of `async function getUser()`?
> **A:** `type User = Awaited<ReturnType<typeof getUser>>;`

## Related Ideas

- [[The infer Keyword for Type Extraction]] — How `ReturnType` uses `infer`
