---
name: faiz-design-craft
description: >-
  Faiz Intifada's anti-slop UI/UX design craft system distilled from 6 live production
  sites (faizintifada.com, absenin.id, isometricon.com, usetroupe.dev, cgventura.com,
  mayar.id/pos). Use when designing or implementing editorial portfolios, B2B/POS SaaS
  landing pages, dark developer tools, institutional finance UIs, monochrome creative
  tools, tactile buttons/dropdowns, dither/grain surfaces, or FigCraft/Figma UI systems
  with quiet precision and zero AI slop.
---

# Faiz Design Craft — Anti-Slop UI/UX System

Synthesized from live forensic audits of 6 production sites engineered by Faiz Intifada. Apply this system to build interfaces that feel calm, physical, editorial, and engineered rather than template-generated.

## 1. Pick the Right Archetype First

Match the product domain to one of 6 proven architectures before choosing fonts, surfaces, or grids:

| Archetype | Reference | Polarity | Core Grid | Type Pairing | Signature Craft Move |
|---|---|---|---|---|---|
| **Editorial Portfolio** | `faizintifada.com` | Crisp Light (`#FFFFFF`) | 5-track Subgrid (`600px` / `960px` / full-bleed) | `Geist` + `Paper Mono` + `Caveat` | Inverted `16px` H1, `150px` top whitespace, hover preview cards, `clip-path` morphing dock |
| **B2B Light SaaS** | `absenin.id` | Pure Light (`#FFFFFF` + `#F5F5F5` band) | `1200px` container, `112px` section rhythm | `Manrope` + `DM Sans` + `Fira Code` | `96px/-0.035em` display H1, single `#5A5EF7` accent withheld for high-signal anchors, live interactive bento demos |
| **Monochrome Tool** | `isometricon.com` | Pure LAB Light (`#FFFFFF` / `#FCFBFA`) | `1248px` inner (`1280px` max) | `Bricolage Grotesque` (`800`, `-0.04em`) + `Outfit` | Zero-chroma monochrome UI so vibrant 3D/product assets pop; tactile beveled primary pill CTA |
| **Precision Dark Dev Tool** | `usetroupe.dev` | Cool Obsidian (`#0D0E10` / `#131416`) | `1248px` inner (`1296px` max) | `Inter Variable` + `Paper Mono` | `0.5px` hairlines (`#2D2E2F`), `.shadow-emboss` physical bevel buttons, `.dither` dot-matrix sky frames, two-tone `h2` |
| **Institutional Finance** | `cgventura.com` | Pure Dark (`#0A0A0A` / `#191919`) | `1280px` max (`max-w-7xl`) | `Mona Sans Variable` (`550`, `stretch: 98%`) | Floating glass pill nav, `ring-foreground/6.5`, `32%` grain overlay, offset `3+2` bento, `tabular-nums` chart + scrubber |
| **Fintech / POS SaaS** | `mayar.id/pos` | Warm Light (`#FAFAFA` + `.screen-bg` wash) | Container-query `--pad: clamp(40px, 5.56cqw, 80px)` | `Plus Jakarta Sans` (`60px/1.05/-0.03em`) | Real interactive hardware-framed software in hero, code-rendered mini-UI panels over nature backdrops |

## 2. Non-Negotiable Anti-Slop Pillars

