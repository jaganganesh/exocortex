---
Date: "2026-12-26"
Tags:
  - javascript
  - debounce
  - throttle
  - performance
  - interview-essential
Linking Notes:
  - "[[JS 09 - Functional Patterns, Memory & Performance]]"
Reference:
  - "MDN Web Docs — Performance"
  - "Frontend Interview Handbook"
---

## Idea

Both **Debounce** and **Throttle** limit how often a high-frequency function executes (like typing, scrolling, or resizing), but they solve opposite timing needs:

- **Debounce:** Wait until the user **stops** firing events for `delay` ms, then run **once**. _(Best for: search-as-you-type autocomplete, form validation, window resize layout recalc.)_
- **Throttle:** Run **at most once** every `interval` ms while events keep firing. _(Best for: scroll progress bars, infinite scroll checks, button spam protection, mousemove tracking.)_

### Syntax & Clean Example

```js
// 1. Production-grade Debounce (preserves `this`, args, and supports .cancel())
function debounce(fn, delayMs) {
  let timerId = null;

  function debounced(...args) {
    clearTimeout(timerId);
    timerId = setTimeout(() => {
      timerId = null;
      fn.apply(this, args);
    }, delayMs);
  }

  debounced.cancel = () => {
    clearTimeout(timerId);
    timerId = null;
  };

  return debounced;
}

// 2. Production-grade Throttle (leading + trailing execution so last state is never lost!)
function throttle(fn, intervalMs) {
  let lastRun = 0;
  let trailingTimer = null;

  return function throttled(...args) {
    const now = Date.now();
    const remaining = intervalMs - (now - lastRun);

    if (remaining <= 0) {
      clearTimeout(trailingTimer);
      trailingTimer = null;
      lastRun = now;
      fn.apply(this, args);
    } else if (!trailingTimer) {
      trailingTimer = setTimeout(() => {
        lastRun = Date.now();
        trailingTimer = null;
        fn.apply(this, args);
      }, remaining);
    }
  };
}
```

### Under the Hood / How It Works

- **Why trailing execution matters in `throttle`:** A naive leading-only throttle drops the final scroll position if the user stops scrolling right inside the cooldown window. Scheduling a trailing timer guarantees the final state is always processed.
- **Why `.cancel()` matters in `debounce`:** When a UI component unmounts, calling `debounced.cancel()` prevents a queued timer from firing on a destroyed component.

### Common Pitfalls & Interview Traps

- **Returning an arrow function inside `debounce`/`throttle`:** Breaks `this` when the debounced function is attached as an object method or DOM handler. Always return a regular `function` and call `fn.apply(this, args)`.

### Interview Quick-Check

> **Q:** Would you use debounce or throttle for a live search bar, and which for an infinite-scroll listener?
> **A:** **Debounce** for the live search bar (wait ~300ms after the user stops typing before calling the API); **Throttle** for the scroll listener (check scroll position at steady intervals while scrolling so the UI stays responsive).

## Related Ideas

- [[Closures - How They Work and Practical Uses]] — Both patterns store timer state privately in a closure
- [[The this Keyword - All 4 Binding Rules]] — Preserving `this` via `fn.apply(this, args)`
- [[Fetch API, AbortController, and HTTP Error Handling]] — Pairing debounce with `AbortController` in search UIs
