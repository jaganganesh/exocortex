---
Date: "2026-12-26"
Tags:
  - typescript
  - utilities
  - unions
Linking Notes:
  - "[[TS 08 - Built-in Utility Types & Custom Utilities]]"
Reference:
  - "TypeScript Handbook — Utility Types"
---

## Idea

Filter union members cleanly with `Exclude<T, U>`, `Extract<T, U>`, and `NonNullable<T>`.

### Syntax & Clean Example

```ts
type AppEvent = { type: "click"; x: number } | { type: "resize"; w: number };
type ClickEvent = Extract<AppEvent, { type: "click" }>;
type DefiniteString = NonNullable<string | null | undefined>; // string
```

### Interview Quick-Check

> **Q:** When do you use `Exclude` vs `Omit`?
> **A:** `Exclude` removes members from a **union**; `Omit` removes keys from an **object type**.

## Related Ideas

- [[Conditional Types and Distributive Conditional Types]] — How `Exclude`/`Extract` work
