---
name: stackbase-license
description: Review a StackBase repository for license and copyright risk. Reads the root LICENSE, checks proprietary notices, and sorts third-party dependencies into permitted, restricted, and prohibited licenses. Use before a release, when adding a dependency with an unfamiliar license, or for a requested intellectual-property review. Engineering guidance, not legal advice or a security audit.
compatibility: StackBase repository with dependencies installed. npm and Yarn projects need a downloaded license checker.
metadata:
  author: stackbase
  version: "1.3.0"
  updated: "2026-12-22"
  category: compliance
  mode: "report only"
  stack: "pnpm, npm, Yarn"
  tags: "Licensing, Copyright, Dependencies"
  related: "website-audit"
  homepage: "https://joshiminh.github.io/agent-skills/#stackbase-license"
---

# StackBase License Review

This is engineering guidance, not legal advice. Send uncertain, dual-licensed, custom, or weak-copyleft cases to human legal review instead of declaring them permitted or prohibited.

## When to use
A requested license or intellectual-property review of a StackBase repository.

## Rules

### Proprietary code
Read the repository's root `LICENSE` first; it names the holder and the terms. StackBase code is normally proprietary and confidential to **StackBase Inc.** / **TheBase Platforms LLC**. If the `LICENSE` is missing or says something else, report it rather than assuming.

Preserve existing notices, including the root `LICENSE` and documentation. Add a header to new files only when the repository's policy or templates require it, using the holder from `LICENSE` and the year the file is created:

```typescript
/**
 * Copyright © [year] StackBase Inc. All rights reserved.
 * Confidential and proprietary.
 */
```

### Dependency licenses

| Status | Licenses |
| :--- | :--- |
| Permitted | MIT, Apache-2.0, BSD-2-Clause, BSD-3-Clause, ISC, CC0-1.0, Unlicense |
| Prohibited | GPL-2.0, GPL-3.0, AGPL-3.0, SSPL |
| Restricted | LGPL, MPL: only as unmodified, dynamically linked external packages. Vendoring their source needs legal review. |

### Secrets
Report an obvious secret immediately, but leave scanning and remediation to a security review.

## Checks
List licenses after installing dependencies:
- **pnpm:** `pnpm licenses list --prod`, then `pnpm licenses list` to include development ones.
- **npm or Yarn:** `npx license-checker-rseidelsohn --production --summary` (downloads a package, so ask first).
- **Other:** use the project's tooling. Report anything not listed as NOT CHECKED.

## Report
Group dependencies by status, and name each prohibited, restricted, or unknown one with its license and whether it ships in production. List notices that are missing or were changed, and the items that need legal review.
