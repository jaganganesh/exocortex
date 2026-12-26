---
Date: "2026-12-26"
Tags:
  - javascript
  - classes
  - oop
  - es6
Linking Notes:
  - "[[JS 04 - Objects, Prototypes & Classes]]"
Reference:
  - "MDN Web Docs — Classes"
  - "JavaScript: The Definitive Guide"
---

## Idea

ES6 `class` syntax is clean, strict-mode-by-default syntax over JavaScript's prototype system — with added superpowers like **`super`**, **`static`** members, and truly encapsulated **private `#fields`** (ES2022).

### Syntax & Clean Example

```js
class Vehicle {
  #mileage = 0; // Truly private field (SyntaxError if accessed outside class)

  constructor(make) {
    this.make = make;
  }

  drive(km) {
    if (km <= 0) throw new RangeError("Distance must be positive");
    this.#mileage += km;
  }

  get mileage() {
    return this.#mileage;
  }

  static isVehicle(obj) {
    return obj instanceof Vehicle;
  }
}

class ElectricCar extends Vehicle {
  constructor(make, batteryKwh) {
    super(make); // MUST call super() before using `this` in a subclass!
    this.batteryKwh = batteryKwh;
  }

  describe() {
    return `${this.make} (${this.batteryKwh} kWh, ${this.mileage} km)`;
  }
}

const ev = new ElectricCar("Rivian", 135);
ev.drive(42);
console.log(ev.describe()); // "Rivian (135 kWh, 42 km)"
```

### Under the Hood / How It Works

- **Methods live on the prototype:** `drive()` is stored once on `Vehicle.prototype` (non-enumerable), shared by all instances — saving memory.
- **Arrow class fields (`handleClick = () => {}`)** are created **per instance** (not on the prototype). Use them only when a method must stay bound as a callback (e.g., event listeners), otherwise prefer standard prototype methods.
- **Classes are NOT hoisted cleanly:** Like `let`/`const`, classes live in the TDZ until their declaration line.

### Common Pitfalls & Interview Traps

- **Calling `this` before `super()`** in a subclass constructor throws a `ReferenceError`.
- **Forgetting `new`:** Calling a class without `new` throws a `TypeError` (unlike legacy constructor functions).
- **Prefer composition over deep inheritance:** Keep inheritance hierarchies shallow (1–2 levels max); compose small functions/objects for shared behaviors.

### Interview Quick-Check

> **Q:** How are private `#fields` different from TypeScript's `private` keyword or `_underscore` conventions?
> **A:** `#fields` are enforced at **runtime** by the JavaScript engine itself — they cannot be read, enumerated, or accessed via `Object.keys()` from outside the class body.

## Related Ideas

- [[Prototypes and the Prototype Chain]] — The underlying mechanism powering `class` and `extends`
- [[Error Handling - try, catch, finally, and Custom Errors]] — Extending built-in `Error` with `class`
- [[Getters, Setters, and Object Static Methods]] — Using `get`/`set` inside classes
