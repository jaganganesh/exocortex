---
Date: "2026-12-26"
Tags:
  - typescript
  - classes
  - abstract
  - oop
Linking Notes:
  - "[[TS 05 - Classes, OOP & Access Control]]"
Reference:
  - "TypeScript Handbook — Classes"
---

## Idea

Use `interface` + `implements` for pure zero-runtime contracts, and `abstract class` when subclasses share concrete methods alongside required `abstract` members.

### Syntax & Clean Example

```ts
abstract class Shape {
  describe(): string {
    return `${this.name}: ${this.area().toFixed(2)}`;
  }
  abstract readonly name: string;
  abstract area(): number;
}

class Circle extends Shape {
  readonly name = "Circle";
  constructor(private readonly r: number) {
    super();
  }
  area(): number {
    return Math.PI * this.r ** 2;
  }
}
```

### Interview Quick-Check

> **Q:** Does `class Foo implements Bar` infer method parameter types from `Bar`?
> **A:** No — `implements` only verifies compatibility; you must still annotate parameters.

## Related Ideas

- [[type vs interface - When to Use Each]] — Defining contracts
