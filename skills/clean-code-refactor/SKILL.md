---
name: clean-code-refactor
description: Refactor TypeScript and React code for clarity, maintainability, and simpler state flow. Use for requested refactors, dead-code removal, complexity reduction, or React state cleanup; do not apply as a generic review of other languages.
metadata:
  author: stackbase
  version: "1.2.0"
  tags: ["Refactoring", "TypeScript", "React"]
---

# TypeScript and React Refactoring

Preserve behavior and the project's established architecture.

## Abstraction
- No wrappers or pass-through functions unless they add real domain value.
- Do not build a generic framework for a one-off feature; repeating code three times beats abstracting too early.
- Keep types, helpers, and hooks near their use. Share them only when two or more independent features need them.

## Size
Size is a reason to inspect cohesion, not a failure. Look closer at functions over 40 lines, components over 250, and files over 300. Split only when responsibilities, reasons to change, or test boundaries differ, never just to meet a count.

## Control Flow
- Use guard clauses and early returns instead of deep nesting.
- No chained ternaries; use `if`/`else` or a lookup table.
- Prefer a `Record` or `Map` to a long `switch`.
- Compare numbers and strings explicitly (`count > 0`, not `count`).

## React and Types
- Keep state close to where it is used.
- Derive values during render instead of copying props or state into `useState`; use `useMemo` only for expensive work.
- Give each effect one job, and do not chain effects to sync state.
- No `any` or `as unknown as T`; narrow `unknown` with type guards or Zod.

## Before Finishing
Remove unused imports, props, variables, types, and commented-out code. Git keeps the history.
