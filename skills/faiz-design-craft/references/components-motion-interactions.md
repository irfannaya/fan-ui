# Component Anatomy, Dropdowns & Motion Choreography

Concrete component blueprints and CSS motion patterns extracted from Faiz Intifada's 6 production sites.

---

## 1. Navigation Patterns (3 Proven Variants)

1. **Compact Hairline Bar (`usetroupe.dev`):**
   - `height: 57px`, `border-b-[0.5px] border-border`, `max-w-[1248px]`.
   - Left: `20×20` mark + `16px` semibold wordmark + `40px` gap + `13px` links (`gap: 28px`).
   - Right: muted link + `32px`-tall embossed primary dropdown button (`rounded-lg`).
2. **3-Column Balanced Sticky Header (`absenin.id`):**
   - `height: 80px`, `sticky top-0 z-50 border-b`, `grid-cols-[1fr_auto_1fr] items-center`.
   - Left brand, centered `14px` nav links (`gap: 32px`), right outline + solid button pair.
3. **Floating Glass Scroll-Spy Pill (`cgventura.com`):**
   - `height: 92px` initial (`py-5`) shrinking to `py-3` on `data-scrolled="true"` with `bg-background/40 backdrop-blur-md border-b border-foreground/10`.
   - Centered `rounded-full p-1 gap-1 ring-1 ring-foreground/25` pill track; active link swaps to high-contrast white pill (`bg-primary text-primary-foreground`), every link enforcing `min-h-11` (`44px`).

---

## 2. Hero Archetypes

- **Left-Aligned Dev/Fintech Hero (`usetroupe.dev`, `mayar.id/pos`):**
  - Tight left stack (`max-w: 680px`–`820px`), `56–60px` tight-tracked heading (`-0.03em`), `18px` 2-line lead, 2 buttons (`h: 44–48px`, `gap: 10–12px`), directly above a full-width framed product stage (real hardware bezel or `.dither`-framed macOS window).
- **Centered Monumental Hero (`absenin.id`, `isometricon.com`):**
  - `96px` display H1 (`line-height: 1.08–1.1`, `-0.035em` to `-0.04em`), centered `max-w-2xl` subtitle, inline prompt pill (`480×58px`) or dual CTAs, paired with overlapping desktop+phone hardware mockup or dual-track icon marquee (`160×160px` tiles, `32px` gap).
- **Bottom-Anchored Split Atmospheric Hero (`cgventura.com`):**
  - `min-h-svh` full-bleed dark `<canvas>` + `6%` noise + bottom fade vignette; bottom row splits eyebrow + `60px` H1 + pill CTAs on left against `max-w-sm` right-aligned thesis statement.
- **Quiet Inverted Editorial Hero (`faizintifada.com`):**
  - `150px` top whitespace, compact `56px` horizontal identity header (`56×56` `rounded-[18px]` avatar + `16px` medium H1 + `14px` muted location), followed `48px` below by `600px` wide prose with hover-previewable inline links.

---

## 3. Tactile Buttons & Theme-Matched Dropdowns

### Primary CTA Anatomy (Semi-3D Physical Emboss — Never Flat!)
- **Dark Dev Semi-3D Embossed (`usetroupe.dev` — `Download for Windows`, `Download`, composer `↑` button):**
  - **Height & Radius:** `h: 44px` (`px: 28–32px`) hero / `32px` header / `32×32px` composer send button, `rounded-lg` (`8px`).
  - **Surface Sheen:** Subtle vertical gradient `#1B8AF2 → #0E70CE` (hover `#167EE0 → #0B61B5`) — never a flat dead blue rectangle.
  - **5-Layer Physical `.shadow-emboss` Recipe (CSS):**
    `box-shadow: 0 0 0 .5px #000, 0 1px 3px #000000b3, inset 0 0 0 .5px #ffffff1f, inset 0 1px 0 #ffffff66, inset 0 -2px 0 #00000059;`
  - **Exact Figma/FigCraft Semi-3D Layer Recipe:** Linear top-to-bottom fill (`#1B8AF2` → `#0E6EC7`), `0.5px–1px` dark outer contour (`#05080D`), top `1px` bright specular lip (`innerShadow` `offset: [0, 1.5], radius: 0, color: #FFFFFF70`), bottom `2.5px` deep bevel (`innerShadow` `offset: [0, -2.5], radius: 0, color: #00000066`), and soft dark elevation (`dropShadow` `offset: [0, 2], radius: 5, color: #000000B3`).
  - **Motion:** `transition: scale, background-color, box-shadow 150ms cubic-bezier(.23,1,.32,1)`, `:active { scale: 0.97 }`.
