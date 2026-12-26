---
Date: "2026-12-26"
Tags:
  - typescript
  - foundations
  - type-system
Linking Notes:
  - "[[TS 01 - Foundations, Compiler & Setup]]"
Reference:
  - "TypeScript Handbook"
  - "Effective TypeScript — Item 1 & 4"
---

## Idea

TypeScript is a **statically typed superset of JavaScript** that compiles to plain JS. All type annotations are **completely erased at runtime** — zero runtime overhead, while catching typos, `null`/`undefined` crashes, and contract mismatches before execution.

Unlike Java or C# (**nominal typing**), TypeScript uses **Structural Typing**: compatibility is decided purely by an object's **shape** (properties and methods).

### Syntax & Clean Example

```ts
interface Point2D {
  x: number;
  y: number;
}

function distanceFromOrigin(p: Point2D): number {
  return Math.hypot(p.x, p.y);
}

// Extra property `z` is structurally compatible with Point2D
const point3D = { x: 3, y: 4, z: 10 };
console.log(distanceFromOrigin(point3D)); // 5
```

### Under the Hood / How It Works

- **Sets-of-values mental model:** `never` = empty set, `"ok"` = singleton set, `string` = all strings, `unknown` = universal set.
- **Type Erasure:** Interfaces vanish at compile time, so `x instanceof MyInterface` is impossible — use runtime type guards instead.

### Common Pitfalls & Interview Traps

- `Object.keys(p)` returns `string[]`, NOT `(keyof Point2D)[]`, because structural typing permits extra runtime properties.
- TypeScript does NOT validate external API JSON at runtime; validate at boundaries with Zod.

### Interview Quick-Check

> **Q:** What is the difference between structural typing (TypeScript) and nominal typing (Java/C#)?
> **A:** Nominal typing checks compatibility by explicit type name/inheritance. Structural typing checks compatibility by shape — if type `B` has at least all required properties of `A` with compatible types, `B` is assignable to `A`.

## Related Ideas

- [[Excess Property Checking and Structural Compatibility]] — When TS rejects extra properties on fresh object literals
- [[Branded (Nominal) Types and Opaque Identifiers]] — Simulating nominal typing in TypeScript
- [[Runtime Validation at Boundaries (Zod and Type-Safe JSON)]] — Protecting runtime boundaries
