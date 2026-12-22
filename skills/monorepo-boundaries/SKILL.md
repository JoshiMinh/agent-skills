---
name: monorepo-boundaries
description: Keep a JavaScript or TypeScript monorepo cleanly layered. Decides what belongs in an app or a shared package, finds circular and deep imports, and fixes exports, platform adapters, and workspace dependencies across web, mobile, and extension apps. Use when adding a shared package, moving code between apps, or untangling dependencies. Needs two or more real consumers before extracting anything.
compatibility: JavaScript or TypeScript workspace using pnpm, npm, or Yarn. madge is optional for finding cycles.
metadata:
  author: stackbase
  version: "2.0.1"
  updated: "2026-12-22"
  category: architecture
  mode: "review and refactor"
  stack: "TypeScript, pnpm workspaces"
  tags: "Monorepo, Code Sharing, Dependencies"
  related: "ts-cleanup, stackbase-ui"
  homepage: "https://joshiminh.github.io/agent-skills/#monorepo-boundaries"
---

# Monorepo Boundaries

## When to use
Adding or reviewing a shared package, moving code between apps and packages, or untangling workspace dependencies. First inspect the existing workspace layout, consumers, build tools, and public APIs.

## Rules

### When to share
Extract a shared package only when at least two independent consumers need the same stable behavior. Keep framework-specific code in its app unless sharing gives a clearer API and lower total maintenance.

### Layers
A common StackBase pattern, not a required shape. Each layer imports only from layers below it.

| Layer | Package | Holds |
| :--- | :--- | :--- |
| 3 | `apps/*` | Routes, pages, feature composition |
| 2 | `@<repo>/ui` | UI primitives and design tokens (web: Radix and Tailwind) |
| 2 | `@<repo>/supabase`, `@<repo>/auth` | Typed queries, client factories, auth state |
| 1 | `@<repo>/utils` | Pure logic that runs in browsers, Node, Workers, React Native, and service workers |
| 0 | `@<repo>/types` | Types only: no runtime or platform dependencies |

### Boundaries
- Shared packages import no Node built-ins outside server-only entry points.
- Put DOM APIs (`window`, `localStorage`) and mobile APIs (`AsyncStorage`, `SecureStore`) behind adapters.
- No circular dependencies between packages or apps.
- Declare entry points in each `package.json` `exports` map; no deep path imports.
- Each package has one responsibility.
- Use `workspace:*` for internal dependencies.

## Checks
- Search for imports that reach into another package by relative path or `src/`.
- Compare each package's imports with its declared dependencies.
- Look for cycles with the project's tooling or `madge --circular --extensions "ts,tsx"`. A run that processed 0 files is NOT CHECKED.
- Type-check and build every consumer of a changed package, not only the package.

## Report
List each violation with its file path, the rule it breaks, and the smallest fix. Say which consumers were built and which were NOT CHECKED.
