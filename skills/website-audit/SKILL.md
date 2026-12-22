---
name: website-audit
description: Audit a website for accessibility (WCAG 2.2 AA), privacy and cookie consent, consumer disclosures, and security headers, backed by source and live-browser evidence. Use before a public launch, after adding analytics, accounts, or payments, or for a requested compliance review. Flags legal questions for review rather than deciding them. Not for ordinary UI work.
compatibility: Website source and ripgrep. Live checks need a running URL and a browser.
metadata:
  author: JoshiMinh
  version: "3.0.0"
  updated: "2026-12-22"
  category: audit
  mode: "report only"
  stack: "HTML, HTTP headers, Google Consent Mode v2"
  tags: "Accessibility, Privacy, Security"
  related: "extension-audit, stackbase-ui"
  homepage: "https://joshiminh.github.io/agent-skills/#website-audit"
---

# Website Audit

## When to use
An explicit compliance review covering accessibility (WCAG 2.2 AA), privacy (GDPR, CCPA/CPRA, ePrivacy), consumer disclosures, and security headers. Skip rules that do not apply: a free site with no accounts does not need a refund policy.

## Rules

### 1. Accessibility
- **Contrast (1.4.3, 1.4.11):** 4.5:1 for normal text; 3:1 for large text (24px, or 18.66px bold), UI components, and focus indicators.
- **Images (1.1.1):** meaningful images have descriptive `alt`; decorative ones have `alt=""`.
- **Keyboard (2.1.1, 2.1.2):** every control works by keyboard with no traps. Modals trap focus while open and release it on close.
- **Focus (2.4.7, 2.4.11):** never remove the outline without a visible replacement. A focused element must not be entirely hidden by sticky headers or banners.
- **Skip link (2.4.1):** offer one past long navigation.
- **Names and links (2.4.4, 4.1.2):** icon-only buttons have accessible names; link text is meaningful out of context.
- **Target size (2.5.8):** at least 24x24px; 44x44px is better on mobile.
- **Structure (1.3.1):** use landmarks and do not skip heading levels.

### 2. Privacy
- **Policy:** linked from every page, naming the controller, data categories, legal basis, retention, sharing and subprocessors, and user rights.
- **Minimization:** forms ask only for what is needed and mark optional fields.
- **Consent:** non-essential cookies, analytics, pixels, and session recording stay off until the user opts in. No pre-ticked boxes; rejecting is as easy as accepting.
- **Google Consent Mode v2:** default `ad_storage`, `ad_user_data`, `ad_personalization`, and `analytics_storage` to `'denied'` before gtag or GTM loads.
- **Leaks:** no emails, tokens, or passwords in URLs.
- **Sign-up:** link the policy, and do not bundle newsletter consent into account creation.
- **Embeds:** use privacy modes (such as `youtube-nocookie.com`) or click-to-load, and sandbox iframes where possible.

### 3. Consumer trust
- **Terms:** required with accounts, payments, or user uploads; cover acceptable use, termination, IP, and liability.
- **Refunds:** for paid offers, state eligibility, withdrawal rights (14 days in the EU), cancellation, renewal, and timelines.
- **Identity:** commercial sites show the legal name, address, contact, and registration or VAT number where required.
- **Honesty:** no unsupported claims, fake reviews, undisclosed endorsements, fake countdowns, or pre-selected add-ons.

### 4. Security headers

| Header | Recommended value |
| :--- | :--- |
| `Content-Security-Policy` | `default-src 'self'; script-src 'self' 'nonce-{random}'; object-src 'none'; base-uri 'self'; frame-ancestors 'self'` |
| `Strict-Transport-Security` | `max-age=63072000; includeSubDomains; preload` |
| `X-Frame-Options` | `DENY` or `SAMEORIGIN` |
| `X-Content-Type-Options` | `nosniff` |
| `Referrer-Policy` | `strict-origin-when-cross-origin` |
| `Permissions-Policy` | `camera=(), microphone=(), geolocation=()` |

Use a new nonce per response, or script hashes on static pages. Report `'unsafe-inline'` in `script-src` as a WARN. Add the third-party origins the site needs.

## Checks
Combine source review with a live browser check.

```bash
rg -n "<button" -g "*.tsx"
rg -n "<img|<Image" -g "*.tsx"
rg -n "outline-none" -g "*.tsx"
```

## Report
Every PASS must cite inspected source or observed browser or network evidence. Use NOT CHECKED when live behavior, jurisdiction, policy text, or deployment headers cannot be verified. Label legal interpretations as items for review, not legal advice.

Open with the number of checks passed, warned, failed, and not checked. Then report each applicable check:

```text
[PASS | WARN | FAIL | NOT CHECKED] Check name (WCAG or legal reference)
  Evidence: path#line, URL, or observed behavior; for NOT CHECKED, what was missing
  Fix: (WARN and FAIL only) a code or config snippet
```

End with fixes ranked by priority:
- **P0:** access blockers, tracking before consent, clickjacking exposure.
- **P1:** missing labels or ARIA states, missing terms for paid features.
- **P2:** optional improvements.
