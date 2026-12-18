# Tokens, Typography, Spacing & Surface Reference (6-Site Forensic Dataset)

Exact measured CSS values across Faiz Intifada's 6 production websites (`1440×900` desktop audits).

---

## 1. Typography Matrix & Exact Scales

### Font Stacks & CLS-Free Fallback Engineering
- **Editorial (`faizintifada.com`):** `Geist` (`400, 500`, `size-adjust: 104.76%; ascent-override: 95.94%; descent-override: 28.16%`) + `Paper Mono` (`400, 500`, `letter-spacing: -0.3px`) + `Caveat` (`400`, handwritten Polaroid notes).
- **Precision Dev Dark (`usetroupe.dev`):** `Inter Variable` (`100–900`, `Inter Fallback` Arial `size-adjust: 107.12%; ascent-override: 96.88%; descent-override: 24.15%`) + `Paper Mono` (`400, 500`). Hero animation paused via `html.fonts-wait` until `Inter Variable` resolves.
- **Institutional Dark (`cgventura.com`):** `Mona Sans Variable` (`200–900`, `font-stretch: 75%–125%`, hero uses `font-weight: 550; font-stretch: 98%`).
- **B2B Light SaaS (`absenin.id`):** `Manrope` (`200–800` headings) + `DM Sans` (body) + `Fira Code` (mono).
- **Fintech/POS SaaS (`mayar.id/pos`):** `Plus Jakarta Sans` (`400–700`, `font-synthesis: none; text-rendering: optimizeLegibility`).
- **Monochrome Tool (`isometricon.com`):** `Bricolage Grotesque` (`200–800`, fallback `size-adjust: 105.43%; ascent: 88.21%`) + `Outfit` (`100–900`, fallback `size-adjust: 99.82%; ascent: 100.18%`).

### Measured Desktop Type Scales (`px` / `line-height` / `weight` / `tracking`)
| Role | Editorial (`faiz`) | Dev Dark (`troupe`) | Finance (`cgventura`) | B2B SaaS (`absenin`) | POS SaaS (`mayar`) | Tool (`isometricon`) |
|---|---|---|---|---|---|---|
| **Hero `h1`** | `16px` / `1.3` / `500` / `0` | `56px` / `60px` / `500` / `-0.03em` | `60px` / `1.1` / `550` / `-0.03em` | `96px` / `1.08` / `600` / `-0.035em` | `60px` / `1.05` / `700` / `-0.03em` | `96px` / `1.1` / `800` / `-0.04em` |
| **Section `h2`** | `14px` / `1.3` / `400` / `0` (`65%` fg) | `44px` / `52px` / `500` / `-0.03em` | `48px` / `1.1` / `500` / `-0.025em` | `48px` / `1.25` / `600` / `-0.025em` | `48px` / `1.1` / `700` / `-0.025em` | `48–60px` / `1.0` / `700` / `-0.03em` |
| **Card `h3`** | `16px` / `1.4` / `500` | `20px` / `28px` / `500` / `-0.015em` | `20–24px` / `1.25` / `400–500` / `-0.02em` | `20px` / `28px` / `500–700` / `-0.02em` | `20px` / `25px` / `700` / `-0.015em` | `20px` / `28px` / `700` / `-0.02em` |
| **Hero Lead** | `16px` / `1.6` / `400` (`max 600px`) | `18px` / `28px` / `400` (`max 680px`) | `16px` / `1.625` / `400` (`max 384px`) | `18px` / `28px` / `400` (`max 672px`) | `18px` / `1.5` / `400` (`max 560px`) | `18px` / `28px` / `400` (`max 672px`) |
| **Body / Card Copy** | `16px` / `1.6` / `400` | `15px` / `22px` / `400` | `16px` / `26px` / `300–400` | `14–16px` / `1.5` / `400` | `15px` / `23.25px` / `400` | `16px` / `1.6` / `400` |
| **Nav / Buttons** | `14px` / `1.3` / `500` | `13px` nav / `15px` CTA (`-0.01em`) | `14px` / `20px` / `400–500` | `14px` / `20px` / `500` | `16px` / `1.0` / `600` | `16px` nav / `14px` CTA (`500`) |
| **Micro / Meta** | `13px` / `1.5` (`tabular-nums`) | `11–13px` (`tabular-nums`) | `12px` (`tabular-nums`) | `12px` (`tracking-wide`) | `12–13px` (`600–700`) | `12px` / `16px` (`500`) |

