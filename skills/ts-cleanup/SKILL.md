---
name: ts-cleanup
description: Find and remove waste in TypeScript, JavaScript, and React code. Detects unused files, exports, and dependencies, circular imports, duplicate packages, and broken assets, then simplifies control flow and React state without changing behavior. Use for a codebase health check, pre-release sweep, dead-code removal, or requested refactor. Not for other languages.
compatibility: TypeScript or JavaScript project on Node.js. Uses tsc, knip, and madge, which may need downloading.
metadata:
  author: stackbase
  version: "2.0.1"
  updated: "2026-12-22"
  category: maintenance
  mode: "audit or edit"
  stack: "TypeScript, JavaScript, React"
  tags: "Refactoring, Dead Code, Diagnostics"
  related: "monorepo-boundaries, deploy-check"
  homepage: "https://joshiminh.github.io/agent-skills/#ts-cleanup"
---

# TypeScript Cleanup

Preserve behavior and the project's established architecture.

## When to use
- **Audit** (health check, pre-release sweep, "what is unused?"): run the checks and report. Change nothing.
- **Cleanup** (refactor, remove dead code, simplify): run the checks, change code, then run them again.

## Rules

### Removing code
- Confirm each finding before calling it dead: dynamic imports, framework entry points, config files, and public package exports can look unused.
- Remove unused imports, props, variables, types, and commented-out code. Git keeps the history.

### Abstraction
- No wrappers or pass-through functions unless they add real domain value.
- Do not build a generic framework for a one-off feature; repeating code three times beats abstracting too early.
- Keep types, helpers, and hooks near their use. Share them only when two or more independent features need them.

### Size
Size is a reason to inspect cohesion, not a failure. Look closer at functions over 40 lines, components over 250, and files over 300. Split only when responsibilities, reasons to change, or test boundaries differ, never just to meet a count.

### Control flow
- Use guard clauses and early returns instead of deep nesting.
- No chained ternaries; use `if`/`else` or a lookup table.
- Prefer a `Record` or `Map` to a long `switch`.
- Compare numbers and strings explicitly (`count > 0`, not `count`).

### React and types
- Keep state close to where it is used.
- Derive values during render instead of copying props or state into `useState`; use `useMemo` only for expensive work.
- Give each effect one job, and do not chain effects to sync state.
- No `any` or `as unknown as T`; narrow `unknown` with type guards or Zod.

## Checks
Read `package.json` and the workspace layout first. Prefer the project's own scripts and tools, and ask before adding a dependency or downloading one with `npx`.

### Behavior
Run the type check, tests, and build before changing anything, and note what already fails. Run them again afterwards. If the project has no tests, say that behavior was not verified.

### Types, dead code, and dependencies
Run the installed compiler once per `tsconfig.json`; in a monorepo that means each app and package. Do not use `npx tsc` where TypeScript is not installed, because it downloads an unrelated package.

```bash
pnpm exec tsc --noEmit -p apps/web/tsconfig.json   # npm: npx --no-install tsc
npx knip
```
`knip` reports unused files, exports, types, and dependencies, plus dependencies that are used but not listed. In a monorepo, run it from the workspace root. Expect false positives for scripts run by hand and files loaded by URL, such as service workers.

### Circular imports
```bash
npx madge --circular --extensions "ts,tsx" --ts-config tsconfig.json src
```
Point it at each source root the project has, and keep the quotes, or PowerShell splits the list. A run that processed 0 files is NOT CHECKED, even though it reports no cycles.

### Duplicate packages
```bash
pnpm dedupe --check     # pnpm
npm dedupe --dry-run    # npm
```
Also check that build-only packages are in `devDependencies`, and name any heavy package that a native API could replace.

### Assets
- Search the source for asset references (images, fonts, icons, audio, JSON) and check that each file exists.
- List asset files that nothing references. Check for paths built at runtime before calling one orphaned.

## Report
- **Status:** pass, fail, warning, and not-checked counts. A check that did not run is NOT CHECKED, not a pass.
- **Findings:** dead code, circular imports, dependency problems, and missing or orphaned assets, each with file paths and line numbers.
- **Audit:** recommendations ranked by priority.
- **Cleanup:** what changed, and check results before and after.
