---
Date: "2026-12-26"
Tags:
  - javascript
  - design-patterns
  - oop
  - interview-essential
Linking Notes:
  - "[[JS 10 - Technical Interview Patterns & Polyfills]]"
Reference:
  - "Node.js EventEmitter Documentation"
  - "JavaScript Patterns"
---

## Idea

An **Event Emitter (Pub-Sub)** decouples components by letting producers `emit` named events while consumers subscribe with `on` / `once` and unsubscribe with `off`. It is one of the most popular practical system-design / coding interview questions.

### Syntax & Clean Example

```js
class EventEmitter {
  #events = new Map();

  on(eventName, listener) {
    if (typeof listener !== "function") {
      throw new TypeError("Listener must be a function");
    }
    if (!this.#events.has(eventName)) {
      this.#events.set(eventName, new Set());
    }
    this.#events.get(eventName).add(listener);

    // Return a convenient unsubscribe handle (clean DX!)
    return () => this.off(eventName, listener);
  }

  off(eventName, listener) {
    const listeners = this.#events.get(eventName);
    if (!listeners) return;
    listeners.delete(listener);
    if (listeners.size === 0) {
      this.#events.delete(eventName); // Prevent empty-key memory bloat
    }
  }

  once(eventName, listener) {
    const wrapper = (...args) => {
      this.off(eventName, wrapper);
      listener(...args);
    };
    return this.on(eventName, wrapper);
  }

  emit(eventName, ...args) {
    const listeners = this.#events.get(eventName);
    if (!listeners) return false;
    // Snapshot into an array so listeners calling off() during emit don't skip siblings!
    for (const listener of [...listeners]) {
      listener(...args);
    }
    return true;
  }
}

const bus = new EventEmitter();
const unsub = bus.on("login", (user) => console.log(`Welcome, ${user}`));
bus.once("login", () => console.log("First-time login bonus!"));
bus.emit("login", "Ananya");
unsub();
```

### Under the Hood / How It Works

- **Why `Map<string, Set<Function>>`?**
  - `Map` avoids prototype collisions (e.g., an event named `"toString"` or `"constructor"`).
  - `Set` gives $O(1)$ `add`/`delete` and automatically prevents duplicate subscriptions of the exact same listener.
- **Why `[...listeners]` snapshot in `emit()`?** If a `once` listener unsubscribes itself during `emit()`, iterating over a snapshot guarantees every remaining listener still fires cleanly.

### Interview Quick-Check

> **Q:** Why should `emit()` iterate over a shallow copy `[...listeners]` instead of the live `Set` directly?
> **A:** If a listener modifies the subscription set during `emit()` (such as a `once()` listener removing itself or adding another listener), iterating a snapshot prevents infinite loops or skipped callbacks.

## Related Ideas

- [[Map vs Object and Set vs Array]] — Why `Map` + `Set` makes EventEmitter $O(1)$ and collision-free
- [[ES6 Classes, Inheritance, and Private Fields]] — Using `#events` to encapsulate internal state
- [[Event Bubbling, Capturing, and Event Delegation]] — Browser DOM events vs custom Pub-Sub emitters
