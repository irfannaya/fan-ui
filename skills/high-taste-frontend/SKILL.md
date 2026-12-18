---
name: high-taste-frontend
description: >-
  High-taste frontend design, editorial layout variance, compounding micro-polish details,
  shadcn/UI & React component composition patterns, React View Transitions, design system
  extraction, visual textures (grainy gradients, dither skeletons), website cloning, and
  conversion-ready copywriting (sourced from julianromli/ai-skills). Use when building landing
  pages, marketing sites, bespoke web apps, or polishing visual details that make an interface feel
  hand-crafted rather than template-generated.
---

# High-Taste Frontend, Systems & Editorial Polish

Source: `https://github.com/julianromli/ai-skills`

Break standard LLM layout convergence (repetitive 2-column hero clones, cramped 6-line wrapped headings, gappy bento grids, flat lifeless borders) by combining bold editorial structure, clean component composition, and compounding micro-craft details.

## Core Compounding Details

1. **Break Default Layout Convergence:** Deliberately vary hero architecture, grid asymmetry, section pacing (`py-24` to `py-40` chapter rhythm), and purposeful display/body typography pairing rather than repeating the first generic SaaS template.
2. **2-Line Hero Headline Discipline:** Give headlines adequate container width and tight tracking so display typography hits cleanly in 1–3 crisp lines instead of wrapping into an awkward narrow column.
3. **Concentric Border Radius:** Always enforce `outerRadius = innerRadius + padding` across nested cards, pills, images, and inputs.
4. **Optical Alignment & Layered Depth:** Optically center asymmetric icons/buttons; prefer layered transparent `box-shadow` elevation over heavy flat borders; add subtle hairline outlines on photos/media so dark images don't bleed into dark backgrounds.
5. **Tactile Micro-Interactions:** Prefer interruptible CSS transitions over rigid keyframes for interactive states; split & stagger semantic enter elements (~80–100ms); keep exits subtler than enters; swap contextual icons cleanly (`scale: 0.25 -> 1`, `opacity: 0 -> 1`, `blur: 4px -> 0px`, zero bounce).
6. **Clean Component Architecture:** Favor compound components and explicit variants over boolean-prop explosion; pair shadcn/UI cleanly with Base UI or Radix primitives without mixing systems.

## Complete Reference Library (Read On Demand)

### Routing, Aesthetic Craft & Layout Variance
- Proactive design-engineer routing philosophy: [design-engineer-router.md](./references/design-engineer-router.md)
- Compounding micro-polish manual: [make-interfaces-feel-better.md](./references/make-interfaces-feel-better.md), [mifb-surfaces.md](./references/mifb-surfaces.md), [mifb-typography.md](./references/mifb-typography.md), [mifb-animations.md](./references/mifb-animations.md), [mifb-performance.md](./references/mifb-performance.md)
- Editorial Awwwards-grade layout variance & anti-convergence: [gpt-tasteskill.md](./references/gpt-tasteskill.md)
- Frontend aesthetic craft & UX guidelines: [frontend-design.md](./references/frontend-design.md), [frontend-skill.md](./references/frontend-skill.md), [ui-ux-pro-max.md](./references/ui-ux-pro-max.md), [web-design-guidelines.md](./references/web-design-guidelines.md)
- Cloning reference websites & collapsible sidebar craft: [clone-website.md](./references/clone-website.md), [collapsible-sidebar.md](./references/collapsible-sidebar.md)
- Conversion-focused landing page copywriting: [landing-page-copywriter.md](./references/landing-page-copywriter.md)

### Design Systems, Shadcn & Component Composition
- Extracting design systems from existing codebases: [design-system-from-codebase.md](./references/design-system-from-codebase.md)
- Shadcn/UI mastery & rules: [shadcn.md](./references/shadcn.md), [shadcn-cli.md](./references/shadcn-cli.md), [shadcn-customization.md](./references/shadcn-customization.md), [shadcn-base-vs-radix.md](./references/shadcn-base-vs-radix.md), [shadcn-composition.md](./references/shadcn-composition.md), [shadcn-forms.md](./references/shadcn-forms.md), [shadcn-icons.md](./references/shadcn-icons.md), [shadcn-styling.md](./references/shadcn-styling.md)
- Scalable React composition patterns: [composition-patterns.md](./references/composition-patterns.md), [comp-avoid-boolean-props.md](./references/comp-avoid-boolean-props.md), [comp-compound-components.md](./references/comp-compound-components.md), [comp-children-over-render-props.md](./references/comp-children-over-render-props.md), [comp-explicit-variants.md](./references/comp-explicit-variants.md), [comp-state-context-interface.md](./references/comp-state-context-interface.md), [comp-state-decouple.md](./references/comp-state-decouple.md), [comp-state-lift.md](./references/comp-state-lift.md)

### View Transitions & Bespoke Visual Textures
- React View Transitions: [react-view-transitions.md](./references/react-view-transitions.md), [rvt-css-recipes.md](./references/rvt-css-recipes.md), [rvt-implementation.md](./references/rvt-implementation.md), [rvt-nextjs.md](./references/rvt-nextjs.md), [rvt-patterns.md](./references/rvt-patterns.md)
- Visual textures & loading craft: [grainy-gradient.md](./references/grainy-gradient.md), [skeleton-dither.md](./references/skeleton-dither.md)