- **Dark Secondary Tactile Control (`usetroupe.dev` — `View on GitHub`):**
  - Surface `#202124 → #1A1B1E`, `0.5px` `#3E3F40` edge, subtle top `1px` `#FFFFFF14` highlight + `dropShadow` `0 1px 2px #00000080`.
- **Light Monochrome Beveled (`isometricon.com`):** `border-2 border-foreground/10 bg-gradient-to-t from-primary to-primary/85 shadow-lg`, top white sheen `to-white/18` on hover, `:active { scale: 0.97 }`.
- **Clean Cobalt / Solid (`mayar.id/pos`, `absenin.id`):** `h: 48px`, `px: 24px`, `rounded-xl` (`12px`), `#253CE2` → `#1B2DB8` (or `#171717` with `inset-shadow-[0_1px_rgba(255,255,255,0.16)]`), `:active { scale: 0.97 }`.
- **Always enforce `sm:` desktop height parity** (never accidentally let a smaller `sm:h-8` utility override a desktop `h-12` CTA).

### Custom Styled Dropdown & Popover Pattern (`usetroupe.dev` + Global Rule)
- **Trigger:** Styled button matching active surface tokens with crisp chevron (`14px`) and `aria-expanded` / `aria-haspopup="menu"`.
- **Menu Panel (`[role="menu"]`):**
  - Width `240–340px`, `rounded-xl` (`12px`), `padding: 4px` (`p-1`), surface `var(--color-popover)` (`#1A1B1E` Dark / `#FFFFFF` Light).
  - Edge & Elevation: `0 0 0 .5px var(--color-popover-edge), 0 1px 2px #00000080, 0 4px 8px -4px #00000080` (Dark) or `0 0 1px #0000000f, 0 18px 40px #0000001f` (Light).
  - Row items: `rounded-lg` (`8px`, concentric `12 - 4`), generous `py-2 px-2.5`, hover/highlighted `bg-foreground/6`, optional inline tag (`Recommended` in subtle primary tint), `tabular-nums` metadata on right.
  - Motion: `transform-origin` anchored at trigger; enter `opacity 0→1, scale 0.97→1` in `150ms cubic-bezier(.23,1,.32,1)`; exit in `120ms`.
  - **Rule:** Never fall back to raw unstyled OS `<select>` popups; use styled `Base UI`, `Radix`, or `React Aria` primitives.

---

## 4. Bento Grids, Texture Recipes & Accordions

- **Asymmetric Bento Proportions (`usetroupe.dev`, `cgventura.com`, `mayar.id/pos`):**
  - `66% / 34%` top row + `50% / 50%` second row + `100%` horizontal split row (`400px` copy + `848px` stage), OR 6-column offset grid (`3` cards row 1 + `2` centered cards row 2 via `col-start-2`).
  - Card headers breathe (`px-8 pt-7 pb-6`), separated from live code-rendered mini-UI or `.dither` visual stages by a single hairline.
- **`.dither` Photographic Frame Recipe (`usetroupe.dev`):**
  ```css
  background-image:
    radial-gradient(circle at 1px 1px, #0000006b 0.85px, transparent 0),
    radial-gradient(circle at 3px 3px, #00000042 0.85px, transparent 0),
    radial-gradient(circle at 3px 1px, #ffffff1a 0.85px, transparent 0),
    var(--dither-image);
  background-size: 4px 4px, 4px 4px, 4px 4px, cover;
  ```
