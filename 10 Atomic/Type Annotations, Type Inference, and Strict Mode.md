---
Date: "2026-12-26"
Tags:
  - typescript
  - inference
  - foundations
Linking Notes:
  - "[[TS 01 - Foundations, Compiler & Setup]]"
Reference:
  - "Effective TypeScript — Item 19"
---

## Idea

Good TypeScript lets **Type Inference** handle obvious local variables while placing explicit annotations at **boundaries** (function parameters, exported return types, empty collections, and domain contracts).

### Syntax & Clean Example

```ts
// 1. Let TS infer local expressions
const appName = "Exocortex"; // literal "Exocortex"
let retries = 3; // widens to number

// 2. Always annotate function parameters
function calculateTotal(price: number, taxRate = 0.1): number {
  return Number((price * (1 + taxRate)).toFixed(2));
}

// 3. Always annotate empty collections
const activeUsers: string[] = [];
const scores = new Map<string, number>();
```

### Under the Hood / How It Works

- `const x = "dark"` infers literal `"dark"`, while `let y = "dark"` widens to `string`.
- Mutable object properties (`const obj = { status: "open" }`) widen to `string` unless marked `as const`.

### Interview Quick-Check

> **Q:** Why does `const status = "open"` infer `"open"`, while `const obj = { status: "open" }` infers `{ status: string }`?
> **A:** `const` locks the binding `obj`, not its mutable properties. Use `as const` or `satisfies` to preserve literal property types.

## Related Ideas

- [[as const, satisfies Operator, and Type Assertions]] — Controlling type widening
- [[Contextual Typing, this Parameters, and void Return Semantics]] — Automatic callback parameter inference
