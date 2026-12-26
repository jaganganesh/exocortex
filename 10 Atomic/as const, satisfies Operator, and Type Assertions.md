---
Date: "2026-12-26"
Tags:
  - typescript
  - satisfies
  - as-const
  - assertions
Linking Notes:
  - "[[TS 02 - Objects, Interfaces & Type Aliases]]"
Reference:
  - "TypeScript 4.9 Release Notes — satisfies"
  - "Total TypeScript"
---

## Idea

- **`as const`:** Produces the narrowest deeply `readonly` literal type at compile time; it does not freeze the runtime value.
- **`satisfies Type` (TS 4.9+):** Validates conformance to `Type` while **preserving the exact inferred literal type**.
- **`as Type`:** Unchecked compiler override (avoid whenever possible).

### Syntax & Clean Example

```ts
type ColorValue = string | readonly [r: number, g: number, b: number];

const palette = {
  red: [255, 0, 0],
  green: "#00ff00",
  blue: [0, 0, 255],
} as const satisfies Record<string, ColorValue>;

const upperGreen = palette.green.toUpperCase(); // Valid without narrowing!
const redChannel = palette.red[0]; // Literal 255!
```

### Interview Quick-Check

> **Q:** What problem does `satisfies` solve that a `: Type` annotation does not?
> **A:** `: Type` widens the variable to `Type`, losing specific literal/union knowledge. `satisfies Type` validates the contract while keeping the exact narrow inferred type.

## Related Ideas

- [[Primitive, Literal, Tuple, and Enum Types]] — Using `as const` to replace enums
- [[Excess Property Checking and Structural Compatibility]] — Keeping excess property checks active
