---
name: stackbase-license
description: Review StackBase repositories for project copyright policy and third-party dependency license risk. Use for requested license or intellectual-property reviews; do not treat the skill as legal advice or as a general security audit.
metadata:
  author: stackbase
  version: "1.2.0"
  tags: ["Licensing", "Compliance", "Intellectual Property"]
---

# StackBase License Review

This is engineering guidance, not legal advice. Send uncertain, dual-licensed, custom, or weak-copyleft cases to human legal review instead of declaring them permitted or prohibited.

## Proprietary Code
Code in StackBase repositories (`WatchBase`, `RateBase`, `TaskBase`, `MarkBase`, `WriteBase`) is proprietary and confidential to **StackBase Inc.** / **TheBase Platforms LLC**.

Preserve existing notices, including the root `LICENSE` and documentation. Add a header to new files only when the repository's policy or templates require it, using the year the file is created:

```typescript
/**
 * Copyright © [year] StackBase Inc. All rights reserved.
 * Confidential and proprietary.
 */
```

## Dependency Licenses
List them after installing dependencies:
- **pnpm:** `pnpm licenses list --prod`, then `pnpm licenses list` to include development ones.
- **npm or Yarn:** `npx license-checker-rseidelsohn --production --summary` (downloads a package, so ask first).
- **Other:** use the project's tooling. Report anything not listed as NOT CHECKED.

| Status | Licenses |
| :--- | :--- |
| Permitted | MIT, Apache-2.0, BSD-2-Clause, BSD-3-Clause, ISC, CC0-1.0, Unlicense |
| Prohibited | GPL-2.0, GPL-3.0, AGPL-3.0, SSPL |
| Restricted | LGPL, MPL: only as unmodified, dynamically linked external packages. Vendoring their source needs legal review. |

## Secrets
Report an obvious secret immediately, but leave scanning and remediation to a security review.
