---
name: interface-craft
description: >-
  Cross-discipline interface craft, design systems, and audit framework covering colors/tokens,
  typography, layout, surfaces, icons, motion, accessibility, microcopy, Figma/design-to-code,
  visual reverse-engineering, state machines, stress-testing, and variant exploration (sourced from
  jakubkrehel/skills). Use when building, refining, or reviewing screens, components, design tokens,
  or visual hierarchy in Figma, FigCraft, or web apps.
---

# Interface Craft (Jakub Krehel Skills)

Source: `https://github.com/jakubkrehel/skills`

Build and critique interfaces on **evidence and visual mechanics**, not vague taste. Inspect every relevant state (default, hover, focus, active, empty, loading, error, narrow viewport) and adapt fixes to the project's existing stack and design language.

## Workflow

1. **Recon First:** Identify existing tokens, type scale, spacing rhythm, component primitives, and supported viewports before introducing new styles.
2. **Route to the Exact Craft Discipline:** Open 1–3 targeted reference manuals below based on the problem at hand — don't load the whole library at once.
3. **Explore Variants When Direction Is Open:** Use `variant.md` + `variant-picker.md` when presenting 2–4 distinct structural directions instead of repeating one default layout.
4. **Rank Findings by User Impact:** In interface reviews, prioritize contrast/accessibility and broken hierarchy above minor cosmetic polish.

## Complete Craft Reference Library (Read On Demand)

### Reviews, Design-to-Code, Variants & Reverse-Engineering
- Cross-discipline interface review: [better-interface.md](./references/better-interface.md), [interface-review-format.md](./references/interface-review-format.md)
- Diff/PR-scoped interface review: [interface-review.md](./references/interface-review.md), [interface-review-scope.md](./references/interface-review-scope.md), [interface-review-removed-signals.md](./references/interface-review-removed-signals.md)
- Building designs faithfully (including Figma handoff): [build-design.md](./references/build-design.md), [build-design-figma.md](./references/build-design-figma.md)
- Reverse-engineering existing screens & reference images: [explain-interface.md](./references/explain-interface.md), [explain-from-image.md](./references/explain-from-image.md), [explain-find-effect.md](./references/explain-find-effect.md), [explain-read-system.md](./references/explain-read-system.md), [explain-no-browser.md](./references/explain-no-browser.md)
- Distinct UI variant exploration: [variant.md](./references/variant.md), [variant-picker.md](./references/variant-picker.md)
- State machines & interactive switchers: [state-machine.md](./references/state-machine.md), [state-machine-switcher.md](./references/state-machine-switcher.md)
- Edge-case stress testing: [break.md](./references/break.md), [break-scenarios.md](./references/break-scenarios.md)

### Color Systems & Design Tokens
- Overview & reporting: [better-colors.md](./references/better-colors.md), [colors-reporting.md](./references/colors-reporting.md)
- Perceptual palettes, structure & formats: [colors-palette.md](./references/colors-palette.md), [colors-palette-structure.md](./references/colors-palette-structure.md), [colors-formats.md](./references/colors-formats.md)
- Semantic token naming, usage & contrast: [colors-token-naming.md](./references/colors-token-naming.md), [colors-usage.md](./references/colors-usage.md), [colors-contrast.md](./references/colors-contrast.md)

### Typography
- Overview & reporting: [better-typography.md](./references/better-typography.md), [typography-reporting.md](./references/typography-reporting.md)
- Choosing fonts & CSS cheat sheet: [typography-fonts.md](./references/typography-fonts.md), [typography-css-cheat-sheet.md](./references/typography-css-cheat-sheet.md)
- Spacing/sizing, wrapping, variable fonts & a11y: [typography-spacing.md](./references/typography-spacing.md), [typography-wrapping.md](./references/typography-wrapping.md), [typography-variable-fonts.md](./references/typography-variable-fonts.md), [typography-details-a11y.md](./references/typography-details-a11y.md)

### Layout & Visual Polish
- Layout & rhythm: [better-layout.md](./references/better-layout.md), [layout-grouping.md](./references/layout-grouping.md), [layout-spacing.md](./references/layout-spacing.md), [layout-reporting.md](./references/layout-reporting.md)
- Surfaces, depth, borders & icons: [better-ui.md](./references/better-ui.md), [ui-surfaces.md](./references/ui-surfaces.md), [ui-icons.md](./references/ui-icons.md), [ui-reporting.md](./references/ui-reporting.md)

### Motion
- Motion craft & timing: [better-motion.md](./references/better-motion.md), [motion-transitions.md](./references/motion-transitions.md), [motion-enter-exit.md](./references/motion-enter-exit.md), [motion-icon-transitions.md](./references/motion-icon-transitions.md)
- Drag, layout animation, slow-motion & perf: [motion-drag.md](./references/motion-drag.md), [motion-layout-animation.md](./references/motion-layout-animation.md), [motion-slow-motion.md](./references/motion-slow-motion.md), [motion-performance.md](./references/motion-performance.md), [motion-reporting.md](./references/motion-reporting.md)

### Accessibility & UX Writing
- Accessibility deep dives: [better-accessibility.md](./references/better-accessibility.md), [a11y-focus-keyboard.md](./references/a11y-focus-keyboard.md), [a11y-forms.md](./references/a11y-forms.md), [a11y-hit-areas.md](./references/a11y-hit-areas.md), [a11y-motion-zoom.md](./references/a11y-motion-zoom.md), [a11y-screen-readers.md](./references/a11y-screen-readers.md), [a11y-semantics-aria.md](./references/a11y-semantics-aria.md), [a11y-reporting.md](./references/a11y-reporting.md)
- Microcopy & UX writing: [better-writing.md](./references/better-writing.md), [writing-patterns.md](./references/writing-patterns.md), [writing-reporting.md](./references/writing-reporting.md)
