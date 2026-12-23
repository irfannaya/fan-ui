---
name: anti-slop-design
description: >-
  Anti-Slop filter for UI visuals, graphic design, layout/mobile, copywriting, accessibility/WCAG,
  and code cleanliness (sourced from miqdadbadjuber/anti-slop). Use whenever designing, generating,
  or auditing a website, app interface, landing page, poster copy, design system, or responsive
  layout to strip generic AI defaults and apply the Purpose Test before delivery.
---

# Anti-Slop Design Filter

Source: `https://github.com/miqdadbadjuber/anti-slop`

Anti-slop is a **filter**, not a fixed aesthetic style guide: it removes generic AI tells across visuals, copy, mobile layout, accessibility, and code without forcing every project into one look.

## Core Mechanism: The Purpose Test

Every visual ornament, gradient, blur, animation, badge, card border, or phrase must pass the **Purpose Test**:
1. Does it come from the brand's identity or serve hierarchy, clarity, or interaction?
2. If removed, would meaning or usability actually drop?
3. If the answer is "it's just what AI usually puts there" — **cut it**.

## Key Visual & Structural Anti-Slop Rules

- **Ban Default AI Gradients & Glows:** No unrequested blue-purple / purple-pink / cyan gradients, rainbow borders, or ambient blurred radial orbs behind hero sections.
- **Dose-Cap Glassmorphism:** Maximum 1–2 focal glass surfaces per view; keep supporting panels solid so foreground hierarchy stays crisp.
- **Kill Card-Soup & Uniform Boxes:** Don't wrap every piece of content in identical bordered cards with uniform glowing icons on top. Vary density, alignment, and grouping intentionally.
- **Ban Cheap Meta-Labels & Badge Noise:** Avoid eyebrow pills above every single heading (`"NEW"`, `"FEATURE 01"`, `"POWERED BY AI"`).
- **Eliminate AI Copywriting Tells:** Strip buzzwords (*elevate, empower, unleash, revolutionize, seamless, game-changing, dive into, cutting-edge, tapestry*) and repetitive 3-item rhetorical lists.
- **Mobile & Real-Human Readiness:** Never assume desktop-only viewports; enforce touch hit areas (`>= 44×44px`), `h-dvh`, `safe-area-inset`, real WCAG AA/AAA contrast, and keyboard/screen-reader semantics.
- **Approved Default Font Allowlist:** Default typography MUST stay strictly within **`SF Pro` / `SF Sans`**, **`Poppins`**, **`Montserrat`**, **`Inter`**, and **`Paper Mono`** (for mono/codes/prompts). Never substitute other fonts as defaults unless explicitly requested by the user.

## Deep Reference Library & Tools (Read On Demand)

- Complete core rulebook & Delivery Gate: [antislop-core-book.md](./references/antislop-core-book.md), [antislop-master.md](./references/antislop-master.md), [rules-antislop.md](./references/rules-antislop.md)
- UI & Visual tells/fixes (color, surfaces, cards, decoration, flow): [antislop-ui.md](./references/antislop-ui.md)
- Copywriting & microcopy anti-slop: [antislop-copywriting.md](./references/antislop-copywriting.md)
- Human-centered & accessibility patterns: [antislop-human.md](./references/antislop-human.md), [A11Y-PATTERNS.md](./references/A11Y-PATTERNS.md), [WCAG.md](./references/WCAG.md)
- Mobile & responsive layout pitfalls: [antislop-layoutmobile.md](./references/antislop-layoutmobile.md)
- Core Web Vitals & Web Baseline: [CORE-WEB-VITALS.md](./references/CORE-WEB-VITALS.md), [WEB-BASELINE.md](./references/WEB-BASELINE.md)
- Clean code comments anti-slop: [antislop-code.md](./references/antislop-code.md)
- Executable WCAG contrast checker script: [contrast-check.py](./scripts/contrast-check.py)