- **Metallic Conic Medallion (`cgventura.com`):**
  `border: 2px solid transparent; background: linear-gradient(#0e0e10, #0e0e10) padding-box, conic-gradient(from 210deg, rgba(243,226,179,.72) 0deg, #7d7d7d 36deg, #4f4f55 150deg, #c8ccd6 205deg, #6a6a6e 300deg, rgba(243,226,179,.72) 360deg) border-box;`
- **Exclusive Smooth FAQ Accordion (`mayar.id/pos`, `usetroupe.dev`):**
  - Animate wrapper via `grid-template-rows: 0fr → 1fr` (`200ms cubic-bezier(.23,1,.32,1)`), fade answer with `50ms` delay (`150ms ease`), morph `+` → `−` by scaling the vertical bar (`scaleY(0)` or `rotate(90deg) scaleX(0)`).

---

## 5. Motion & Micro-Interaction Choreography

### Standard Easing & Duration Tokens
| Token | Curve | Duration | Usage |
|---|---|---|---|
| `--ease-out` | `cubic-bezier(.23, 1, .32, 1)` | `150–260ms` | Buttons, dropdowns, hover previews, sliding pills, accordions |
| `--ease-out-quint` | `cubic-bezier(.22, 1, .36, 1)` | `200–300ms` | Card hover lift (`translateY(-4px)`), state switches |
| `--ease-lift` | `cubic-bezier(.32, .72, 0, 1)` | `250–450ms` | Physical drag/drawer slide & snap-back |
| `--ease-flip` | `cubic-bezier(.65, 0, .35, 1)` | `300–700ms` | Sliding tab bar indicator, 3D card flip (`rotateY(180deg)`) |
| `--ease-back` | `cubic-bezier(.34, 1.45, .64, 1)` | `280–500ms` | Subtle spring overshoot on staggered dock icons & chart digit pop-in |

### Signature Interactions to Reuse
1. **Subtle Blur-to-Sharp Entrance (`rise-in`):** `opacity: 0; filter: blur(2px); translate: 0 8px` → clear over `350–400ms`, `60–100ms` stagger (never excessive fade-ins on every scroll block).
2. **Sliding Indicator Pill (`cgventura`, `troupe`):** Single `pointer-events-none` background pill translating via `transform: translateX()` + `width` (`200–300ms`, `cubic-bezier(.65, 0, .35, 1)`), never duplicating active DOM nodes.
3. **Instant Scrubbing Tooltips (`faizintifada.com`):** Add `[data-instant]` once a tooltip/preview is already open so scrubbing across adjacent links or heatmap cells swaps content instantly with zero re-entrance lag.
4. **In-Place Morphing Chrome (`faizintifada.com`):** Use `clip-path: inset(... round 22px)` + invisible cursor bridge (`12×44px`) to morph a `44×44` dock smoothly into a social strip → availability card → inline form without route jumps.
5. **Pointer & Reduced-Motion Guards:** Wrap hover transforms in `@media (hover: hover) and (pointer: fine)` to prevent sticky mobile hovers; zero durations and replace 3D/slide transforms with simple opacity fades under `@media (prefers-reduced-motion: reduce)`.

---

## 6. Forensic Interactive Overlays, Click Modals & CSS/WAAPI Recipes (Host-Verified)

Exact production measurements and motion state machines audited live across all 6 sites (note: Faiz prefers pure CSS transitions + Web Animations API with a 33-point critically-damped `linear(...)` spring generator over heavy runtime animation libraries).

### A. Link & Tool Hover Preview Card (`faizintifada.com` — `.tp-tip` / `.tp-shot`)
- **Geometry:** Outer `260×163px`, `rounded-2xl` (`16px`), `padding: 4px`, inner snapshot `252×155px` (`rounded-xl` `12px`), `bg: #FFFFFF`, `outline: 1px solid #0A0A0A14` (`outline-offset: -0.5px`), `box-shadow: 0 0 1px #0000000f, 0 18px 40px #0000001f`.
- **Intent & Motion:** `120ms` hover intent delay (`100ms` leave delay). Closed: `opacity: 0; scale: 0.94; --lift: 6px`. Open (`[data-open]`): `opacity: 1; scale: 1; --lift: 0px` with `transition: opacity .18s var(--ease-out), scale .24s var(--ease-out), translate .26s var(--ease-out)` (exit `opacity/scale .12s`). First hover frame sets `[data-instant]` so `translate` never flies in from `(0,0)`. Inner `.tp-shot` gently settles from `scale(1.04)` → `scale(1)` (`300ms`).
- **Sibling Spotlight on Tool Row:** Hovering one tool keeps it `#0A0A0A` (`opacity: 1`) while dimming sibling items to `opacity: 0.45` (`180ms ease-out`).

