---
name: emil-motion-design-eng
description: >-
  Emil Kowalski's complete design-engineering, motion choreography, tactile interaction, and UI
  polish system (sourced from emilkowal.ski/skill, aiforui.dev, and emilkowalski/skills). Use when
  designing or refining interactive components, springs, popovers, drawers, gestures, mobile-native
  feel, Expo/Swift animations, Sonner toasts, choosing UI libraries, prototypes with variant
  switchers, stress-testing UI edge cases, or removing excess motion.
---

# Emil Kowalski Design Engineering & Motion Craft

Sources: `https://emilkowal.ski/skill` • `https://aiforui.dev/` • `https://github.com/emilkowalski/skills`

Great interfaces feel inevitable because **unseen details compound**. Never animate just to look busy; animate to clarify spatial continuity, physical responsiveness, and state change — and strip motion where it slows repeat users down.

## High-Signal Craft Cheatsheet

- **Snappy Responsiveness:** Press feedback with `transform: scale(0.97)` on `:active`; dropdowns/popovers use `ease-out` under `200–300ms` (never `ease-in` on entrance).
- **Spatial Origin:** Set `transform-origin` at the triggering element for popovers/menus (keep dialogs centered).
- **Soft Polish:** Add subtle `filter: blur(2px)` (keep animated blur `< 20px`) during quick state swaps when motion feels harsh; use multi-stop eased gradients to prevent hard fade lines.
- **Stable Typography & Layout:** Tight tracking (`-0.02em`) on large headings, `max-width: 65ch` on body copy, `font-variant-numeric: tabular-nums` for dynamic numbers, `flex-shrink: 0` on avatars/icons, `Intl.PluralRules` for counts, absolute dates after 1 week.
- **60/120fps Compositor Discipline:** Animate `transform`/`opacity` only, never `transition: all`, virtualize long lists, write per-frame drag updates to `ref.current.style` instead of React state, add `will-change: transform` only when needed.
- **Review Output Format:** When reviewing UI or animation code, always return a markdown table with **`| Before | After | Why |`**.

## Complete Reference Library (Read On Demand)

### Cheatsheets, Routing & Core Philosophy
- Routing & library choice: [ask-emil.md](./references/ask-emil.md), [pick-ui-library.md](./references/pick-ui-library.md)
- Quick UI & performance cheatsheets: [ui-cheatsheet.md](./references/ui-cheatsheet.md), [performance-cheatsheet.md](./references/performance-cheatsheet.md)
- Core design engineering & taste: [emil-design-eng.md](./references/emil-design-eng.md), [learn-taste.md](./references/learn-taste.md)

### Motion, Choreography, Gestures & Platforms
- Translate vague motion requests into specs: [animation-vocabulary.md](./references/animation-vocabulary.md)
- Single-element animations & recipes: [animate.md](./references/animate.md), [animate-recipes.md](./references/animate-recipes.md)
- Multi-element choreography & layout lists: [choreograph.md](./references/choreograph.md), [choreograph-recipes.md](./references/choreograph-recipes.md)
- Apple-grade springs, Swift & sheets: [apple-design.md](./references/apple-design.md), [write-swift.md](./references/write-swift.md)
- Drag, swipe & velocity gestures: [gestures.md](./references/gestures.md)
- Mobile-native feel & Expo animations: [mobile-native.md](./references/mobile-native.md), [animate-expo.md](./references/animate-expo.md), [animate-expo-recipes.md](./references/animate-expo-recipes.md)
- Sonner toast patterns & API: [ask-sonner.md](./references/ask-sonner.md), [ask-sonner-api.md](./references/ask-sonner-api.md)

### Audits, Prototyping & Restraint
- Build 3–5 interactive UI variants behind a picker: [prototype.md](./references/prototype.md), [prototype-picker.md](./references/prototype-picker.md)
- Stress-test UI with worst-case data & states: [break-ui.md](./references/break-ui.md), [break-ui-catalog.md](./references/break-ui-catalog.md)
- Performance audit: [animation-performance.md](./references/animation-performance.md)
- Whole-app animation audit & improvement plan: [improve-animations.md](./references/improve-animations.md), [improve-animations-audit.md](./references/improve-animations-audit.md), [improve-animations-plan.md](./references/improve-animations-plan.md)
- Review, discover or strip animations: [review-animations.md](./references/review-animations.md), [review-animations-standards.md](./references/review-animations-standards.md), [find-animation-opportunities.md](./references/find-animation-opportunities.md), [remove-animations.md](./references/remove-animations.md)
