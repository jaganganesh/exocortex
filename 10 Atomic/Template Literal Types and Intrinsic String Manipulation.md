---
Date: "2026-12-26"
Tags:
  - typescript
  - template-literals
  - type-level
Linking Notes:
  - "[[TS 07 - Type Manipulation & Type-Level Programming]]"
Reference:
  - "TypeScript Handbook — Template Literal Types"
---

## Idea

Combine unions and parse structured string formats at compile time using backtick types + `Uppercase`, `Lowercase`, `Capitalize`, `Uncapitalize`.

### Syntax & Clean Example

```ts
type Corner = `${"top" | "bottom"}-${"left" | "right"}`;
type ExtractParams<P extends string> =
  P extends `${string}:${infer Param}/${infer Rest}`
    ? Param | ExtractParams<Rest>
    : P extends `${string}:${infer Param}`
      ? Param
      : never;
```

### Interview Quick-Check

> **Q:** What does `` `on${Capitalize<"click" | "focus">}` `` evaluate to?
> **A:** `"onClick" | "onFocus"`.

## Related Ideas

- [[Mapped Types, Modifiers, and Key Remapping (as)]] — Key remapping with template literals
