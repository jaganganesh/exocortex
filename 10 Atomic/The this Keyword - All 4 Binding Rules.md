---
Date: "2026-12-26"
Tags:
  - javascript
  - this
  - functions
  - interview-essential
Linking Notes:
  - "[[JS 03 - Functions, Scope & Closures]]"
Reference:
  - "You Don't Know JS Yet: Objects & Classes"
  - "MDN Web Docs — this"
---

## Idea

For regular functions, **`this` is NOT determined where the function is written — it is determined by HOW the function is called (the call-site)**.

Memorize the **4 Rules in Order of Precedence (Highest to Lowest)**:

1. **`new` Binding:** `new Foo()` -> `this` is the newly created object.
2. **Explicit Binding:** `fn.call(obj)` / `fn.apply(obj)` / `fn.bind(obj)` -> `this` is `obj`.
3. **Implicit Binding:** `obj.fn()` -> `this` is `obj` (the object directly left of the dot).
4. **Default Binding:** `fn()` -> `undefined` in Strict Mode (`globalThis` in sloppy mode).

_(Exception: **Arrow functions** ignore all 4 rules and inherit `this` lexically from their enclosing scope!)_

### Syntax & Clean Example

```js
const user = {
  name: "Maya",
  greet() {
    return `Hi, I'm ${this.name}`;
  },
};

// Rule 3: Implicit binding (`this` === user)
console.log(user.greet()); // "Hi, I'm Maya"

// TRAP: Losing implicit binding when detaching a method!
const detachedGreet = user.greet;
// detachedGreet(); // Rule 4: TypeError in strict mode (this is undefined)

// Rule 2: Explicit binding fixes detached methods
const boundGreet = user.greet.bind(user);
console.log(boundGreet()); // "Hi, I'm Maya"

// Arrow function inside a method preserves lexical `this`
const team = {
  title: "Core",
  members: ["Ali", "Bea"],
  list() {
    return this.members.map((m) => `${this.title}: ${m}`);
  },
};
console.log(team.list()); // ["Core: Ali", "Core: Bea"]
```

### Under the Hood / How It Works

- **Only the immediate call-site matters:** In `a.b.c()`, `this` inside `c` is `b`, not `a`.
- **Passing a method as a callback (`setTimeout(user.greet, 100)`)** detaches it from `user`, dropping it to Default Binding! Wrap it in `() => user.greet()` or `user.greet.bind(user)`.

### Common Pitfalls & Interview Traps

- Calling `new` on a `.bind()`-bound function overrides the bound `this` (`new` has #1 precedence).
- Passing `null` or `undefined` to `.call(null)` falls back to Default Binding (`undefined` in strict mode, `globalThis` in sloppy mode).

### Interview Quick-Check

> **Q:** What happens when you pass `obj.method` directly to `setTimeout(obj.method, 100)`?
> **A:** Implicit binding is lost because `setTimeout` invokes the function reference standalone. `this` falls back to Default Binding (`undefined` in strict mode or `window` in sloppy mode). Fix with `() => obj.method()` or `obj.method.bind(obj)`.

## Related Ideas

- [[Explicit Binding - call, apply, and bind]] — Deep dive into Rule 2
- [[Function Declarations vs Expressions vs Arrow Functions]] — How arrow functions bypass all 4 rules
- [[Strict Mode and Defensive JavaScript]] — Why Default Binding is `undefined` in strict mode
- [[Polyfill - Function bind, call, and apply]] — Implementing explicit binding from scratch
