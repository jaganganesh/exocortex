---
Date: "2026-12-26"
Tags:
  - typescript
  - structural-typing
  - objects
Linking Notes:
  - "[[TS 02 - Objects, Interfaces & Type Aliases]]"
Reference:
  - "Effective TypeScript — Item 11"
---

## Idea

Passing a **fresh object literal** directly to a typed variable or parameter triggers **Excess Property Checking** to catch typos immediately, whereas intermediate variables use standard structural compatibility.

### Syntax & Clean Example

```ts
interface ButtonOptions {
  label: string;
  color?: string;
}

function renderButton(opts: ButtonOptions): void {
  console.log(opts.label, opts.color ?? "blue");
}

// Fresh literal catches typo `colr`:
// renderButton({ label: "Save", colr: "green" }); // Error!

// Intermediate variable uses structural typing:
const config = { label: "Save", colr: "green" };
renderButton(config); // Valid
```

### Interview Quick-Check

> **Q:** Why does `const opt: Opts = { a: 1, extra: 2 }` fail while assigning via an intermediate variable succeeds?
> **A:** Excess Property Checking only applies to fresh object literals assigned directly to a typed target.

## Related Ideas

- [[Why TypeScript and Structural Typing]] — Structural typing fundamentals
- [[as const, satisfies Operator, and Type Assertions]] — Preserving excess property checks with `satisfies`
