---
name: ui-skills-motion-baseline
description: >-
  Opinionated UI baseline, motion-performance auditing, accessibility & metadata fixes, DESIGN.md
  system creation, interactive canvases, and software presentation frames (sourced from
  ui-skills.com/skills/motion and ibelick/ui-skills). Use when deslopping UI code, enforcing
  compositor-only motion budgets, fixing jank or layout thrashing, auditing accessibility,
  authoring a project DESIGN.md specification, or showcasing software cleanly.
---

# UI Skills — Motion, Baseline & Design Systems

Sources: `https://www.ui-skills.com/skills/motion` • `https://github.com/ibelick/ui-skills`

Enforce a strict, production-grade design-engineering baseline for spacing, typography, accessible primitives, `DESIGN.md` systems, and compositor-only animation performance.

## Core Non-Negotiable Constraints

- **Motion Restraint & Budget:**
  - Never add unsolicited decorative animation; respect `prefers-reduced-motion`; pause off-screen loops.
  - Animate compositor-only properties (`transform`, `opacity`). Never continuously animate layout props (`width`, `height`, `top`, `left`, `margin`, `padding`) or drive motion from `scrollTop`/`scrollY` events.
  - Never interleave DOM layout reads and writes in the same frame; measure once, batch reads before writes.
  - Keep interaction feedback `<= 200ms` with `ease-out` on entrance; never run unbounded `requestAnimationFrame` loops.
- **UI Baseline & Components:**
  - Use accessible headless primitives (`Base UI`, `Radix`, `React Aria`) for keyboard/focus behavior — never mix primitive systems in one interaction surface and never rebuild focus traps by hand.
  - Icon-only buttons MUST have `aria-label`; destructive actions MUST use `AlertDialog`; never block paste in inputs.
  - Use `h-dvh` (not `h-screen`), respect `safe-area-inset`, show errors next to the action, use structural skeletons for loading.
  - Typography: `text-balance` for headings, `text-pretty` for body, `tabular-nums` for data, `truncate`/`line-clamp` in dense lists.
- **Audit Format:** Report exact violating line/snippet, one-sentence impact, and concrete code fix within the existing stack.

## Complete Reference Library (Read On Demand)

- UI Skills overview & fast deslop baseline: [ui-skills-root.md](./references/ui-skills-root.md), [baseline-ui.md](./references/baseline-ui.md)
- Motion performance & jank audit (9 priority categories): [fixing-motion-performance.md](./references/fixing-motion-performance.md)
- Accessibility & metadata audits: [fixing-accessibility.md](./references/fixing-accessibility.md), [fixing-metadata.md](./references/fixing-metadata.md)
- Structured UI improvement workflow: [improve-ui.md](./references/improve-ui.md), [improve-ui-plan-template.md](./references/improve-ui-plan-template.md)
- Design system `DESIGN.md` creation & exemplar: [create-design-md.md](./references/create-design-md.md), [DESIGN-exemplar.md](./references/DESIGN-exemplar.md)
- Component/visual canvases & software presentation: [component-canvas.md](./references/component-canvas.md), [create-canvas.md](./references/create-canvas.md), [device-frames.md](./references/device-frames.md), [photographing-software.md](./references/photographing-software.md), [filming-software.md](./references/filming-software.md)
