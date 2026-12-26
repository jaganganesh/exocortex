---
Date: "2026-12-26"
Tags:
  - javascript
  - promises
  - concurrency
  - interview-essential
Linking Notes:
  - "[[JS 06 - Execution Model, Event Loop & Async JS]]"
Reference:
  - "MDN Web Docs — Promise Concurrency"
---

## Idea

When running multiple independent async tasks concurrently, choose the exact Promise combinator for your failure policy:

| Combinator               | Resolves When                         | Rejects When                      | Best Use Case                                       |
| :----------------------- | :------------------------------------ | :-------------------------------- | :-------------------------------------------------- |
| **`Promise.all`**        | **All** fulfill (preserves order)     | **First** rejects (fail-fast)     | All data required to render page                    |
| **`Promise.allSettled`** | **All** finish (fulfill or reject)    | Never rejects                     | Batch jobs / dashboards where partial failure is OK |
| **`Promise.race`**       | **First** settles (fulfill OR reject) | **First** settles as rejection    | Enforcing a request timeout                         |
| **`Promise.any`**        | **First** fulfills                    | **All** reject (`AggregateError`) | Fetching from redundant mirrors/CDNs                |

### Syntax & Clean Example

```js
// 1. Promise.all: run independent fetches in parallel (not sequentially!)
async function loadDashboard(userId) {
  const [profile, notifications] = await Promise.all([
    fetchProfile(userId),
    fetchNotifications(userId),
  ]);
  return { profile, notifications };
}

// 2. Promise.allSettled: handle partial failures gracefully
async function syncWidgets(urls) {
  const results = await Promise.allSettled(urls.map((u) => fetch(u)));
  const succeeded = results
    .filter((r) => r.status === "fulfilled")
    .map((r) => r.value);
  const failed = results
    .filter((r) => r.status === "rejected")
    .map((r) => r.reason);
  return { succeeded, failed };
}

// 3. Promise.race: timeout wrapper (always clear timer to avoid leaking handles!)
function withTimeout(promise, ms) {
  let timerId;
  const timeout = new Promise((_, reject) => {
    timerId = setTimeout(
      () => reject(new Error(`Timed out after ${ms}ms`)),
      ms,
    );
  });
  return Promise.race([promise, timeout]).finally(() => clearTimeout(timerId));
}
```

### Under the Hood / How It Works

- **Order preservation:** `Promise.all([slow, fast])` ALWAYS returns `[slowResult, fastResult]` in **input array order**, regardless of which finished first.
- **No automatic cancellation:** If `Promise.all` rejects early or `Promise.race` finishes, the other in-flight Promises still continue running in the background unless you cancel them with `AbortController`.

### Common Pitfalls & Interview Traps

- **Empty array edge cases:**
  - `Promise.all([])` -> resolves immediately to `[]`.
  - `Promise.race([])` -> stays **pending forever**!
  - `Promise.any([])` -> rejects immediately with `AggregateError`.

### Interview Quick-Check

> **Q:** If the 2nd promise in `Promise.all([p1, p2, p3])` rejects, does it cancel `p1` and `p3`?
> **A:** No. `Promise.all` rejects immediately (fail-fast), but Promises are not natively cancellable — `p1` and `p3` keep executing unless you explicitly wire up an `AbortController`.

## Related Ideas

- [[Promises - States, Chaining, and Error Propagation]] — Core Promise mechanics
- [[Polyfill - Promise.all and Custom Promise Patterns]] — Implementing `Promise.all` and `Promise.allSettled` from scratch
- [[Fetch API, AbortController, and HTTP Error Handling]] — Using `AbortController` to actually cancel losing requests
