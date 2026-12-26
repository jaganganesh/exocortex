---
Date: "2026-12-26"
Tags:
  - typescript
  - generics
  - const-type-parameters
  - ts5
Linking Notes:
  - "[[TS 06 - Generics - From Basics to Mastery]]"
Reference:
  - "TypeScript 5.0 Release Notes"
---

## Idea

`<const T>` (TS 5.0+) automatically infers deeply `readonly` literal and tuple types from inline arguments without needing `as const` at every call site.

### Syntax & Clean Example

```ts
function defineRoutes<const TRoutes extends readonly string[]>(
  routes: TRoutes,
): TRoutes {
  return routes;
}

const routes = defineRoutes(["/home", "/about", "/pricing"]);
type AppRoute = (typeof routes)[number]; // "/home" | "/about" | "/pricing"
```

### Interview Quick-Check

> **Q:** What problem does `<const T>` solve?
> **A:** It makes a generic function infer readonly literal/tuple types from inline arguments automatically.

## Related Ideas

- [[as const, satisfies Operator, and Type Assertions]] — Manual `as const` assertions
