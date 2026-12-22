---
name: codebase-doctor
description: Diagnose JavaScript and TypeScript codebase health - unused files, exports, and dependencies, circular imports, duplicate packages, and broken or orphaned assets. Use for a requested health audit or pre-release sweep; it reports findings rather than refactoring code.
metadata:
  author: JoshiMinh
  version: "1.1.0"
  tags: ["Diagnostics", "Dead Code", "Dependencies"]
---

# Codebase Doctor — Health & Dead Code Diagnostic

Report what is wrong and where. Change or delete code only when the user asks; for the cleanup itself, use `clean-code-refactor`.

Read `package.json` and the workspace layout first. Prefer tools the project already has, and ask before adding a dependency or downloading one with `npx`.

## Diagnostic Procedures

### 1. Types, Dead Code, and Dependencies
```bash
npx tsc --noEmit
npx knip
```
`knip` reports unused files, exports, types, and dependencies, plus dependencies that are used but not listed. In a monorepo, run it from the workspace root.

Confirm each finding before reporting it as dead: dynamic imports, framework entry points, config files, and public package exports can look unused.

### 2. Circular Imports
```bash
npx madge --circular --extensions ts,tsx --ts-config tsconfig.json src
```
Point it at each source root the project has.

### 3. Duplicate Packages
```bash
pnpm dedupe --check     # pnpm
npm dedupe --dry-run    # npm
```
Also check that build-only packages are in `devDependencies`, and name any heavy package that a native API could replace.

### 4. Assets
- Search the source for asset references (images, fonts, icons, audio, JSON) and check that each file exists.
- List asset files that nothing references. Check for paths built at runtime before calling one orphaned.

## Report Format
- **Status Summary:** Pass, fail, warning, and not-checked counts. A check that did not run is NOT CHECKED, not a pass.
- **Dead Code / Unused Exports:** File paths and line numbers.
- **Circular Dependencies:** Each import cycle.
- **Dependencies:** Unused, unlisted, and duplicated packages.
- **Asset Integrity:** Missing and orphaned asset paths.
- **Actionable Recommendations:** Ranked by priority.
