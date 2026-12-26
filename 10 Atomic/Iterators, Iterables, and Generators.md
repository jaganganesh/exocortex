---
Date: "2026-12-26"
Tags:
  - javascript
  - iterators
  - generators
  - es6
Linking Notes:
  - "[[JS 05 - Arrays, Collections & Iteration]]"
Reference:
  - "MDN Web Docs — Iteration Protocols & Generators"
  - "JavaScript: The Definitive Guide"
---

## Idea

An **Iterable** is any object implementing a `[Symbol.iterator]()` method that returns an **Iterator** (an object with a `.next()` method returning `{ value, done }`). **Generators (`function*`)** are special functions that can pause (`yield`) and resume execution, automatically creating lazy iterators with minimal boilerplate.

### Syntax & Clean Example

```js
// 1. Lazy Generator: produces values ON DEMAND (uses O(1) memory even for huge ranges!)
function* range(start, end, step = 1) {
  for (let current = start; current < end; current += step) {
    yield current;
  }
}

for (const n of range(0, 10, 2)) {
  console.log(n); // 0, 2, 4, 6, 8
}

// 2. Making a custom object iterable (works with for...of, spread ..., destructuring)
const playlist = {
  tracks: ["Intro", "Main Theme", "Credits"],
  *[Symbol.iterator]() {
    yield* this.tracks; // delegates iteration cleanly
  },
};

const [first, ...rest] = playlist; // "Intro", ["Main Theme", "Credits"]
```

### Under the Hood / How It Works

- **What uses the Iteration Protocol?** `for...of`, spread (`[...iterable]`), array destructuring, `Array.from()`, `new Set()`, `new Map()`, and `Promise.all()`.
- **Async Generators (`async function*` + `for await...of`):** Perfect for streaming paginated API results or reading large files chunk-by-chunk without loading everything into RAM.

### Common Pitfalls & Interview Traps

- **Single-use generators:** Once a generator finishes (`done: true`), iterating it again yields nothing. Call the generator function again to get a fresh iterator.
- **Spreading an infinite generator (`[...infiniteGen()]`)** will hang the thread and run out of memory! Always pull lazily or cap with a `take(n)` helper.

### Interview Quick-Check

> **Q:** What is the main practical advantage of a generator over returning a regular array?
> **A:** **Lazy evaluation.** A generator computes each value only when requested, enabling $O(1)$ memory usage for huge datasets, paginated API streams, or infinite sequences.

## Related Ideas

- [[Loops - for, for...of, for...in, and while]] — `for...of` consumes the iterable protocol
- [[Symbols and Well-Known Symbols]] — `Symbol.iterator` and `Symbol.asyncIterator`
- [[Async and Await - Clean Asynchronous Flow]] — Async generators with `for await...of`