### B. Contribution Heatmap Tooltip & Email `"Copy email"` ↔ `"Copied"` Spring Morph (`faizintifada.com`)
- **Heatmap Tooltip (`[data-contribution-tip]`):** `h: 28px`, `px: 10px`, `rounded-lg` (`8px`), `bg: #0A0A0A`, `shadow-float: 0 0 1px #0000000f, 0 4px 12px #00000024`. Text: `13px` bold `tabular-nums` count (`#FFFFFF`) + muted date (`#FFFFFF99`, e.g., `14 contributions on Jul 20, 2026`). Enters `scale .97→1, lift 4px→0` (`150ms`), tracks cells smoothly via `translate .14s var(--ease-out)`.
- **Email Click Morph (`[data-email-tip]`):** Clicking `email` swaps `"Copy email"` → `"✓ Copied"` (`#0C8463`) after `270ms` using WAAPI 33-point critically-damped `linear(...)` spring (`~514ms`, fallback `340ms cubic-bezier(.23,1,.32,1)`) animating `clip-path: inset(0 Xpx round 16px)` on `.email-card`. Exiting label blurs upward (`translateY(0→-10px), blur(0→2px), 140ms`); entering label blurs in from below (`translateY(10px→0), blur(2px→0), delay 60ms, 220ms`).

### C. Speaking Polaroid Click Lightbox & 3D Flip Backside (`faizintifada.com` — `dialog[data-lightbox]`)
- **Scrim:** `#0A0A0A/80` + `backdrop-filter: blur(8px)`.
- **Print Frame (`.lb-print`):** Warm paper `#F8F7F3`, `border-radius: 12px`, `perspective: calc(var(--photo-w) * 4)`, `box-shadow: inset 0 0 0 1px #0000000f, 0 2px 4px #0000001f, 0 12px 24px -8px #0000003d`.
- **3D Flip (`.lb-flipper`):** `transform-style: preserve-3d; transition: transform 700ms cubic-bezier(.65, 0, .35, 1)` (`--ease-flip`), `[data-flipped]` → `transform: rotateY(180deg)`; both faces enforce `backface-visibility: hidden`.
- **Flip Pill Trigger (`[data-lightbox-flip]`):** `74×34px`, `rounded-full`, `bg-white/10 hover:bg-white/20 active:scale-[0.96]` (`150ms var(--ease-out)`).

### D. 3-Stage Morphing Contact Dock (`faizintifada.com` — `#contact-card-dock`)
- **Geometry:** `321×247px` open, `rounded-[22px]`, `bg: #FFFFFF`, `box-shadow: 0 0 .5px #0003, 0 18px 20px #0000001f`.
- **3 Clip-Path Stages (`.contact-card`):**
  1. Collapsed (`44×44` avatar): `clip-path: inset(calc(100% - 44px) calc(100% - 44px) 0 0 round 22px)`
  2. Hover/Tap Social Pill (7 stroke icons + `↗`): `clip-path: inset(calc(100% - 44px) 0 0 round 22px)` (`300ms var(--ease-out)`)
  3. Click `↗` Expanded Card (`Available for new work` + black `Write a message` CTA + `or email hi@faizintifada.com` + bottom 7 icons + `×`): `clip-path: inset(0 round 22px)` (`300ms` open / `220ms` close).
- **Stagger Choreography:** Bottom icon bar (`.contact-item`) enters via `translate(-8px→0) scale(.88→1)` over `280ms cubic-bezier(.34, 1.45, .64, 1)` (`--ease-back`) with `delay: calc(50ms + var(--i) * 24ms)`. Card pieces (`.contact-piece`) rise `translateY(8px→0)` over `250ms` with `delay: calc(80ms + var(--i) * 60ms)`.

