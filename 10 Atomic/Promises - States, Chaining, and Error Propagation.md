---
Date: "2026-12-26"
Tags:
  - javascript
  - promises
  - async
  - interview-essential
Linking Notes:
  - "[[JS 06 - Execution Model, Event Loop & Async JS]]"
Reference:
  - "MDN Web Docs — Using Promises"
  - "ECMAScript Promise Specification"
---

## Idea

A **Promise** is an object representing the eventual completion or failure of an asynchronous operation. It starts as **`pending`** and settles **at most once** into either **`fulfilled`** (with a value) or **`rejected`** (with a reason). Once settled, its state is **immutable**.

### Syntax & Clean Example

```js
// Promisifying a timer cleanly
function delay(ms) {
  return new Promise((resolve) => setTimeout(resolve, ms));
}

// Flat Promise chain (NEVER nest .then() inside .then()!)
function fetchUserPosts(userId) {
  return Promise.resolve({ id: userId, name: "Sara" })
    .then((user) => {
      if (!user) throw new Error("User not found");
      // Always RETURN the next promise or value!
      return { user, posts: ["JS Event Loop", "Closures"] };
    })
    .then((data) => {
      console.log(`${data.user.name} wrote ${data.posts.length} posts`);
      return data;
    })
    .catch((err) => {
      // Catches rejections OR synchronous throws from ANY step above
      console.error("Pipeline failed:", err.message);
      throw err; // Re-throw if caller should also know it failed
    })
    .finally(() => {
      // Runs on both success & failure; receives no args and passes result through
      console.log("Cleanup complete");
    });
}
```

### Under the Hood / How It Works

- **`.then()` always returns a brand-new Promise:**
  - Returning a plain value resolves the new Promise with that value.
  - Returning another Promise adopts its state (flattening the chain).
  - Throwing an error rejects the new Promise (skipping straight to the next `.catch()`).
- **`Promise.withResolvers()` (ES2024):** Cleanly extracts `{ promise, resolve, reject }` without awkward outer `let` variables.

### Common Pitfalls & Interview Traps

- **Forgetting `return` inside `.then()`:** Creates a "floating promise" — the next `.then()` receives `undefined` immediately instead of waiting!
- **Unhandled Promise Rejections:** Always attach `.catch()` (or `try/catch` with `await`); unhandled rejections crash modern Node.js processes.

### Interview Quick-Check

> **Q:** If a `.catch()` handler returns a normal value (e.g., `return "fallback"`) instead of throwing, what happens to the next `.then()` in the chain?
> **A:** The chain **recovers** — the `.catch()` returns a fulfilled Promise with `"fallback"`, so the next `.then()` executes normally with `"fallback"`.

## Related Ideas

- [[Promise Combinators - all, allSettled, race, and any]] — Coordinating multiple Promises concurrently
- [[Async and Await - Clean Asynchronous Flow]] — Syntactic sugar for Promise chains
- [[The Event Loop - Call Stack, Microtasks, and Macrotasks]] — How Promise handlers execute as microtasks
- [[Polyfill - Promise.all and Custom Promise Patterns]] — Building Promise combinators in interviews
