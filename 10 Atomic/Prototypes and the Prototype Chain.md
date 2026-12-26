---
Date: "2026-12-26"
Tags:
  - javascript
  - prototypes
  - oop
  - interview-essential
Linking Notes:
  - "[[JS 04 - Objects, Prototypes & Classes]]"
Reference:
  - "You Don't Know JS Yet: Objects & Classes"
  - "MDN Web Docs — Inheritance and the Prototype Chain"
---

## Idea

JavaScript does **not** have classical class-copy inheritance under the hood — it uses **Prototypal Delegation**. Every object has an internal `[[Prototype]]` link pointing to another object (or `null`). When you read `obj.prop`, JS checks `obj` itself; if missing, it walks up the **Prototype Chain** until it finds the property or hits `null` (returning `undefined`).

### Syntax & Clean Example

```js
const animalProto = {
  speak() {
    return `${this.name} makes a sound.`;
  },
};

// Object.create() sets [[Prototype]] cleanly without constructor boilerplate
const dog = Object.create(animalProto);
dog.name = "Milo";

console.log(dog.speak()); // "Milo makes a sound." (delegated to animalProto)
console.log(Object.getPrototypeOf(dog) === animalProto); // true
console.log(Object.hasOwn(dog, "name")); // true (own property)
console.log(Object.hasOwn(dog, "speak")); // false (inherited property)

// Pure dictionary object with NO prototype (immune to prototype pollution)
const safeDict = Object.create(null);
safeDict.toString = "just a normal key";
```

### Under the Hood / How It Works

- **`prototype` vs `[[Prototype]]`:**
  - `Fn.prototype` is a regular property on a constructor function that becomes the `[[Prototype]]` of instances created via `new Fn()`.
  - `Object.getPrototypeOf(obj)` reads an object's actual internal `[[Prototype]]` link (prefer it over legacy `obj.__proto__`).
- **What `new Fn(args)` actually does in 4 steps:**
  1. Creates a fresh empty object `{}`.
  2. Links its `[[Prototype]]` to `Fn.prototype`.
  3. Calls `Fn.apply(newObj, args)` so `this` is `newObj`.
  4. Returns `newObj` (unless `Fn` explicitly returns a non-null object/function).

### Common Pitfalls & Interview Traps

- **Never mutate `Object.prototype` or `Array.prototype` in app code** — it pollutes every object/array globally and breaks libraries.
- **Avoid `Object.setPrototypeOf()` in hot paths** — changing an object's prototype at runtime de-optimizes hidden classes in V8. Use `Object.create()` instead.

### Interview Quick-Check

> **Q:** What is the difference between `Fn.prototype` and `Object.getPrototypeOf(instance)`?
> **A:** `Fn.prototype` is the blueprint object attached to the constructor function `Fn`. When you run `const inst = new Fn()`, `inst`'s internal `[[Prototype]]` (read via `Object.getPrototypeOf(inst)`) is pointed to `Fn.prototype`, so `Object.getPrototypeOf(inst) === Fn.prototype`.

## Related Ideas

- [[ES6 Classes, Inheritance, and Private Fields]] — Modern syntactic sugar built directly on prototypes
- [[Loops - for, for...of, for...in, and while]] — Why `for...in` traverses the prototype chain
- [[The this Keyword - All 4 Binding Rules]] — How `new` creates and binds `this`
