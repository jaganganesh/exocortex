---
Date: "2026-12-26"
Tags:
  - javascript
  - symbols
  - es6
  - metaprogramming
Linking Notes:
  - "[[JS 07 - Modern ES6+ Syntax & Modules]]"
Reference:
  - "MDN Web Docs — Symbol"
---

## Idea

A **`Symbol`** is a primitive type that creates a **guaranteed unique identifier**, even when two symbols share the same description (`Symbol("id") !== Symbol("id")`). Symbols prevent property name collisions and let you hook into built-in JavaScript behaviors via **Well-Known Symbols**.

### Syntax & Clean Example

```js
// 1. Collision-free object property keys (hidden from Object.keys & JSON.stringify)
const INTERNAL_ID = Symbol("internalId");
const user = {
  name: "Meera",
  [INTERNAL_ID]: "usr_9942",
};

console.log(Object.keys(user)); // ["name"] (Symbol keys are skipped!)
console.log(user[INTERNAL_ID]); // "usr_9942"

// 2. Well-Known Symbol: customize how an object converts to a primitive
const money = {
  amount: 50,
  currency: "USD",
  [Symbol.toPrimitive](hint) {
    if (hint === "number") return this.amount;
    return `${this.amount} ${this.currency}`;
  },
};

console.log(+money); // 50
console.log(`${money}`); // "50 USD"
```

### Under the Hood / How It Works

- **Important Well-Known Symbols:**
  - `Symbol.iterator` — makes an object work with `for...of` and `...spread`.
  - `Symbol.asyncIterator` — makes an object work with `for await...of`.
  - `Symbol.toPrimitive` — controls numeric/string coercion.
  - `Symbol.toStringTag` — customizes `Object.prototype.toString.call(obj)`.
- **Global Symbol Registry (`Symbol.for("key")`):** Unlike `Symbol("key")`, `Symbol.for("key")` returns the _same_ shared symbol across realms/iframes.

### Common Pitfalls & Interview Traps

- **Symbols are NOT truly private:** `Object.getOwnPropertySymbols(obj)` and `Reflect.ownKeys(obj)` can still inspect them. Use `#privateFields` or closures for true privacy.
- **Never use `new Symbol()`** — throws a `TypeError`.

### Interview Quick-Check

> **Q:** Do `Symbol`-keyed properties appear in `for...in`, `Object.keys()`, or `JSON.stringify()`?
> **A:** No — all three ignore Symbol keys. Use `Object.getOwnPropertySymbols(obj)` or `Reflect.ownKeys(obj)` to inspect them.

## Related Ideas

- [[Iterators, Iterables, and Generators]] — Using `Symbol.iterator` to make custom iterables
- [[Type Coercion and Truthy vs Falsy]] — How `Symbol.toPrimitive` hooks into coercion
- [[ES6 Classes, Inheritance, and Private Fields]] — Why `#fields` are used for true privacy instead of Symbols
