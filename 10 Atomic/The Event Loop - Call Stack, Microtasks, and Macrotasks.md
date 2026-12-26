---
Date: "2026-12-26"
Tags:
  - javascript
  - event-loop
  - async
  - interview-essential
Linking Notes:
  - "[[JS 06 - Execution Model, Event Loop & Async JS]]"
Reference:
  - "MDN Web Docs — The Event Loop"
  - "Jake Archibald — In The Loop"
---

## Idea

The **Event Loop** enables non-blocking concurrency on a single thread by coordinating the **Call Stack**, Web/Node APIs, the **Microtask Queue**, and the **Macrotask (Task) Queue**.

**The Golden Execution Priority Order:**

1. Run all **synchronous code** until the **Call Stack is completely empty**.
2. Drain **ALL Microtasks** (including any new microtasks queued while draining!):
   - `Promise.then / .catch / .finally`, `await` continuations, `queueMicrotask()`, `MutationObserver`.
3. (Browser) If a frame is due (~16.6ms at 60Hz): run `requestAnimationFrame` -> Layout -> Paint.
4. Pick **ONE Macrotask** from the Task Queue and run it:
   - `setTimeout`, `setInterval`, DOM events, I/O callbacks, `MessageChannel`.
5. Repeat from Step 2!

### Syntax & Clean Example

```js
console.log("1. Sync start");

setTimeout(() => {
  console.log("5. Macrotask (setTimeout 0)");
}, 0);

Promise.resolve()
  .then(() => {
    console.log("3. Microtask 1");
    return Promise.resolve();
  })
  .then(() => {
    console.log("4. Microtask 2 (chained)");
  });

console.log("2. Sync end");

// Exact Output Order:
// 1. Sync start
// 2. Sync end
// 3. Microtask 1
// 4. Microtask 2 (chained)
// 5. Macrotask (setTimeout 0)
```

### Under the Hood / How It Works

- **Why `setTimeout(fn, 0)` is NOT immediate:** `0ms` is a _minimum delay_, not a guarantee. It still waits for synchronous code, all microtasks, and any earlier macrotasks to finish.
- **Microtask Starvation:** Because the Event Loop drains the _entire_ Microtask Queue before moving to rendering or macrotasks, an infinite loop of `Promise.resolve().then(loop)` freezes the browser tab completely!

### Common Pitfalls & Interview Traps

- **Promise executor runs SYNCHRONOUSLY!**
  ```js
  new Promise((resolve) => {
    console.log("Runs synchronously right now!");
    resolve();
  }).then(() => console.log("Runs as a microtask"));
  ```
- **Node.js nuance:** In Node.js, `process.nextTick()` runs even _before_ Promise microtasks.

### Interview Quick-Check

> **Q:** Why do `Promise.then()` callbacks always run before `setTimeout(..., 0)` callbacks?
> **A:** Promise callbacks are scheduled in the **Microtask Queue**, which is completely drained after the Call Stack clears and _before_ the Event Loop picks the next task from the **Macrotask Queue** (`setTimeout`).

## Related Ideas

- [[Execution Context and the Call Stack]] — The synchronous stack that must empty first
- [[Promises - States, Chaining, and Error Propagation]] — How `.then()` schedules microtasks
- [[Async and Await - Clean Asynchronous Flow]] — How `await` pauses and resumes via microtasks
- [[Web Performance - Reflow, Repaint, and requestAnimationFrame]] — Where browser rendering fits in the Event Loop
