---
Date: "2026-12-26"
Tags:
  - javascript
  - modules
  - esm
  - commonjs
Linking Notes:
  - "[[JS 07 - Modern ES6+ Syntax & Modules]]"
Reference:
  - "MDN Web Docs — JavaScript Modules"
  - "Node.js Modules Documentation"
---

## Idea

**ES Modules (`import` / `export`)** are the official, universal JavaScript module standard for both browsers and modern Node.js. **CommonJS (`require` / `module.exports`)** is the legacy synchronous module system created for Node.js.

| Feature               | ES Modules (ESM)                           | CommonJS (CJS)                               |
| :-------------------- | :----------------------------------------- | :------------------------------------------- |
| **Syntax**            | `import` / `export`                        | `require()` / `module.exports`               |
| **Loading**           | **Static & Async** (parsed before running) | **Dynamic & Synchronous** (runtime)          |
| **Bindings**          | **Live read-only bindings**                | **Copied values** (snapshot at require time) |
| **Tree-shaking**      | **Yes** (bundlers drop unused exports)     | Very limited                                 |
| **Strict mode**       | Always on automatically                    | Opt-in (`"use strict"`)                      |
| **Top-level `await`** | Supported                                  | Not supported                                |

### Syntax & Clean Example

```js
// --- math.js (Named exports — preferred for tree-shaking & refactorability) ---
export const PI = 3.14159;
export function clamp(val, min, max) {
  return Math.min(Math.max(val, min), max);
}

// --- app.js ---
// Static import (hoisted, analyzed at build time)
// import { clamp, PI } from "./math.js";

// Dynamic import() — lazy-load heavy modules ONLY when needed (code splitting!)
async function loadChartModule() {
  const { renderChart } = await import("./chart.js");
  return renderChart;
}
```

### Under the Hood / How It Works

- **Live bindings:** In ESM, if `counter.js` exports `let count = 0` and provides `increment()`, importing `count` in another file sees the updated value live (though the importer cannot reassign `count` directly).
- **Singleton caching:** Both ESM and CJS evaluate a module's top-level code **only once** and cache its exports across all importers.

### Common Pitfalls & Interview Traps

- **Named vs Default exports:** Prefer **named exports** (`export function foo()`) — they enforce consistent naming across files, improve IDE auto-imports, and enable cleaner tree-shaking.
- **Circular dependencies:** Both ESM and CJS allow them, but accessing an uninitialized `const`/`class` across a cycle triggers a TDZ `ReferenceError`. Extract shared types/helpers into a third leaf module to break cycles.

### Interview Quick-Check

> **Q:** Why can bundlers like Vite/Webpack tree-shake ES Modules much better than CommonJS?
> **A:** ESM `import`/`export` statements are **static** (top-level only, fixed string paths), so bundlers can determine exactly which exports are unused at build time without executing code. CommonJS `require()` is dynamic and can be called inside conditionals or computed strings.

## Related Ideas

- [[Strict Mode and Defensive JavaScript]] — ESM runs in strict mode automatically
- [[Async and Await - Clean Asynchronous Flow]] — Top-level `await` and dynamic `import()`
- [[IIFE, Default Parameters, and Rest Arguments]] — How modules replaced IIFE encapsulation
