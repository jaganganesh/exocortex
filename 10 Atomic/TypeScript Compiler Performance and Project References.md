---
Date: "2026-12-26"
Tags:
  - typescript
  - performance
  - tsc
  - monorepo
Linking Notes:
  - "[[TS 10 - Patterns, Performance & Interview Challenges]]"
Reference:
  - "TypeScript Performance Wiki"
---

## Idea

Speed up large TS repos with `interface extends` over `&`, explicit exported return types, `skipLibCheck`, `incremental`, Project References (`tsc -b`), and profiling via `tsc --noEmit --extendedDiagnostics` / `--generateTrace`.

### Syntax & Clean Example

```bash
npx tsc --noEmit --extendedDiagnostics
npx tsc --noEmit --generateTrace ./ts-trace
```

### Interview Quick-Check

> **Q:** How do you pinpoint slow types in a large TS monorepo?
> **A:** Run `tsc --noEmit --extendedDiagnostics` and `--generateTrace` to generate a flamegraph of slow type instantiations.

## Related Ideas

- [[TypeScript Compiler (tsc) and tsconfig.json Essentials]] — `skipLibCheck` and `incremental`
