---
Date: "2026-12-26"
Tags:
  - javascript
  - dom
  - browser
  - security
Linking Notes:
  - "[[JS 08 - Browser DOM, Events & Web APIs]]"
Reference:
  - "MDN Web Docs — Document Object Model (DOM)"
---

## Idea

The **DOM (Document Object Model)** is the browser's live tree representation of an HTML document. For clean, fast, XSS-safe DOM manipulation: prefer `querySelector`/`querySelectorAll`, use **`textContent`** (never `innerHTML`) for untrusted text, and batch insertions with **`DocumentFragment`** or `append()`.

### Syntax & Clean Example

```js
// 1. Modern selectors (returns static NodeList — safe to iterate while mutating)
const listEl = document.querySelector("#task-list");

// 2. Batch DOM insertions to trigger ONLY ONE layout reflow
function renderTasks(container, tasks) {
  const fragment = document.createDocumentFragment();

  for (const task of tasks) {
    const li = document.createElement("li");
    li.dataset.id = String(task.id);
    li.className = "task-item";
    // SAFE: textContent escapes HTML automatically (prevents XSS!)
    li.textContent = task.title;
    fragment.append(li);
  }

  // replaceChildren() clears old nodes and inserts the fragment in one clean step
  container.replaceChildren(fragment);
}
```

### Under the Hood / How It Works

- **Live vs Static collections:** `getElementsByClassName()` / `getElementsByTagName()` return a **live** `HTMLCollection` (mutating the DOM inside a loop over it can cause infinite loops or skipped items). `querySelectorAll()` returns a **static** `NodeList`.
- **`textContent` vs `innerText` vs `innerHTML`:**
  - `textContent`: Fast, returns all text, XSS-safe, does NOT trigger layout reflow.
  - `innerText`: CSS-aware (ignores hidden elements), triggers an expensive **layout reflow**.
  - `innerHTML`: Parses HTML — **XSS risk** if passed user input.

### Common Pitfalls & Interview Traps

- **Appending inside a loop directly to the live DOM:** Causes repeated style/layout recalculations. Always batch with `DocumentFragment` or `replaceChildren(...nodes)`.
- **Using `innerHTML += "..."` inside a loop:** Re-parses and destroys all existing child elements and their event listeners on every iteration!

### Interview Quick-Check

> **Q:** Why is `textContent` generally preferred over both `innerHTML` and `innerText`?
> **A:** Unlike `innerHTML`, `textContent` prevents XSS injection and avoids HTML parsing overhead. Unlike `innerText`, `textContent` does not force a synchronous browser layout reflow.

## Related Ideas

- [[Event Bubbling, Capturing, and Event Delegation]] — Handling clicks on dynamically rendered DOM lists
- [[Web Performance - Reflow, Repaint, and requestAnimationFrame]] — Why batching DOM writes prevents layout thrashing
