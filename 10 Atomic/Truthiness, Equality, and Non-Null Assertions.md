---
Date: "2026-12-26"
Tags:
  - typescript
  - narrowing
  - non-null-assertion
Linking Notes:
  - "[[TS 03 - Type Narrowing & Control Flow Analysis]]"
Reference:
  - "TypeScript Handbook — Narrowing"
---

## Idea

Use `!= null` to narrow out both `null` and `undefined` while preserving valid `0` and `""`. Avoid the postfix non-null assertion `!`, which emits zero runtime checks.

### Syntax & Clean Example

```ts
function printLength(text?: string | null): number {
  return text != null ? text.length : 0;
}

function compare(a: string | number, b: string | boolean): string {
  if (a === b) return a.toUpperCase() + b.toUpperCase();
  return "different";
}
```

### Interview Quick-Check

> **Q:** Why is `if (val != null)` often safer than `if (val)` for `number | null | undefined`?
> **A:** `val != null` preserves valid falsy values like `0`, whereas `if (val)` drops them.

## Related Ideas

- [[Control Flow Narrowing Pitfalls with Callbacks and Closures]] — Avoiding `!` inside callbacks
