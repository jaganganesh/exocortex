---
Date: "2026-12-26"
Tags:
  - javascript
  - performance
  - browser
  - rendering
Linking Notes:
  - "[[JS 08 - Browser DOM, Events & Web APIs]]"
Reference:
  - "MDN Web Docs — requestAnimationFrame"
  - "web.dev — Rendering Performance"
---

## Idea

To hit smooth **60 FPS** (16.6ms per frame), understand the browser's **Critical Rendering Pipeline**:
`JavaScript -> Style -> Layout (Reflow) -> Paint (Repaint) -> Composite`.

- **Reflow (Layout):** Expensive recalculation of element geometry (triggered by changing `width`, `height`, `top`, `left`, `margin`, `font-size`).
- **Repaint:** Redrawing pixels without changing geometry (`color`, `background-color`, `box-shadow`).
- **Composite-only (Fastest — GPU accelerated!):** Animating **`transform`** and **`opacity`** skips both Layout and Paint!

### Syntax & Clean Example

```js
// 1. AVOID Layout Thrashing (interleaving DOM reads and writes in a loop)
// BAD: boxes.forEach(b => { b.style.width = b.offsetWidth + 10 + "px"; });

// GOOD: Batch ALL reads first, then ALL writes
function growBoxes(boxes) {
  const widths = boxes.map((box) => box.offsetWidth); // 1 layout read
  boxes.forEach((box, i) => {
    box.style.transform = `scaleX(${(widths[i] + 10) / widths[i]})`;
  });
}

// 2. Smooth 60 FPS animation using requestAnimationFrame (syncs with display refresh!)
function animateSlide(element, targetPx, durationMs) {
  const startTime = performance.now();

  function frame(now) {
    const progress = Math.min((now - startTime) / durationMs, 1);
    element.style.transform = `translateX(${progress * targetPx}px)`;
    if (progress < 1) {
      requestAnimationFrame(frame);
    }
  }

  requestAnimationFrame(frame);
}
```

### Under the Hood / How It Works

- **Why `requestAnimationFrame` beats `setInterval` for animations:** `rAF` fires right before the browser paints each frame, automatically pauses in background tabs (saving battery), and never causes double-frame jank.
- **Forced Synchronous Layout:** Reading geometric properties like `offsetHeight`, `clientWidth`, or `getBoundingClientRect()` immediately _after_ mutating styles forces the browser to stop and synchronously recalculate layout right then.

### Common Pitfalls & Interview Traps

- **Animating `top`/`left` instead of `transform: translate()`:** Forces a full Reflow + Paint on every frame instead of cheap GPU compositing.

### Interview Quick-Check

> **Q:** What is "Layout Thrashing" and how do you eliminate it?
> **A:** Layout thrashing happens when JS repeatedly alternates between writing to the DOM and reading layout properties (`offsetWidth`, `getBoundingClientRect`) inside a loop, forcing multiple synchronous reflows in one frame. Fix it by batching all reads before all writes.

## Related Ideas

- [[The Event Loop - Call Stack, Microtasks, and Macrotasks]] — Where `requestAnimationFrame` runs in the Event Loop
- [[DOM Selection, Traversal, and Safe Manipulation]] — Batching DOM mutations with `DocumentFragment`
- [[Debounce vs Throttle]] — Limiting scroll/resize handlers to avoid frame drops
