---
Date: "2026-12-26"
Tags:
  - javascript
  - dom
  - events
  - interview-essential
Linking Notes:
  - "[[JS 08 - Browser DOM, Events & Web APIs]]"
Reference:
  - "MDN Web Docs — Introduction to Events"
---

## Idea

When a DOM event fires, it travels through **3 phases**:

1. **Capturing Phase:** `window` -> `document` -> ... -> parent -> target.
2. **Target Phase:** Fires on the actual clicked element (`event.target`).
3. **Bubbling Phase:** target -> parent -> ... -> `document` -> `window` (default for `addEventListener`).

**Event Delegation** leverages bubbling by attaching **one** listener to a stable parent container instead of hundreds of listeners to individual child elements — saving memory and automatically handling dynamically added children.

### Syntax & Clean Example

```js
const list = document.querySelector("#todo-list");

// Event Delegation: ONE listener handles all current AND future delete buttons
list.addEventListener("click", (event) => {
  // closest() handles clicks on nested icons/spans inside the button!
  const deleteBtn = event.target.closest("button[data-action='delete']");
  if (!deleteBtn || !list.contains(deleteBtn)) return;

  const item = deleteBtn.closest("li");
  item?.remove();
});

// Cleanly remove listeners automatically using AbortController
const controller = new AbortController();
window.addEventListener("resize", () => console.log("Resized"), {
  signal: controller.signal,
  passive: true, // Tells browser preventDefault() won't be called -> smoother scrolling!
});
// Later on unmount: controller.abort();
```

### Under the Hood / How It Works

- **`event.target` vs `event.currentTarget`:**
  - `event.target`: The deepest element where the event **originated**.
  - `event.currentTarget`: The element the **listener is attached to** (`list` above).
- **`preventDefault()` vs `stopPropagation()`:**
  - `event.preventDefault()` cancels the browser's default action (e.g., form submit or link navigation), but the event **still bubbles**.
  - `event.stopPropagation()` stops the event from bubbling/capturing further, but does **not** cancel default browser behavior.

### Common Pitfalls & Interview Traps

- **Non-bubbling events:** `focus`, `blur`, `mouseenter`, and `mouseleave` do NOT bubble. Use `focusin` / `focusout` or `{ capture: true }` for delegation.
- **Anonymous listeners can't be removed with `removeEventListener`:** Either store the function reference or use `{ signal: controller.signal }`.

### Interview Quick-Check

> **Q:** What is Event Delegation and why is it better than attaching a click listener to every `<li>` in a 1,000-item list?
> **A:** Event Delegation attaches a single listener to a common ancestor and uses `event.target.closest(...)` as events bubble up. It uses $O(1)$ memory instead of $O(n)$ listeners and works automatically for items added dynamically later.

## Related Ideas

- [[DOM Selection, Traversal, and Safe Manipulation]] — Using `closest()` and `dataset` with delegated events
- [[Garbage Collection and Common Memory Leaks]] — Detaching listeners with `AbortController` to prevent memory leaks
- [[Debounce vs Throttle]] — Throttling high-frequency events like `scroll` and `resize`
