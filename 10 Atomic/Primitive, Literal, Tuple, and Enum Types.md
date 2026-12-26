---
Date: "2026-12-26"
Tags:
  - typescript
  - types
  - tuples
  - enums
  - foundations
Linking Notes:
  - "[[TS 01 - Foundations, Compiler & Setup]]"
Reference:
  - "TypeScript Handbook"
  - "Effective TypeScript — Item 53"
---

## Idea

TypeScript extends JS primitives with **Literal Types**, **Tuples** (fixed-length typed arrays), and **Enums**. In modern TS, prefer **`as const` objects + union types** over `enum`.

### Syntax & Clean Example

```ts
// 1. Literal Union Types
type HttpMethod = "GET" | "POST" | "PUT" | "DELETE";

// 2. Named Readonly Tuples
type Coordinate = readonly [lat: number, lng: number];
const chennai: Coordinate = [13.0827, 80.2707];

// 3. Modern alternative to `enum`: `as const` object + derived union
const OrderStatus = {
  Pending: "PENDING",
  Paid: "PAID",
  Shipped: "SHIPPED",
} as const;

type OrderStatus = (typeof OrderStatus)[keyof typeof OrderStatus];
```

### Common Pitfalls & Interview Traps

- `enum` emits extra runtime JS code (breaking `--erasableSyntaxOnly` in Node 22+ native TS).
- Never use boxed wrapper types `String`, `Number`, `Boolean`, or `Object` — always use lowercase `string`, `number`, `boolean`.

### Interview Quick-Check

> **Q:** Why do modern TypeScript teams prefer `as const` objects over `enum`?
> **A:** Zero custom runtime emit, compatible with native type-stripping, tree-shakeable, structurally typed, and derives clean string literal unions via `(typeof Obj)[keyof typeof Obj]`.

## Related Ideas

- [[as const, satisfies Operator, and Type Assertions]] — Deeply readonly literal types
- [[Rest Parameters, Tuple Spreading, and Variadic Tuple Types]] — Advanced tuple manipulation
