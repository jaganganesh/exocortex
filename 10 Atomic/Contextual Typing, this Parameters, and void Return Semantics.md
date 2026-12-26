---
Date: "2026-12-26"
Tags:
  - typescript
  - functions
  - void
  - this
Linking Notes:
  - "[[TS 04 - Functions, Overloads & Callables]]"
Reference:
  - "TypeScript Handbook — More on Functions"
---

## Idea

- **Contextual typing:** Infers callback parameter types from surrounding signatures.
- **Fake `this` param:** `function fn(this: HTMLButtonElement)` types `this` and is erased at runtime.
- **`() => void` callbacks:** Allow returning non-void values (caller promises to ignore return value).

### Syntax & Clean Example

```ts
const target: number[] = [];
[1, 2, 3].forEach((n) => target.push(n)); // push returns number; valid for () => void!
```

### Interview Quick-Check

> **Q:** Why does `const fn: () => void = () => 123;` compile?
> **A:** Contextual `() => void` means "the caller ignores the return value," supporting idioms like `forEach(x => arr.push(x))`.

## Related Ideas

- [[Special Types - any, unknown, never, and void]] — `void` vs `undefined`
