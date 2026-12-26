---
Date: "2026-12-26"
Tags:
  - typescript
  - generics
  - variance
  - advanced
  - interview-essential
Linking Notes:
  - "[[TS 06 - Generics - From Basics to Mastery]]"
Reference:
  - "TypeScript 4.7 Release Notes"
---

## Idea

| Variance          | Direction (`Dog extends Animal`)      | Position            | Annotation |
| :---------------- | :------------------------------------ | :------------------ | :--------: |
| **Covariant**     | `Producer<Dog>` -> `Producer<Animal>` | Output / Return     |  `out T`   |
| **Contravariant** | `Consumer<Animal>` -> `Consumer<Dog>` | Input / Parameter   |   `in T`   |
| **Invariant**     | Exact match only                      | Both input & output | `in out T` |

### Syntax & Clean Example

```ts
type Producer<out T> = () => T;
type Consumer<in T> = (value: T) => void;
interface StateBox<in out T> {
  get: () => T;
  set: (value: T) => void;
}
```

### Interview Quick-Check

> **Q:** Why are function parameters contravariant under `strictFunctionTypes`?
> **A:** A callback accepting any `Animal` safely handles a `Dog`, whereas a callback requiring `Dog`-only methods would crash if called with a `Cat`.

## Related Ideas

- [[TypeScript Compiler Performance and Project References]] — Speeding up complex generic checks with `in`/`out`
