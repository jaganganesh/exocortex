---
Date: "2026-12-26"
Tags:
  - javascript
  - objects
  - es6
  - utilities
Linking Notes:
  - "[[JS 04 - Objects, Prototypes & Classes]]"
Reference:
  - "MDN Web Docs — Object"
---

## Idea

**Getters (`get`) and setters (`set`)** let you expose computed or validated properties using normal dot-access syntax. Pair them with modern **`Object.*` static methods** (`Object.entries`, `Object.fromEntries`, `Object.hasOwn`, `Object.groupBy`) for expressive, bug-free object transformations.

### Syntax & Clean Example

```js
// 1. Getter & Setter with validation
const temperature = {
  _celsius: 20,
  get fahrenheit() {
    return (this._celsius * 9) / 5 + 32;
  },
  set celsius(value) {
    if (typeof value !== "number" || Number.isNaN(value)) {
      throw new TypeError("Temperature must be a valid number");
    }
    this._celsius = value;
  },
};

temperature.celsius = 25;
console.log(temperature.fahrenheit); // 77

// 2. Transform an object's values cleanly using Object.entries + Object.fromEntries
const pricesUsd = { coffee: 4, sandwich: 9, cake: 6 };
const pricesWithTax = Object.fromEntries(
  Object.entries(pricesUsd).map(([item, price]) => [
    item,
    Number((price * 1.1).toFixed(2)),
  ]),
);

// 3. ES2024 Object.groupBy() — clean grouping without manual reduce boilerplate
const tasks = [
  { title: "Write tests", status: "done" },
  { title: "Ship build", status: "todo" },
  { title: "Fix bug", status: "done" },
];
const byStatus = Object.groupBy(tasks, (task) => task.status);
```

### Under the Hood / How It Works

- **Accessor vs Data Descriptors:** A property can have either `{ value, writable }` OR `{ get, set }` — never both.
- **`Object.keys` / `Object.values` / `Object.entries`** return ONLY **own, enumerable, string-keyed** properties (skipping symbols and inherited prototype keys).

### Common Pitfalls & Interview Traps

- **Infinite recursion in setters:** Writing `set name(val) { this.name = val; }` calls the setter infinitely until `RangeError: Maximum call stack size exceeded`. Always back a setter with a distinct private `#field` or `_field`.

### Interview Quick-Check

> **Q:** How do you cleanly filter or map over the key-value pairs of a plain object in modern JS?
> **A:** Convert to pairs with `Object.entries(obj)`, run `.filter()` or `.map()`, and rebuild the object with `Object.fromEntries(...)`.

## Related Ideas

- [[Objects, Property Descriptors, and Immutability]] — Accessor descriptors under the hood
- [[ES6 Classes, Inheritance, and Private Fields]] — Backing getters/setters with private `#fields`
- [[Map vs Object and Set vs Array]] — When to use `Map.groupBy` or `Map` instead of plain objects
