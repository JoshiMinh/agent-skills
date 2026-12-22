---
name: extension-audit
description: Audit a Chrome or Firefox browser extension before release. Covers manifest and permission scope, content-script isolation, service-worker lifecycle and messaging, bundle size, storage and memory leaks, CSP, and store review rules, with evidence for every result. Use for a requested extension audit, a store rejection, or a pre-submission check, not for ordinary feature work.
compatibility: WebExtension source (Manifest V3, or V2 on Firefox) and ripgrep. Runtime checks need a built extension and a browser.
metadata:
  author: JoshiMinh
  version: "3.0.0"
  updated: "2026-12-22"
  category: audit
  mode: "report only"
  stack: "Chrome MV3, Firefox, WXT"
  tags: "Browser Extension, Security, Performance"
  related: "website-audit"
  homepage: "https://joshiminh.github.io/agent-skills/#extension-audit"
---

# Web Extension Audit

## When to use
An explicit audit or review of a Chromium (MV3) or Firefox (MV2/MV3) extension.

## Rules

### 1. Manifest and permissions
- Request only the permissions a current feature needs.
- Prefer specific host patterns or `activeTab` over `<all_urls>` and `*://*/*`. Put optional features in `optional_permissions` / `optional_host_permissions`, requested on user action.
- Give every `web_accessible_resources` entry a narrow `matches` list, so other sites cannot probe or fingerprint the extension. Never expose the root directory or sensitive scripts.
- In Chromium MV3, use `declarativeNetRequest` instead of blocking `webRequest`.

### 2. Content scripts
- Mount injected UI in a Shadow Root so styles do not leak either way (WXT: `createShadowRootUi` with `cssInjectionMode: 'ui'`).
- Resolve packaged assets with `runtime.getURL`, never a relative path.
- Keep logic in the isolated world. If page globals are required, add a small `world: 'MAIN'` bridge and validate the origin and payload of every `postMessage`.
- Check for an existing mount node before injecting, so SPA navigation does not duplicate UI.

### 3. Background and messaging
- A service worker stops after about 30 seconds idle. Keep state in `chrome.storage` or IndexedDB, not globals, and use `chrome.alarms` instead of `setInterval`.
- An `onMessage` listener that responds asynchronously must `return true` synchronously.
- Type cross-context messages as a discriminated union.
- Make authenticated and third-party requests from the background, not from content scripts.

### 4. Bundle size

| Component | JS budget | Gzipped |
| :--- | :--- | :--- |
| Content script | under 400 KB | under 120 KB |
| Popup | under 800 KB | under 250 KB |
| Options or dashboard | under 2.5 MB | under 700 KB |
| Whole package (zip) | under 15 MB | n/a |

- Use named icon imports; avoid full `lodash` and `moment`.
- Keep large datasets and models out of JS chunks; load them on demand.
- Lazy-load settings, dashboards, and other non-critical views.

### 5. Lifecycle and storage
- Remove every listener, observer, media handler, and timer when its view unmounts or the URL changes.
- `storage.sync`: 100 KB total, 8 KB per item, for preferences. `storage.local`: 10 MB unless `unlimitedStorage`, for caches and UI state. IndexedDB: large structured data.
- Send no user data or page text to a server without opt-in consent.

### 6. CSP and store review
- No remote code: no `eval()`, `new Function()`, string timers, or CDN scripts. Bundle WebAssembly locally and declare it in `content_security_policy`.
- The title, description, and permissions must serve one clear purpose.
- Link a privacy policy when personal data, auth tokens, or page content are processed.

## Checks
Build first, then measure each chunk.

```bash
rg -n "addEventListener" src -g "*.ts" -g "*.tsx"
rg -n -F "eval(" src -g "*.ts" -g "*.tsx"
rg -n -F '"/assets/' src -g "*.ts" -g "*.tsx"
```

## Report
Every PASS must cite inspected source or observed runtime evidence. Use NOT CHECKED when required tooling, a build artifact, browser access, or store metadata is unavailable. Never infer runtime behavior from static code alone.

Open with the number of checks passed, warned, failed, and not checked. Then report each applicable check:

```text
[PASS | WARN | FAIL | NOT CHECKED] Check name
  Evidence: path#line or observed behavior; for NOT CHECKED, what was missing
  Fix: (WARN and FAIL only) a code or config snippet
```

End with fixes ranked by priority:
- **P0:** store rejection or broken behavior (remote code, unjustified `<all_urls>`, lost async responses, styles breaking host sites).
- **P1:** over budget, leaked listeners, broken asset paths.
- **P2:** optional improvements.
