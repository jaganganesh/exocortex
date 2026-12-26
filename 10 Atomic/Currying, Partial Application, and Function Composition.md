---
Date: "2026-12-26"
Tags:
  - javascript
  - fp
  - currying
  - composition
Linking Notes:
  - "[[JS 09 - Functional Patterns, Memory & Performance]]"
Reference:
  - "Functional-Light JavaScript — Kyle Simpson"
---

## Idea

- **Currying:** Transforming a multi-argument function `f(a, b, c)` into a chain of single-argument (or progressively applied) functions `f(a)(b)(c)`.
- **Partial Application:** Pre-filling _some_ arguments of a function right now to produce a specialized function with fewer parameters.
- **Composition (`pipe` / `compose`):** Chaining small pure functions together so the output of one becomes the input of the next.

### Syntax & Clean Example

```js
// 1. Generic auto-curry utility (classic interview question!)
function curry(fn) {
  return function curried(...args) {
    if (args.length >= fn.length) {
      return fn.apply(this, args);
    }
    return function next(...moreArgs) {
      return curried.apply(this, [...args, ...moreArgs]);
    };
  };
}

const sum3 = (a, b, c) => a + b + c;
const curriedSum = curry(sum3);
console.log(curriedSum(1)(2)(3)); // 6
console.log(curriedSum(1, 2)(3)); // 6

// 2. Left-to-right pipe() — far more readable than deeply nested calls!
const pipe =
  (...fns) =>
  (initialValue) =>
    fns.reduce((acc, fn) => fn(acc), initialValue);

const trim = (s) => s.trim();
const toLower = (s) => s.toLowerCase();
const slugify = (s) => s.replace(/\s+/g, "-");

const makeSlug = pipe(trim, toLower, slugify);
console.log(makeSlug("  Hello JavaScript World  ")); // "hello-javascript-world"
```

### Under the Hood / How It Works

- **`fn.length`:** Returns the number of parameters _before_ the first default or rest parameter. That's how `curry(fn)` knows when enough arguments have been collected.
- **`pipe` vs `compose`:** `pipe(f, g, h)(x)` runs left-to-right `h(g(f(x)))` using `.reduce()`. `compose(f, g, h)(x)` runs right-to-left `f(g(h(x)))` using `.reduceRight()`.

### Common Pitfalls & Interview Traps

- **Currying functions with rest parameters (`(...args) => ...`):** `fn.length` is `0`, so standard `curry()` triggers immediately! Pass an explicit arity parameter if you need to curry variadic functions.

### Interview Quick-Check

> **Q:** What is the difference between Currying and Partial Application?
> **A:** Currying transforms a function of arity `N` into a sequence of unary functions `f(a)(b)(c)`. Partial application fixes a subset of arguments upfront and returns a new function taking the remaining arguments all at once (e.g., `fn.bind(null, arg1)`).

## Related Ideas

- [[Closures - How They Work and Practical Uses]] — Curried functions remember prior arguments via closures
- [[Pure Functions, Immutability, and Side Effects]] — Pipelines work best with small pure functions
- [[Higher-Order Functions and Callbacks]] — `curry` and `pipe` are classic HOFs