---

## 2. Color Palettes & Surface Tokens

### Light Mode Systems
1. **Crisp Editorial White (`faizintifada.com`)**:
   - Canvas `#FFFFFF` · Subtle `#F9F8F6` · Muted `#F2F1EF` · Paper `#F8F7F3`
   - Ink `#0A0A0A` · Secondary `#0A0A0AA6` (`65%` alpha) · Disabled `#0A0A0A40`
   - Hairline `#0A0A0A14` (`8%`) · Subtle divider `#0A0A0A0A` (`4%`)
   - Accent `#FF6308` (selection `#FF63081A`) · Pen ink `#1F2A44`
2. **B2B Electric Indigo Light (`absenin.id`)**:
   - Canvas `#FFFFFF` · Contrast band `#F5F5F5` · Dark primary/footer `#171717` / `#100F12`
   - Ink `#0A0A0A` · Muted `#737373` (footer `#7C8396`) · Hairline `#E5E5E5` / `#EEF1F3`
   - Brand Accent `--tagline`: `#5A5EF7` · Success `#00BB7F` on `#ECFDF5` · Danger `#FF2357` on `#FFF1F2`
3. **Fintech Cobalt Warm Light (`mayar.id/pos`)**:
   - Canvas `#FAFAFA` · Surface `#FFFFFF` · Sunken `#F2F2F2` · Border `#E8E8EC`
   - Ink `#0C111E` · Secondary `#5B6272` · Muted `#6B7280` · Placeholder `#9CA0AA`
   - Cobalt `#253CE2` (hover `#1B2DB8`, light `#E3E7FC`, tint `#F2F3FD`)
   - Atmospheric `.screen-bg`: radial wash `rgba(45,61,236,0.09)` top-left + `rgba(45,61,236,0.12)` top-right + `rgba(233,30,120,0.05)` top-center over `#FAFAFA`.
4. **Pure LAB Monochrome (`isometricon.com`)**:
   - Canvas `#FFFFFF` · Card `#FCFBFA` · Muted `#F5F5F5` · Border `#E5E5E5` · Primary `#141414` · Ink `#07080C` · Secondary `#737373`

### Dark Mode Systems
1. **Precision Cool Obsidian (`usetroupe.dev` — OKLCH low-chroma cool slate)**:
   - Canvas `oklch(13.9% .003 246.3)` (`~#0D0E10`) · Nested Window `#0B0C0D`
   - Card `oklch(17.2% .003 248)` (`~#141517`) · Popover `oklch(20.4% .003 248)` (`~#1A1B1E`) · Control `oklch(23.4% .002 247.9)` (`~#212225`)
   - Hairline `#2D2E2F` (`0.5px`) · Chip edge `#373839` · Popover edge `#3E3F40`
   - Text `#E5E5E6` (`oklch(92.2% .001 286.4)`) · Secondary `#A2A6B0` (`oklch(64.9% .015 262.4)`)
   - Primary fill `oklch(55.6% .162 252.2)` (`#1277D1`, hover `#0E6ABE`, active `#0E60AE`) · Accent text `oklch(68.8% .169 251.4)`
2. **Institutional Pure Dark (`cgventura.com` — Neutral OKLCH + Warm Gold)**:
   - Canvas `#0A0A0A` (`oklch(14.7% 0 0)`) · Card `#191919` (`oklch(21.6% 0 0)`) · Muted `#262626` (`oklch(26.8% 0 0)`)
   - Primary CTA `#E5E5E5` with `#191919` ink · Text `#FAFAFA` · Muted `#A1A1A1` · Border `rgba(255,255,255,0.10)`
   - Chart Gold `#EFB100` (`oklch(79.5% .184 86.047)`) · Benchmark Violet `#B897E6` · Negative `#FF6467`

