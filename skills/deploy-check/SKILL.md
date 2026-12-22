---
name: deploy-check
description: Verify that a Next.js app is ready to deploy to Vercel or Netlify. Checks the lockfile, type check and production build, required environment variable names, static and dynamic rendering, bundle size, and host config. Use before promoting a release, or when a deployment build fails. Reports only and never deploys.
compatibility: Next.js project with Node.js and its package manager. Installing dependencies needs network access.
metadata:
  author: JoshiMinh
  version: "1.0.0"
  updated: "2026-12-22"
  category: deployment
  mode: "report only"
  stack: "Next.js, Vercel, Netlify"
  tags: "Deployment, Build, Diagnostics"
  related: "ts-cleanup, website-audit"
  homepage: "https://joshiminh.github.io/agent-skills/#deploy-check"
---

# Next.js Deploy Check

## When to use
Before promoting changes, or when a deployment build fails. Read `package.json`, `next.config.*`, and the host's config file first.

## Rules
- Never deploy, promote, or change host settings or environment variables unless asked.
- Never print the value of an environment variable; report only whether the name is set.
- Server keys (service-role keys, database URLs, payment secrets) never carry the `NEXT_PUBLIC_` prefix.
- Node and package-manager versions match `engines` and `packageManager`, and the host uses the same ones.
- Compare size limits with the host's current documentation, not a remembered number.

## Checks
Run with the project's own package manager and scripts.

1. **Lockfile:** `pnpm install --frozen-lockfile` or `npm ci`.
2. **Types and build:** the project's type check, then its production build. A failed build stops the check.
3. **Environment variables:** every name the code reads exists for the target environment.
4. **Rendering:** in the build output, authenticated and per-request routes are dynamic, and public pages that should be static are.
5. **Size:** large first-load JavaScript, and heavy imports in middleware or proxy files.
6. **Config:** remote image hosts, redirects, rewrites, and security headers match what the app uses.
7. **Project doctor:** run it if `package.json` already has a script for one; ask before downloading a tool.

## Report
Open with READY, NOT READY, or NOT VERIFIED. Then list each check as PASS, WARN, FAIL, or NOT CHECKED, with the evidence and a fix. A build that did not run means NOT VERIFIED.
