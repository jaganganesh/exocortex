---
Date: "2026-12-26"
Tags:
  - typescript
  - react
  - dom
  - frontend
Linking Notes:
  - "[[TS 10 - Patterns, Performance & Interview Challenges]]"
Reference:
  - "React TypeScript Cheatsheet"
---

## Idea

Use `document.querySelector<HTMLInputElement>(...)`, prefer `event.currentTarget` over `event.target`, and write plain typed React function components instead of `React.FC`.

### Syntax & Clean Example

```ts
async function apiGet<T>(
  endpoint: `/${string}`,
  validate: (raw: unknown) => T,
): Promise<T> {
  const res = await fetch(endpoint);
  if (!res.ok) throw new Error(`HTTP ${res.status}`);
  return validate((await res.json()) as unknown);
}
```

### Interview Quick-Check

> **Q:** Why prefer `event.currentTarget` over `event.target` in event handlers?
> **A:** `currentTarget` is always the element the listener is attached to, while `target` can be any nested child (`EventTarget`).

## Related Ideas

- [[Runtime Validation at Boundaries (Zod and Type-Safe JSON)]] — Passing validators into typed API clients
