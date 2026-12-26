---
Date: "2026-12-26"
Tags:
  - javascript
  - functions
  - arrow-functions
  - es6
Linking Notes:
  - "[[JS 03 - Functions, Scope & Closures]]"
Reference:
  - "MDN Web Docs — Functions"
  - "Eloquent JavaScript"
---

## Idea

JavaScript has three primary ways to define functions. They differ critically in **hoisting**, **`this` binding**, and **constructability**.

| Feature                | Function Declaration |  Function Expression   |       Arrow Function (`=>`)       |
| :--------------------- | :------------------: | :--------------------: | :-------------------------------: |
| **Hoisted with body?** |         Yes          | No (TDZ / `undefined`) |      No (TDZ / `undefined`)       |
| **Own `this`?**        |    Yes (dynamic)     |     Yes (dynamic)      | **No (lexical from outer scope)** |
| **Own `arguments`?**   |         Yes          |          Yes           |      **No (use `...rest`)**       |
| **Usable with `new`?** |         Yes          |          Yes           |       **No (`TypeError`)**        |

### Syntax & Clean Example

```js
// 1. Function Declaration — hoisted, great for top-level named functions
function greet(name) {
  return `Hello, ${name}`;
}

// 2. Named Function Expression — clear stack traces, not hoisted
const factorial = function calc(n) {
  return n <= 1 ? 1 : n * calc(n - 1);
};

// 3. Arrow Function — concise, lexically binds `this`, ideal for callbacks
const prices = [10, 20, 30];
const doubled = prices.map((price) => price * 2);

// Returning an object literal from an arrow function requires parentheses!
const makeUser = (id, name) => ({ id, name });
```

### Under the Hood / How It Works

- **Lexical `this` in arrows:** Arrow functions do not create their own `this` binding; they look up `this` in the enclosing lexical scope just like any regular variable. Calling `.call()`, `.apply()`, or `.bind()` on an arrow function **cannot** change its `this`.

### Common Pitfalls & Interview Traps

- **Arrow functions as object methods:**
  ```js
  const counter = {
    count: 0,
    // BAD: arrow inherits outer `this` (undefined/window), NOT `counter`
    // inc: () => { this.count += 1; }
    // GOOD: method shorthand binds `this` to `counter`
    inc() {
      this.count += 1;
    },
  };
  ```
- **Forgetting parens on implicit object return:** `x => { id: x }` parses `{}` as a function block with a label `id:` and returns `undefined`. Always wrap in `({ id: x })`.

### Interview Quick-Check

> **Q:** When should you NOT use an arrow function?
> **A:** Avoid arrow functions for object methods that need `this`, DOM event listeners that rely on `this` being the clicked element, prototype methods, and constructors (arrows throw if called with `new`).

## Related Ideas

- [[The this Keyword - All 4 Binding Rules]] — Deep dive into dynamic vs lexical `this`
- [[Hoisting and the Temporal Dead Zone (TDZ)]] — Why function declarations can be called before they appear
- [[Explicit Binding - call, apply, and bind]] — Why `call`/`apply`/`bind` cannot rebind an arrow function's `this`
- [[IIFE, Default Parameters, and Rest Arguments]] — Using `...rest` instead of `arguments`
