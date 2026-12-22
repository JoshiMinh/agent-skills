---
name: monorepo-reusability
description: Review or refactor JavaScript and TypeScript monorepo boundaries, shared packages, cross-platform code, and workspace dependencies. Use when code is shared across two or more real consumers; do not force a monorepo or extract one-off code.
metadata:
  author: stackbase
  version: "1.2.0"
  tags: ["Monorepo", "Architecture", "Code Sharing"]
---

# Monorepo Reusability

First inspect the existing workspace layout, consumers, build tools, and public APIs.

Extract a shared package only when at least two independent consumers need the same stable behavior. Keep framework-specific code in its app unless sharing gives a clearer API and lower total maintenance.

## Layers
A common StackBase pattern, not a required shape. Each layer imports only from layers below it.

| Layer | Package | Holds |
| :--- | :--- | :--- |
| 3 | `apps/*` | Routes, pages, feature composition |
| 2 | `@<repo>/ui` | UI primitives and design tokens (web: Radix and Tailwind) |
| 2 | `@<repo>/supabase`, `@<repo>/auth` | Typed queries, client factories, auth state |
| 1 | `@<repo>/utils` | Pure logic that runs in browsers, Node, Workers, React Native, and service workers |
| 0 | `@<repo>/types` | Types only: no runtime or platform dependencies |

## Rules
- Shared packages import no Node built-ins outside server-only entry points.
- Put DOM APIs (`window`, `localStorage`) and mobile APIs (`AsyncStorage`, `SecureStore`) behind adapters.
- No circular dependencies between packages or apps.
- Declare entry points in each `package.json` `exports` map; no deep path imports.
- Each package has one responsibility.
- Use `workspace:*` for internal dependencies.
