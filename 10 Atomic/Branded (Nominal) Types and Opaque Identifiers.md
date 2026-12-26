---
Date: "2026-12-26"
Tags:
  - typescript
  - branded-types
  - nominal-typing
  - domain-modeling
Linking Notes:
  - "[[TS 08 - Built-in Utility Types & Custom Utilities]]"
Reference:
  - "Effective TypeScript — Item 37"
---

## Idea

Attach a zero-runtime-cost phantom `unique symbol` brand so `UserId` and `OrderId` can never be accidentally swapped.

### Syntax & Clean Example

```ts
declare const brand: unique symbol;
type Brand<T, TBrand extends string> = T & { readonly [brand]: TBrand };

type UserId = Brand<string, "UserId">;
type OrderId = Brand<string, "OrderId">;
```

### Interview Quick-Check

> **Q:** Do Branded Types add runtime overhead?
> **A:** Zero — the phantom symbol brand exists only at compile time; at runtime the value is a plain string or number.

## Related Ideas

- [[Why TypeScript and Structural Typing]] — Why structural typing allows mixing plain aliases
