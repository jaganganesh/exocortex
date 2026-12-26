---
Date: "2026-12-26"
Tags:
  - javascript
  - errors
  - debugging
  - control-flow
Linking Notes:
  - "[[JS 02 - Control Flow, Operators & Error Handling]]"
Reference:
  - "MDN Web Docs — Control Flow and Error Handling"
---

## Idea

Robust JavaScript fails **loudly and predictably**. Always throw actual `Error` instances (never raw strings) so stack traces are preserved, catch only errors you know how to handle, and use **`finally`** for guaranteed cleanup.

### Syntax & Clean Example

```js
class ValidationError extends Error {
  constructor(message, field, options) {
    super(message, options); // supports { cause } (ES2022)
    this.name = "ValidationError";
    this.field = field;
  }
}

function parseAge(raw) {
  const age = Number(raw);
  if (!Number.isInteger(age) || age < 0 || age > 150) {
    throw new ValidationError(
      "Age must be an integer between 0 and 150",
      "age",
    );
  }
  return age;
}

function handleSubmission(rawAge) {
  let resourceOpen = true;
  try {
    return parseAge(rawAge);
  } catch (err) {
    if (err instanceof ValidationError) {
      console.warn(`Invalid field (${err.field}): ${err.message}`);
      return null;
    }
    // Re-throw unexpected programmer/system errors!
    throw err;
  } finally {
    resourceOpen = false; // Always runs, even after return or throw
  }
}
```

### Under the Hood / How It Works

- **`Error.cause` (ES2022):** Wrapping lower-level errors with `new Error("Checkout failed", { cause: err })` preserves the original root-cause error chain without losing stack traces.
- **`finally` precedence:** `finally` executes _before_ a `return` inside `try` or `catch` completes. Never put a `return` statement inside `finally` — it silently overrides both `try` returns and uncaught exceptions!

### Common Pitfalls & Interview Traps

- **Swallowing errors (`catch (e) {}`):** Empty catch blocks hide production bugs. At minimum log or handle explicitly.
- **`try/catch` does NOT catch async callbacks:** `try { setTimeout(() => { throw new Error(); }, 0); } catch (e) {}` fails because `setTimeout` runs in a later call stack frame. Use `try/catch` inside `async` functions with `await`, or `.catch()` on Promises.

### Interview Quick-Check

> **Q:** What happens if both `try` and `finally` contain a `return` statement?
> **A:** The `return` in `finally` overrides the `return` (and even any thrown error!) from `try`. Never return from `finally`.

## Related Ideas

- [[Promises - States, Chaining, and Error Propagation]] — Handling errors in asynchronous promise chains
- [[Async and Await - Clean Asynchronous Flow]] — Using `try/catch` with `await`
- [[ES6 Classes, Inheritance, and Private Fields]] — Subclassing built-in `Error` cleanly
- [[Fetch API, AbortController, and HTTP Error Handling]] — Why `fetch` doesn't reject on HTTP 404/500
