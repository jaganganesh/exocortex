---
Date: "2026-12-26"
Tags:
  - typescript
  - keyof
  - typeof
  - indexed-access
  - type-level
Linking Notes:
  - "[[TS 07 - Type Manipulation & Type-Level Programming]]"
Reference:
  - "TypeScript Handbook — Type Manipulation"
---

## Idea

Derive types from runtime values as a single source of truth using `typeof`, `keyof`, and `T[K]` (including `Arr[number]`).

### Syntax & Clean Example

```ts
const STATUSES = ["draft", "published", "archived"] as const;
type Status = (typeof STATUSES)[number]; // "draft" | "published" | "archived"
```

### Interview Quick-Check

> **Q:** How do you derive `"sm" | "md" | "lg"` from `const sizes = ["sm", "md", "lg"] as const`?
> **A:** `type Size = (typeof sizes)[number];`

## Related Ideas

- [[Mapped Types, Modifiers, and Key Remapping (as)]] — Iterating over `keyof T`
