---
Date: "2026-12-26"
Tags:
  - typescript
  - recursive-types
  - type-level
  - advanced
Linking Notes:
  - "[[TS 07 - Type Manipulation & Type-Level Programming]]"
Reference:
  - "TypeScript Handbook"
---

## Idea

Recursive types model JSON trees, ASTs, and deep utilities. Always include base cases for primitives, functions, and built-in objects (`Date`, `RegExp`) to avoid TS2589 excessive depth errors.

### Syntax & Clean Example

```ts
type JsonPrimitive = string | number | boolean | null;
type JsonValue = JsonPrimitive | { [key: string]: JsonValue } | JsonValue[];
type TrimLeft<S extends string> = S extends ` ${infer Rest}`
  ? TrimLeft<Rest>
  : S;
```

### Interview Quick-Check

> **Q:** Why must `DeepReadonly<T>` exclude functions before recursing into `object`?
> **A:** Functions extend `object` in TS; recursing into them strips their call signatures.

## Related Ideas

- [[Building Custom Deep Utility Types (DeepPartial, DeepReadonly)]] — Safe recursive deep utilities
