---
Date: "2026-12-26"
Tags:
  - typescript
  - migration
  - jsdoc
  - architecture
Linking Notes:
  - "[[TS 09 - Modules, Declaration Files & Ecosystem]]"
Reference:
  - "TypeScript Handbook — Migrating from JavaScript"
---

## Idea

Migrate bottom-up (leaf utilities first) using `allowJs: true`, `// @ts-check` with JSDoc, then ratchet strict flags (`noImplicitAny` -> `strictNullChecks` -> `strict: true`).

### Syntax & Clean Example

```js
// @ts-check
/**
 * @param {number} price
 * @param {number} [tax=0.1]
 * @returns {number}
 */
export function withTax(price, tax = 0.1) {
  return Number((price * (1 + tax)).toFixed(2));
}
```

### Interview Quick-Check

> **Q:** In what order should you convert files when migrating a JS repo to TS?
> **A:** Bottom-up — leaf utilities and shared models first, then higher-level services and UI.

## Related Ideas

- [[TypeScript Compiler (tsc) and tsconfig.json Essentials]] — Enabling strict flags progressively
