---
Date: "2026-12-26"
Tags:
  - javascript
  - functions
  - this
  - interview-essential
Linking Notes:
  - "[[JS 03 - Functions, Scope & Closures]]"
Reference:
  - "MDN Web Docs — Function.prototype.call/apply/bind"
---

## Idea

`call`, `apply`, and `bind` let you explicitly set what `this` points to when invoking a regular function.

| Method                      | Invokes Immediately? | Arguments Format                  | Returns                            |
| :-------------------------- | :------------------: | :-------------------------------- | :--------------------------------- |
| **`fn.call(ctx, a, b)`**    |         Yes          | Comma-separated (`c` = **c**omma) | Function's return value            |
| **`fn.apply(ctx, [a, b])`** |         Yes          | Array (`a` = **a**rray)           | Function's return value            |
| **`fn.bind(ctx, a)`**       |        **No**        | Comma-separated (partial args)    | **New permanently bound function** |

### Syntax & Clean Example

```js
function introduce(greeting, punctuation) {
  return `${greeting}, I am ${this.name}${punctuation}`;
}

const dev = { name: "Arjun" };

// call: invoke now with individual arguments
console.log(introduce.call(dev, "Hello", "!"));

// apply: invoke now with an array of arguments
console.log(introduce.apply(dev, ["Hey", "."]));

// bind: returns a new function with `this` (and optional leading args) locked
const sayHiAsArjun = introduce.bind(dev, "Hi");
console.log(sayHiAsArjun("!")); // "Hi, I am Arjun!"
```

### Under the Hood / How It Works

- **Modern spread replaces most `apply` calls:** Instead of `Math.max.apply(null, nums)`, modern JS uses `Math.max(...nums)` (though for huge arrays >100k items, a loop avoids stack overflow!).
- **Permanent binding:** Once a function is created with `.bind(obj1)`, calling `.bind(obj2)` on it again will **not** rebind `this` — the first `bind` wins permanently.

### Common Pitfalls & Interview Traps

- **Cannot rebind arrow functions:** `arrowFn.call(obj)` runs the function, passes arguments, and silently ignores `obj`.
- **Method borrowing:** `Object.prototype.hasOwnProperty.call(obj, "key")` (now cleanly replaced by ES2022 `Object.hasOwn(obj, "key")`).

### Interview Quick-Check

> **Q:** What does `fn.bind(obj1).bind(obj2)()` bind `this` to?
> **A:** `obj1`. A bound function cannot be rebound by a second `.bind()` (or `.call()`/`.apply()`). Only `new` can override `.bind()`.

## Related Ideas

- [[The this Keyword - All 4 Binding Rules]] — Explicit binding is Rule #2
- [[Polyfill - Function bind, call, and apply]] — Write `myCall`, `myApply`, and `myBind` for interviews
- [[Currying, Partial Application, and Function Composition]] — `bind` enables easy partial application