### E. Release Channel Custom Dropdown & Accordion (`usetroupe.dev` — `Base UI`)
- **Menu Box (`.shadow-menu`):** `340×191px`, `bg: oklch(20.4% .003 248)` (`#17181B`), `rounded-xl` (`12px`), `padding: 4px`, `box-shadow: 0 0 0 .5px #3E3F40, 0 1px 2px #00000080, 0 4px 8px -4px #00000080`.
- **Anatomy:** Group label (`Choose a release channel`, `12px`) → `Stable` (`Recommended` `#1277D133`/`#3898FF` badge, `v0.7.0`, `Dec 7, 2026`) → `Nightly` (`v0.7.299`, `Dec 15, 2026`) → `0.5px` divider → Footer (`Windows installer` | `All releases ↗`).
- **Motion:** Open `scale(.97→1)` + `opacity` in `150ms cubic-bezier(.23,1,.32,1)` (close `120ms`); trigger chevron rotates `180deg` (`150ms`); highlighted row `color-mix(in oklab, fg 6%, transparent)`. FAQ accordion animates `height: var(--accordion-panel-height)` in `250ms`.

### F. Interactive Portfolio Chart Scrub & Future Dimming (`cgventura.com`)
- **Scrub Engine:** Full-bleed invisible `<input type="range" min="0" max="228" class="cursor-crosshair opacity-0">`. Numeric readouts (`tabular-nums`) update **instantly**, while the `2px` `#4F4F4F` crosshair, two `12px` white-ringed series dots (`#F5B700` Portfolio / `#C084FC` IHSG), floating `#0E0E10` tooltip (`rounded-md`, `11px`), and SVG `<clipPath>` future-dimming `<rect>` glide smoothly via `transition: transform 200ms cubic-bezier(0.16, 1, 0.3, 1)`.

### G. 2-Step POS Checkout Modal (`mayar.id/pos` — `Bayar` → `QRIS Mayar`)
- **Scrim & Shell:** `rgba(12, 17, 30, 0.40)` scrim + `400px` white `rounded-[20px]` modal (`0 24px 48px rgba(12,17,30,.18)`), entering `scale(.96→1)` in `200ms cubic-bezier(.23,1,.32,1)` (close `150ms`).
- **Method Rows (`.mrow`):** `72px` height, `rounded-2xl` (`16px`), `44×44` `#F2F3FD` icon box, `:active { scale: 0.98 }` (`140ms`).
- **Step Swap (`.mbody.swap`):** `@keyframes viewIn` (`opacity: 0; translateY(4px)` → `0`, `160ms`) reveals `220×220` QR card, live `05.00` amber countdown (`#92400E`), and check-status CTA with dark floating demo tooltip. Sub-views slide horizontally via `mPush` (`16px→0`) / `mPop` (`-16px→0`).

### H. Hover Lift, Grid Accordion & Before/After `clip-path` Slider (`absenin.id` & `isometricon.com`)
- **Absenin `.motion-surface` Hover:** Guarded by `@media (hover:hover) and (pointer:fine)`: `translateY(-4px)` + `--shadow-lift: 0 26px 70px -34px #0d0d1247` (`200ms cubic-bezier(.22,1,.36,1)`). FAQ uses `grid-template-rows: 0fr → 1fr` (`220ms cubic-bezier(.16,1,.3,1)`) + `24×24` square indicator rotating `180deg` into `#5A5EF7/10` indigo tint.
- **Isometricon Before/After Slider:** Full-bleed `<input type="range" step="0.1" class="cursor-col-resize opacity-0">` drives `--position` (`clip-path: inset(0 calc(100% - var(--position)) 0 0)`), `4px` white shadow divider, and `40×40` circular white handle (`shadow-lg`). Marquee runs `40s linear infinite`, pauses on fine-pointer hover, and lifts hovered cards `scale(1.03)` in `180ms cubic-bezier(.23,1,.32,1)`.
