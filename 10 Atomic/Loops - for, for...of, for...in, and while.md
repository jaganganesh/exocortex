---
Date: "2026-12-26"
Tags:
  - javascript
  - loops
  - iteration
  - control-flow
Linking Notes:
  - "[[JS 02 - Control Flow, Operators & Error Handling]]"
Reference:
  - "MDN Web Docs — Loops and Iteration"
  - "Eloquent JavaScript"
---

## Idea

Choose the right loop for the job: use **`for...of`** for iterating _values_ of any iterable (Arrays, Strings, Maps, Sets), classic **`for`** when you need index control or maximum raw speed, and reserve **`for...in`** (or preferably `Object.keys()`/`Object.entries()`) for object keys.

| Loop              | Iterates Over                          | Works With `break`/`continue` & `await`? | Best Used For                            |
| :---------------- | :------------------------------------- | :--------------------------------------: | :--------------------------------------- |
| **`for...of`**    | **Values** of iterables                |                   Yes                    | Arrays, Strings, Maps, Sets              |
| **`for...in`**    | **Enumerable keys** (incl. inherited!) |                   Yes                    | Rarely needed; prefer `Object.entries()` |
| **Classic `for`** | Numeric indices                        |                   Yes                    | Index math, reverse loops, hot paths     |
| **`.forEach()`**  | Array elements                         |   **No** (cannot `break` or `await`!)    | Simple side-effect callbacks only        |

### Syntax & Clean Example

```js
const scores = [88, 92, 79, 95];

// 1. Cleanest value iteration (supports break/continue/async-await)
for (const score of scores) {
  if (score >= 95) {
    console.log("Top score found:", score);
    break;
  }
}

// 2. Value + index cleanly with entries()
for (const [index, score] of scores.entries()) {
  console.log(`#${index}: ${score}`);
}

// 3. Iterating object key-value pairs safely (skips inherited prototype keys)
const settings = { darkMode: true, fontSize: 14 };
for (const [key, value] of Object.entries(settings)) {
  console.log(`${key} = ${value}`);
}
```

### Under the Hood / How It Works

- **`for...of`** calls the object's `[Symbol.iterator]()` method under the hood. Plain objects (`{}`) are not iterable by default, which is why `Object.entries(obj)` is used.
- **`for...in`** walks the entire **prototype chain** looking for enumerable string properties (and does not guarantee numeric order on mixed keys in older engines).

### Common Pitfalls & Interview Traps

- **Using `for...in` on an Array:** Yields string indices (`"0"`, `"1"`) AND any custom enumerable properties attached to `Array.prototype`. Never use `for...in` on arrays.
- **`async` inside `forEach`:** `arr.forEach(async (item) => await save(item))` fires all promises concurrently and **does not wait** for them! Use `for...of` for sequential awaits or `Promise.all(arr.map(...))` for parallel awaits.

### Interview Quick-Check

> **Q:** Why shouldn't you use `await` inside `Array.prototype.forEach()`?
> **A:** `forEach` ignores the return value (Promise) of its callback and does not pause between iterations. Use `for...of` for sequential async work or `Promise.all(arr.map(...))` for concurrent async work.

## Related Ideas

- [[Iterators, Iterables, and Generators]] — The protocol powering `for...of`
- [[Array Transformation - map, filter, and reduce]] — Declarative alternatives when producing new arrays
- [[Async and Await - Clean Asynchronous Flow]] — Sequential vs parallel async loops
- [[Prototypes and the Prototype Chain]] — Why `for...in` visits inherited properties
