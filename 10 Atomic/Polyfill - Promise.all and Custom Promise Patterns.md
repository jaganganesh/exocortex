---
Date: "2026-12-26"
Tags:
  - javascript
  - polyfills
  - promises
  - interview-essential
Linking Notes:
  - "[[JS 10 - Technical Interview Patterns & Polyfills]]"
Reference:
  - "ECMAScript Promise Combinator Spec"
  - "GreatFrontEnd Interview Guide"
---

## Idea

`Promise.all` and concurrency-limited pools are among the top 5 senior JavaScript coding interview questions. Key invariants: **preserve output order**, **handle non-promise values (`Promise.resolve`)**, **handle empty iterables**, and **reject immediately on first failure**.

### Syntax & Clean Example

```js
// 1. Spec-accurate Promise.all polyfill
function promiseAll(iterable) {
  return new Promise((resolve, reject) => {
    const items = Array.from(iterable);
    if (items.length === 0) {
      resolve([]);
      return;
    }

    const results = new Array(items.length);
    let remaining = items.length;

    items.forEach((item, index) => {
      // Wrap in Promise.resolve() to safely handle plain values like 42 or "ok"
      Promise.resolve(item).then(
        (value) => {
          results[index] = value; // Preserves original input order!
          remaining -= 1;
          if (remaining === 0) {
            resolve(results);
          }
        },
        (reason) => reject(reason), // Fail-fast on first rejection
      );
    });
  });
}

// 2. Concurrency Limiter (e.g., max 3 parallel API calls at a time!)
async function mapWithConcurrency(items, limit, asyncWorker) {
  if (!Number.isInteger(limit) || limit <= 0) {
    throw new RangeError("Concurrency limit must be a positive integer");
  }

  const results = new Array(items.length);
  let nextIndex = 0;

  async function runWorker() {
    while (nextIndex < items.length) {
      const current = nextIndex;
      nextIndex += 1;
      results[current] = await asyncWorker(items[current], current);
    }
  }

  const workerCount = Math.min(limit, items.length);
  await Promise.all(Array.from({ length: workerCount }, () => runWorker()));
  return results;
}
```

### Under the Hood / How It Works

- **Why `remaining === 0` instead of `results.length === items.length`?** If index `2` resolves first, setting `results[2] = val` immediately sets `results.length` to `3` while indices `0` and `1` are still empty! Always use an explicit counter (`remaining`).
- **Why `mapWithConcurrency` is beloved in interviews:** Real-world APIs rate-limit you if you fire 500 requests in `Promise.all()`. A worker pool caps in-flight promises to `limit` while preserving output order.

### Interview Quick-Check

> **Q:** What bug happens if you check `if (results.length === items.length)` instead of a counter inside a `Promise.all` polyfill?
> **A:** If the last promise resolves first, assigning `results[lastIdx] = val` makes `results.length` equal `items.length` prematurely, resolving with an array full of empty slots!

## Related Ideas

- [[Promise Combinators - all, allSettled, race, and any]] — Behavior of all four built-in combinators
- [[Promises - States, Chaining, and Error Propagation]] — Core Promise resolution mechanics
- [[Async and Await - Clean Asynchronous Flow]] — How `runWorker` cleanly loops with `await`
