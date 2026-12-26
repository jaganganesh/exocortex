---
Date: "2026-12-26"
Tags:
  - javascript
  - fetch
  - http
  - web-apis
Linking Notes:
  - "[[JS 06 - Execution Model, Event Loop & Async JS]]"
Reference:
  - "MDN Web Docs — Using the Fetch API & AbortController"
---

## Idea

`fetch()` is the standard modern HTTP client in both browsers and Node.js (v18+). The #1 trap every developer must remember: **`fetch()` ONLY rejects on network failures or aborts — it does NOT reject on HTTP 404 or 500!** Always check `response.ok`.

### Syntax & Clean Example

```js
async function fetchJson(url, { timeoutMs = 8000, signal, ...options } = {}) {
  // Combine optional caller signal with a built-in timeout signal (ES2024 AbortSignal.any/timeout)
  const timeoutSignal = AbortSignal.timeout(timeoutMs);
  const combinedSignal = signal
    ? AbortSignal.any([signal, timeoutSignal])
    : timeoutSignal;

  const response = await fetch(url, {
    ...options,
    signal: combinedSignal,
    headers: {
      Accept: "application/json",
      ...(options.body ? { "Content-Type": "application/json" } : {}),
      ...options.headers,
    },
  });

  if (!response.ok) {
    throw new Error(
      `HTTP ${response.status} ${response.statusText} for ${url}`,
    );
  }

  // Handle 204 No Content safely before calling .json()
  if (response.status === 204) return null;
  return response.json();
}
```

### Under the Hood / How It Works

- **Two-stage async resolution:** `await fetch()` resolves as soon as HTTP **headers** arrive; `await response.json()` (or `.text()`) asynchronously streams and parses the response **body**.
- **Cancelling stale requests (race condition prevention):** In live search inputs, pass an `AbortController`'s `signal` to `fetch()` and call `controller.abort()` when the user types again — preventing an older slow response from overwriting a newer result.

### Common Pitfalls & Interview Traps

- **Reading body twice:** A Response body is a one-time stream. Calling `response.json()` twice throws `TypeError: Body has already been used` (use `response.clone()` if you truly need two reads).
- **Forgetting `response.ok`:** Treating a 500 HTML error page as valid JSON causes a confusing `SyntaxError: Unexpected token '<'` instead of a clear HTTP error.

### Interview Quick-Check

> **Q:** Does `fetch("https://api.example.com/missing")` reject when the server responds with `404 Not Found`?
> **A:** No. `fetch()` resolves normally with `response.ok === false` and `response.status === 404`. It only rejects on network failure, DNS failure, CORS block, or `AbortController` cancellation.

## Related Ideas

- [[Async and Await - Clean Asynchronous Flow]] — Clean async error handling with `fetch`
- [[Error Handling - try, catch, finally, and Custom Errors]] — Throwing meaningful HTTP errors
- [[Debounce vs Throttle]] — Combining debouncing + `AbortController` for search inputs
