---
Date: "2026-12-26"
Tags:
  - typescript
  - utilities
  - recursive-types
  - advanced
Linking Notes:
  - "[[TS 08 - Built-in Utility Types & Custom Utilities]]"
Reference:
  - "Total TypeScript"
---

## Idea

Safe recursive deep utilities + `Prettify<T>` for clean IDE tooltips.

### Syntax & Clean Example

```ts
type Builtin = Date | RegExp | ((...args: any[]) => unknown);

type DeepReadonly<T> = T extends Builtin
  ? T
  : T extends ReadonlyMap<infer K, infer V>
    ? ReadonlyMap<DeepReadonly<K>, DeepReadonly<V>>
    : T extends ReadonlySet<infer U>
      ? ReadonlySet<DeepReadonly<U>>
      : T extends readonly (infer U)[]
        ? readonly DeepReadonly<U>[]
        : T extends object
          ? { readonly [K in keyof T]: DeepReadonly<T[K]> }
          : T;

type Prettify<T> = { [K in keyof T]: T[K] } & {};
```

### Interview Quick-Check

> **Q:** What does `Prettify<T>` do?
> **A:** Forces TypeScript/VS Code hover tooltips to flatten complex intersections into a readable object shape.

## Related Ideas

- [[Recursive Types and Type-Level Depth Limits]] — Base cases for recursive types
