---
Date: "2026-12-26"
Tags:
  - typescript
  - objects
  - readonly
  - index-signatures
Linking Notes:
  - "[[TS 02 - Objects, Interfaces & Type Aliases]]"
Reference:
  - "TypeScript Handbook — Object Types"
---

## Idea

Encode mutability, optionality, and dynamic keys directly in object types.

### Syntax & Clean Example

```ts
interface ApiConfig {
  readonly baseUrl: string;
  timeoutMs?: number;
  readonly headers: readonly string[];
}

interface FeatureFlags {
  [flagName: string]: boolean | undefined;
}
```

### Interview Quick-Check

> **Q:** Why should you type array parameters as `readonly T[]` if your function only reads the array?
> **A:** Prevents accidental mutations inside the function and allows callers to pass both mutable `T[]` and `readonly T[]` (like `as const` arrays).

## Related Ideas

- [[Object Utility Types - Partial, Required, Readonly, Pick, Omit, Record]] — Applying `Readonly<T>` and `Record<K, V>`
- [[Building Custom Deep Utility Types (DeepPartial, DeepReadonly)]] — Nested immutability
