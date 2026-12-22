---
name: web-extension-auditor
description: Audit Chrome or Firefox WebExtensions for manifest compatibility, permission scope, CSP, content-script isolation, service-worker lifecycle, storage, bundle size, and store readiness. Use for an explicit extension audit or review, not ordinary extension implementation.
metadata:
  author: JoshiMinh
  version: "2.2.0"
  tags: ["WebExtension", "Manifest V3", "Security"]
---

# Web Extension Auditor

Audit extensions for Chromium (MV3) and Firefox (MV2/MV3).

Every PASS must cite inspected source or observed runtime evidence. Use NOT CHECKED when required tooling, a build artifact, browser access, or store metadata is unavailable. Never infer runtime behavior from static code alone.

## 1. Manifest and Permissions
- Request only the permissions a current feature needs.
- Prefer specific host patterns or `activeTab` over `<all_urls>` and `*://*/*`. Put optional features in `optional_permissions` / `optional_host_permissions`, requested on user action.
- Give every `web_accessible_resources` entry a narrow `matches` list, so other sites cannot probe or fingerprint the extension. Never expose the root directory or sensitive scripts.
- In Chromium MV3, use `declarativeNetRequest` instead of blocking `webRequest`.

## 2. Content Scripts
- Mount injected UI in a Shadow Root so styles do not leak either way (WXT: `createShadowRootUi` with `cssInjectionMode: 'ui'`).
- Resolve packaged assets with `runtime.getURL`, never a relative path.
- Keep logic in the isolated world. If page globals are required, add a small `world: 'MAIN'` bridge and validate the origin and payload of every `postMessage`.
- Check for an existing mount node before injecting, so SPA navigation does not duplicate UI.

## 3. Background and Messaging
- A service worker stops after about 30 seconds idle. Keep state in `chrome.storage` or IndexedDB, not globals, and use `chrome.alarms` instead of `setInterval`.
- An `onMessage` listener that responds asynchronously must `return true` synchronously.
- Type cross-context messages as a discriminated union.
- Make authenticated and third-party requests from the background, not from content scripts.

## 4. Bundle Size

| Component | JS budget | Gzipped |
| :--- | :--- | :--- |
| Content script | under 400 KB | under 120 KB |
| Popup | under 800 KB | under 250 KB |
| Options or dashboard | under 2.5 MB | under 700 KB |
| Whole package (zip) | under 15 MB | n/a |

- Build first, then measure each chunk.
- Use named icon imports; avoid full `lodash` and `moment`.
- Keep large datasets and models out of JS chunks; load them on demand.
- Lazy-load settings, dashboards, and other non-critical views.

## 5. Lifecycle and Storage
- Remove every listener, observer, media handler, and timer when its view unmounts or the URL changes.
- `storage.sync`: 100 KB total, 8 KB per item, for preferences. `storage.local`: 10 MB unless `unlimitedStorage`, for caches and UI state. IndexedDB: large structured data.
- Send no user data or page text to a server without opt-in consent.

## 6. CSP and Store Review
- No remote code: no `eval()`, `new Function()`, string timers, or CDN scripts. Bundle WebAssembly locally and declare it in `content_security_policy`.
- The title, description, and permissions must serve one clear purpose.
- Link a privacy policy when personal data, auth tokens, or page content are processed.

## Search Commands
```bash
rg -n "addEventListener" src -g "*.ts" -g "*.tsx"
rg -n -F "eval(" src -g "*.ts" -g "*.tsx"
rg -n -F '"/assets/' src -g "*.ts" -g "*.tsx"
```

## Report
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
