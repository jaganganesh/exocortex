---
Date: "2026-12-26"
Tags:
  - typescript
  - interface
  - type-alias
  - interview-essential
Linking Notes:
  - "[[TS 02 - Objects, Interfaces & Type Aliases]]"
Reference:
  - "TypeScript Handbook"
  - "Effective TypeScript — Item 13"
---

## Idea

| Capability                                         |          `interface`           |      `type`      |
| :------------------------------------------------- | :----------------------------: | :--------------: |
| **Object shapes & functions**                      |              Yes               |       Yes        |
| **Primitives, Unions, Tuples, Mapped/Conditional** |             **No**             |     **Yes**      |
| **Declaration Merging**                            |            **Yes**             |      **No**      |
| **Implicit Index Signature**                       |             **No**             |     **Yes**      |
| **Inheritance**                                    | `extends` (faster tsc caching) | `&` intersection |

### Syntax & Clean Example

```ts
interface User {
  readonly id: string;
  name: string;
}

interface AdminUser extends User {
  permissions: readonly string[];
}

type AuthState =
  { status: "anonymous" } | { status: "authenticated"; user: User };
```

### Interview Quick-Check

> **Q:** What happens when two types with a conflicting property (`id: string` vs `id: number`) are combined via `interface extends` vs `&`?
> **A:** `interface extends` errors immediately; `&` compiles silently and types `id` as `never`.

## Related Ideas

- [[Declaration Merging and Module Augmentation]] — When interface merging is useful
- [[Union and Intersection Types]] — How `&` works on objects