---

## 3. Container Grids, Padding & Vertical Rhythm

| Pattern | Max Width / Tracks | Horizontal Padding | Vertical Section Padding | Card Padding | Grid Gaps |
|---|---|---|---|---|---|
| **Editorial Subgrid** (`faiz`) | `600px` core / `960px` breakout / `100%` full-bleed | `20px` mobile, `24px` `>=640px` | `pt: 150px`, `pb: 160px`; `mt: 48px` bio, `96–120px` sections | `10px` Polaroid frame; `24px` dock | `24px` carousel/prose; `24×40px` video grid |
| **Standard SaaS** (`absenin`, `isometricon`, `cgventura`) | `1200px`–`1280px` (`max-w-7xl`) | `24px` (`px-6`) | `py: 80px–112px` (`md:py-20` to `md:py-28`) | `20px–24px` (`p-5`/`p-6`); `64px` split card | `16px–24px` bento (`gap-4`/`gap-6`); `32px` steps |
| **Precision Dark** (`troupe`) | `1296px` outer (`1248px` inner) | `24px` (`px-6`) | Hero `pt: 120px, pb: 72px`; sections `pt: 144px–160px` | `px-8 pt-7 pb-6` (`32/28/24px`) bento header; `24px` grid cards | `16px` bento/testimonials; `40px` tour split; `96px` footer cols |
| **Container-Query Fluid** (`mayar`) | `100%` up to `1440px` (`--pad`) | `clamp(40px, 5.56cqw, 80px)` (`24px` `<=900`, `20px` `<=480`) | `120px` desktop, `88px` tablet, `72px` mobile | `24×28px` visual / `23×27×27px` copy | `56px` head-to-body; `24px` 3-col bento; `64–80px` splits |

---

## 4. Radii & Elevation Shadow Recipes

- **Concentric Radius Ladder:**
  - Micro badges/chips: `6px` (`rounded-md`) or `9999px` (pill)
  - Inputs & compact controls (`h: 32–44px`): `8px` (`troupe`), `10–12px` (`absenin`, `mayar`)
  - Standard cards & accordions: `12px` (`troupe`), `14px` (`cgventura`), `16px` (`absenin`, `mayar` QA), `20px` (`mayar` feature card)
  - Editorial showcase / large photo frames: `24px–32px` (`cgventura` `rounded-3xl`/`4xl`, `faiz` `corner-shape: squircle` `32px`, `isometricon` `2rem`)
- **Signature Shadow Recipes:**
  - **Subtle Light Card (`absenin` / `mayar`):** `0 1px 2px rgba(0,0,0,0.04), 0 12px 28px rgba(0,0,0,0.06)` (rest: `0 2px 8px -1px rgba(13,13,18,0.04)`)
  - **Hover Lift (`absenin`):** `0 26px 70px -34px rgba(13,13,18,0.28)`
  - **Dark Precision Card (`troupe`):** `0 1px 2px #00000080, 0 3px 4px -2px #00000080` + `0.5px solid #2D2E2F`
  - **Physical Embossed CTA (`troupe`):** `0 0 0 .5px #000, 0 1px 3px #000000b3, inset 0 0 0 .5px #ffffff1f, inset 0 1px 0 #fff6, inset 0 -2px 0 #00000059`
  - **Dark Control Button (`troupe`):** `0 0 0 .5px #3E3F40, 0 1px 2px #00000080`
  - **Popover / Dropdown (`troupe` / `faiz`):** `0 0 0 .5px #3E3F40, 0 1px 2px #00000080, 0 4px 8px -4px #00000080` (Dark) | `0 0 1px #0000000f, 0 18px 40px #0000001f` (Light)
  - **Paper Print (`faiz`):** `inset 0 0 0 1px #0000000f, 0 2px 4px #0000001f, 0 12px 24px -8px #0000003d`