1. **Hairline & Ring Discipline Over Heavy Boxes:** Prefer `0.5px` hairlines (`#2D2E2F` dark, `rgba(10,10,10,0.08)` light) or ultra-soft elevation rings (`ring-foreground/6.5`, `#EEF1F3`) over thick `1px–2px` gray borders.
2. **Two-Tone Typographic Hierarchy Over Eyebrow Pill Spam:** Split section headings into `muted-foreground` + `foreground` (`"Buy wonderful companies."` / `"Hedge with gold."`, `"Watch the troupe"` / `"do the work"`) to establish emphasis without stamping generic pill badges above every heading.
3. **One Disciplined Brand Accent:** Reserve the brand hue (`#253CE2`, `#5A5EF7`, `#0E6ABE`, `#FF6308`) strictly for primary CTAs, active highlights, and high-signal anchors. Never wash unrelated chrome in accent gradients.
4. **Live Product Proof Over Stock Vectors:** Fill hero and bento stages with real interactive UI or code-rendered crisp miniature HTML/CSS panels (`tabular-nums`, authentic domain copy) rather than blurry screenshots or generic vector illustrations.
5. **Tactile Texture Over Flat Gradients:** When framing product visuals, composite `.dither` (`4px×4px` dot-matrix) or fine repeating grain (`opacity: 0.06–0.32`, `mix-blend-overlay`) over muted photographic backdrops instead of generic purple-blue CSS blobs.
6. **Physical Button Tactility & Custom Theme-Matched Dropdowns:** Give primary buttons crisp specular top lips + subtle bottom bevels (`.shadow-emboss` / `inset-shadow`) and `:active { scale: 0.97 }`. Always build dropdowns/menus with styled accessible primitives (`Base UI` / `Radix`) matching the exact popover surface, `0.5px` edge ring, concentric radius, and `150ms` `0.97→1` reveal—never raw unstyled OS `<select>` popups.
7. **Quiet Editorial Motion:** Standardize on quintic deceleration (`cubic-bezier(.23, 1, .32, 1)` or `(.22, 1, .36, 1)`), keep hovers `150–200ms` gated by `@media (hover: hover) and (pointer: fine)`, pair `44×44px` hit targets (`min-h-11` or `after:-inset-1.5`), and degrade every animation cleanly under `prefers-reduced-motion: reduce`.

## 3. Deep Reference Library (Read On Demand)

Load only the reference needed for the current task:
- **Exact tokens, type scales, spacing, grids, radii, shadows, and `@font-face` fallbacks:** [tokens-typography-spacing.md](./references/tokens-typography-spacing.md)
- **Component anatomy (navbars, heroes, tactile buttons, custom dropdowns, bento, charts, accordions, morphing dock) & CSS motion choreography:** [components-motion-interactions.md](./references/components-motion-interactions.md)
- **Per-site forensic breakdowns & pitfalls to avoid across all 6 reference sites:** [site-breakdowns.md](./references/site-breakdowns.md)
- **FigCraft/Figma precision vector math, Semi-3D emboss layer recipe, wrapping invariants & 1:1–3× QA loop:** [figcraft-precision-craft.md](./references/figcraft-precision-craft.md)

## 4. Pre-Delivery Anti-Slop Verification Gate

Before finalizing any design mockup (FigCraft/Figma) or frontend build:
- [ ] **Type & Numerics:** Display headings use tight tracking (`-0.025em` to `-0.04em`), `text-wrap: balance`; paragraphs use `text-wrap: pretty` and capped measure (`<= 65ch`); every metric/price/date/table column uses `tabular-nums`.
- [ ] **Spacing & Rhythm:** Section padding follows `96–144px` desktop cadence (`72–88px` mobile); card padding is consistent (`20–32px`) with concentric nested radii (`outer = inner + pad`).
- [ ] **Surfaces & Zero Slop:** Zero decorative green status dots (`●`) on footers/metadata; zero card-inside-card clutter; hairlines are subtle (`<= 10%` contrast); all interactive targets meet `44×44px` hit area.
- [ ] **Dropdowns & States:** Every dropdown/popover matches active Dark/Light tokens; hover states are pointer-fine gated; press feedback is `scale(0.97)`; `prefers-reduced-motion` is handled.
- [ ] **Contrast & Asset Integrity:** WCAG AA `>= 4.5:1` verified on text; zero placeholder copy ("Jane Smith"), zero duplicated preview assets, zero horizontal overflow (`overflow-x: clip`).
- [ ] **Full-Scroll & Interactive Overlays:** Complete Header-to-Footer scroll flow in clean resting state, plus dedicated interactive state frames for hover previews, open dropdowns, click modals, 3D flips, tooltips, and exact CSS/WAAPI timing curves.
- [ ] **1:1–3× Micro-Detail Audit:** Zero text/emoji icon placeholders or blank icon squares; symmetric padding on pills/badges; `0.0px` alignment on multi-layer SVG grids and split chart curves; verified via close-up screenshots before saving.
