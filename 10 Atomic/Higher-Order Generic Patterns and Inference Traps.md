---
Date: "2026-12-26"
Tags:
  - typescript
  - generics
  - inference
  - advanced
Linking Notes:
  - "[[TS 06 - Generics - From Basics to Mastery]]"
Reference:
  - "TypeScript 5.4 Release Notes — NoInfer"
---

## Idea

`NoInfer<T>` (TS 5.4+) prevents fallback/default arguments from widening `T`, and currying enables partial type argument inference.

### Syntax & Clean Example

```ts
function createTheme<T extends string>(
  colors: readonly T[],
  defaultColor: NoInfer<T>,
): T {
  return defaultColor;
}
createTheme(["red", "blue"], "red"); // Valid; "purple" errors!
```

### Interview Quick-Check

> **Q:** What does `NoInfer<T>` do?
> **A:** Marks a parameter position as a consumer of `T` rather than an inference source, catching typos instead of widening `T`.

## Related Ideas

- [[Generic Functions, Interfaces, and Type Parameters]] — Core generic inference
