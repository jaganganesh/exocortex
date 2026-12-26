---
Date: "2026-12-26"
Tags:
  - typescript
  - utilities
  - objects
  - interview-essential
Linking Notes:
  - "[[TS 08 - Built-in Utility Types & Custom Utilities]]"
Reference:
  - "TypeScript Handbook — Utility Types"
---

## Idea

Derive DTOs, patches, and lookup tables from a single source of truth using `Partial`, `Required`, `Readonly`, `Pick`, `Omit`, and `Record`.

### Syntax & Clean Example

```ts
interface User {
  readonly id: string;
  name: string;
  email: string;
  passwordHash: string;
}
type PublicUser = Omit<User, "passwordHash">;
type UserPatch = Partial<Pick<User, "name" | "email">>;
type StrictOmit<T, K extends keyof T> = Omit<T, K>;
```

### Interview Quick-Check

> **Q:** Why doesn't `Omit<User, "typoKey">` error?
> **A:** Built-in `Omit` constrains `K extends keyof any`, not `keyof T`. Use `StrictOmit<T, K extends keyof T>` for strict checks.

## Related Ideas

- [[Type Challenges - Implementing Pick, Omit, ReturnType, and DeepReadonly]] — Implementing standard utilities
