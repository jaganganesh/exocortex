---
Date: "2026-12-26"
Tags:
  - javascript
  - async-await
  - promises
  - es2017
Linking Notes:
  - "[[JS 06 - Execution Model, Event Loop & Async JS]]"
Reference:
  - "MDN Web Docs — async function & await"
---

## Idea

`async` and `await` are clean syntactic sugar over Promises that let you write asynchronous code in a readable, top-to-bottom synchronous style — while staying completely non-blocking.

- An **`async` function ALWAYS returns a Promise** (wrapping any plain return value in `Promise.resolve()`, and turning any `throw` into `Promise.reject()`).
- **`await`** pauses _only the current `async` function_ (not the whole thread!) and schedules everything after the `await` as a **microtask** once the awaited Promise settles.

### Syntax & Clean Example

```js
// ANTI-PATTERN (Sequential Waterfall — takes 200ms + 200ms = 400ms):
// const user = await getUser(id);
// const posts = await getPosts(id);

// BEST PRACTICE (Concurrent — takes max(200ms, 200ms) = 200ms):
async function getUserSummary(id) {
  try {
    const [user, posts] = await Promise.all([getUser(id), getPosts(id)]);
    return { name: user.name, postCount: posts.length };
  } catch (err) {
    console.error(`Failed loading user ${id}:`, err);
    throw err;
  }
}

// Sequential async loop (when order or rate-limiting matters)
async function processInOrder(items, worker) {
  const results = [];
  for (const item of items) {
    results.push(await worker(item));
  }
  return results;
}
```

### Under the Hood / How It Works

- **Top-Level `await` (ES2022):** Supported directly at the top level of ES Modules (`type="module"` / `.mjs`) without needing an async IIFE.
- **`return await` inside `try/catch`:**
  - Outside `try/catch`: `return fetchData()` is fine (no extra microtask).
  - **Inside `try/catch`:** You MUST write `return await fetchData()` — otherwise the rejected Promise leaves the function _before_ `catch` can intercept it!

### Common Pitfalls & Interview Traps

- **Accidental sequential waterfalls:** Using `await` one after another on two _independent_ API calls doubles latency. Start both Promises together with `Promise.all()`.
- **`forEach(async ...)` trap:** `forEach` does not await callbacks. Use `for...of` (sequential) or `Promise.all(arr.map(...))` (parallel).

### Interview Quick-Check

> **Q:** What is the difference between `return promiseFn()` and `return await promiseFn()` inside a `try/catch` block?
> **A:** Without `await`, `try/catch` will **NOT** catch rejections from `promiseFn()` because the function immediately returns the pending Promise before it rejects. `return await` pauses inside `try` so `catch` intercepts any rejection.

## Related Ideas

- [[Promises - States, Chaining, and Error Propagation]] — The Promise foundation under `async`/`await`
- [[Promise Combinators - all, allSettled, race, and any]] — Avoiding sequential `await` waterfalls
- [[The Event Loop - Call Stack, Microtasks, and Macrotasks]] — How `await` splits a function into sync + microtask continuation
