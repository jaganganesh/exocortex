---
Date: "2026-12-26"
Tags:
  - typescript
  - classes
  - oop
Linking Notes:
  - "[[TS 05 - Classes, OOP & Access Control]]"
Reference:
  - "TypeScript Handbook — Classes"
---

## Idea

TypeScript adds `public`, `protected`, `private`, `readonly`, `override`, and constructor parameter properties to ES6 classes.

### Syntax & Clean Example

```ts
class BankAccount {
  constructor(
    public readonly accountId: string,
    protected balance: number,
  ) {}

  describe(): string {
    return `Account ${this.accountId}: $${this.balance}`;
  }
}

class SavingsAccount extends BankAccount {
  constructor(
    id: string,
    balance: number,
    private readonly rate: number,
  ) {
    super(id, balance);
  }
  override describe(): string {
    return `${super.describe()} (${this.rate * 100}% APY)`;
  }
}
```

### Interview Quick-Check

> **Q:** What bug does `override` prevent?
> **A:** If the parent renames or deletes the base method, `tsc` immediately flags the child's `override` method instead of leaving a dead method behind.

## Related Ideas

- [[TypeScript private vs JavaScript #Private Fields]] — Compile-time vs runtime privacy
- [[Abstract Classes, implements, and Structural Contracts]] — Contracts and shared base classes
