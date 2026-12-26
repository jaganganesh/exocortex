---
Date: "2026-12-26"
Tags:
  - typescript
  - modules
  - esm
  - tsconfig
Linking Notes:
  - "[[TS 09 - Modules, Declaration Files & Ecosystem]]"
Reference:
  - "TypeScript Handbook — Modules"
---

## Idea

Use `"moduleResolution": "bundler"` for Vite/Webpack/Next.js/Bun and `"module": "NodeNext"` + `"moduleResolution": "NodeNext"` (with `.js` relative extensions) for Node.js ESM. Enable `"verbatimModuleSyntax": true` and use `import type` for type-only imports.

### Syntax & Clean Example

```ts
import type { User } from "./types.js";
export type { User };
```

### Interview Quick-Check

> **Q:** Why does `verbatimModuleSyntax: true` require `import type`?
> **A:** So single-file transpilers know unambiguously which imports to erase without cross-file type analysis.

## Related Ideas

- [[TypeScript Compiler (tsc) and tsconfig.json Essentials]] — Core `tsconfig.json` setup
