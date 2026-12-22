---
name: stackbase-ui
description: Build or review web UI in StackBase apps so it looks consistent and deliberate. Covers shared components, theme tokens, media layouts, motion, loading and empty states, focus visibility, and patterns that make an interface look generated. Use when adding or restyling a page or component in a StackBase repository. Not for Android or backend work.
compatibility: StackBase web app using React and Tailwind CSS. Visual checks need a browser.
metadata:
  author: stackbase
  version: "1.0.0"
  updated: "2026-12-22"
  category: design
  mode: "build and review"
  stack: "React, Tailwind CSS, shadcn/ui"
  tags: "UI, Design System, Accessibility"
  related: "monorepo-boundaries, website-audit"
  homepage: "https://joshiminh.github.io/agent-skills/#stackbase-ui"
---

# StackBase UI

## When to use
Adding or changing components, pages, or styles in a StackBase web app. Read the project's `AGENTS.md` first: it owns the colors, theme modes, and component list, and it wins over this file.

## Rules

### Components
- Reuse the shared UI package or `components/ui` before building a control.
- If a file there only re-exports a design-system package, change the primitive's style in that package, not in the app.
- Never rebuild buttons, dialogs, inputs, or dropdowns from `<div>`s with click handlers.

### Color
- Use semantic tokens (`bg-background`, `bg-card`, `text-primary`, `border-border`). No hex values or default palette classes such as `bg-slate-900`.
- Each app keeps its own theme. Do not copy colors from another app.
- Support only the theme modes the app already has. When tokens switch per mode, do not write `dark:` color pairs.
- Text on a primary fill meets 4.5:1. Destructive actions never share the brand color.

### Layout
- Fix media ratios: posters `aspect-[2/3]`, products `aspect-square` or `aspect-[4/3]`, banners `aspect-[16/9]`.
- Media cards: `rounded-xl`, `border-border/40`, `overflow-hidden`.
- Fluid containers (`w-full max-w-7xl mx-auto px-4 sm:px-6 lg:px-8`), never fixed pixel widths for page layout.
- Grids step up with the breakpoints.

### Motion
- Use the app's keyframes before adding one.
- Ease with `cubic-bezier(0.16, 1, 0.3, 1)`. Hover zoom on media stays small (`scale-105`).
- Honor `prefers-reduced-motion`.

### Avoid
- Multi-color gradients. A gradient is only a single-color vignette that keeps text readable over media.
- Blur and translucency anywhere but small overlays on media.
- A list or detail page without a loading skeleton and an empty state.
- Removing focus outlines without a visible `focus-visible` replacement.

## Checks
- Run the project's design and lint scripts (`design:check`, `lint`) when they exist.
- View the changed page in a browser at a phone and a desktop width, in each theme mode the app has.
- Trigger the loading, empty, and error states.

## Report
List what changed and which checks ran. Mark anything not viewed in a browser as NOT CHECKED.
