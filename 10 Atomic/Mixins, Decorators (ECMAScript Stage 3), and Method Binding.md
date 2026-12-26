---
Date: "2026-12-26"
Tags:
  - typescript
  - classes
  - decorators
  - mixins
Linking Notes:
  - "[[TS 05 - Classes, OOP & Access Control]]"
Reference:
  - "TypeScript 5.0 Release Notes"
---

## Idea

TS 5.0+ supports standard ECMAScript Stage 3 Decorators (without `experimentalDecorators`) and typed class mixins.

### Syntax & Clean Example

```ts
type GConstructor<T = object> = new (...args: any[]) => T;

function withTimestamp<TBase extends GConstructor>(Base: TBase) {
  return class Timestamped extends Base {
    readonly createdAt = new Date();
  };
}
```

### Interview Quick-Check

> **Q:** Why do TypeScript mixins require `new (...args: any[]) => T`?
> **A:** TS requires a single `any[]` rest parameter on mixin base constructors so arbitrary subclass constructor signatures can be forwarded.

## Related Ideas

- [[Function Type Expressions, Call Signatures, and Construct Signatures]] — Construct signatures
