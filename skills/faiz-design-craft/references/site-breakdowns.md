# Per-Site Forensic Case Studies (All 6 Reference Sites)

Summary of exact section flow, anti-slop signature moves, and observed edge cases to avoid when recreating or adapting each reference.

---

## 1. `https://faizintifada.com/` — Quiet Editorial Portfolio
- **Stack:** Astro + Tailwind v4 + Swup (`1s` opacity+blur route fade).
- **Flow (`3404px` total):**
  1. Hero (`y: 150px`, `600×56px`): `56×56` `rounded-[18px]` cropped avatar + `16px` medium H1 (`Faiz Intifada`) + `14px` muted subtitle.
  2. Bio prose (`600px`, `mt: 48px`): 2 paragraphs (`16px/1.6`) with 6 hover-previewable underlined links (`260×163px` floating screenshot cards) + inline `email` copy pill (`"Copied"`).
  3. Selected Work (`mt: 120px`): Full-bleed horizontal snap carousel aligned to `600px` left edge (`14` tiles at `560×373px`, `24px` gap, `squircle` `32px` radius).
  4. Speaking (`960px` breakout): 7 tactile `#F8F7F3` Polaroid cards (`222×250px`, subtle `-8°..+6°` scatter, `Caveat` ink captions) + 4 draggable stickers + `700ms` 3D back-of-print flip lightbox.
  5. Kind Words (`600px`): Zero-CLS `grid-area: 1/1` stacked quotes (`18px/1.5`, blur cross-fade).
  6. Latest Videos (`960px` breakout): 3-col grid (`304×249px`, `16:9` thumbnails + dark duration pill).
  7. Shipping in Public (`600px`): `40×7` orange contribution heatmap (`12×12px` cells, `3px` gap, `#FF6308` 5-stop scale, instant scrub tooltip).
  8. Tools I Use (`600px`): Middot-delimited inline list with `18×18px` squircle icons + hover preview cards.
  9. Footer (`mt: 120px`, `border-t #0A0A0A0A`) + fixed bottom-left `40×40` morphing Contact Dock (`closed → peek → open → form`).
- **Avoid:** Do not replicate the green `#28C840` status dot on non-chat/dashboard metadata; keep status indicators clean typography per user preference.

## 2. `https://absenin.id/` — B2B Light SaaS
- **Stack:** Next.js App Router + Tailwind v4 (`Manrope` + `DM Sans` + `Fira Code`).
- **Flow:**
  1. Sticky `80px` 3-col header (`logo | 5 centered links | Masuk + Daftar`).
  2. Hero (`1020px`): Subtle architectural grid backdrop, `96px/-0.035em` 2-line H1, `672px` lead, dual CTAs, overlapping desktop (`856×516`) + iPhone (`209×402`) mockups.
  3. Bento Features (`2×2`, `16px` radius, `#EEF1F3` border): 4 `.motion-surface` cards with live interactive `Check-in/Check-out` QR log & `Mingguan/Bulanan` export chart.
  4. How It Works: 3-col numbered circular steps connected by a hairline + miniature UI schematics.
  5. Operational Scenarios: Full-bleed `#F5F5F5` band + `3×2` white cards with domain mini-UIs.
  6. Pricing: 3 equal `556px` columns; Pro tier highlighted with `#5A5EF7` border + `2px` 30% ring + floating `Paling cocok` pill.
  7. FAQ: `768px` column of 7 native `<details>` cards (`16px` radius, rotating `+`/`-` square box).
  8. Final CTA Band: Full-bleed `#5A5EF7` with `30%` `16px` dot-matrix texture + inverted white button.
  9. Dark Footer: Single-token inversion (`.force-light-vars`, `#100F12` bg, `#7C8396` links).
- **Pitfall Caught & Avoided:** Do not let `sm:h-8`/`sm:h-9` utilities shrink desktop pricing/banner CTAs below `44–48px`.

## 3. `https://isometricon.com/` — Monochrome Creative Tool
- **Stack:** Next.js + Tailwind v4 LAB tokens (`Bricolage Grotesque` `800` + `Outfit`).
- **Flow:** Sticky `65px` frosted header → Hero (`28px` stat pill, `96px` H1, `480×58px` pill prompt input + `Start free`, dual-track `160×160px` marquee) → `2rem`-radius walkthrough card → `#F5F5F5/30` interactive typing prompt demo → `1024px` 2-col + full-width Before/After range-slider bento → Split `2-col` Audience matrix (`3×2` hairline-divided icon grid) → Testimonial carousel → Bottom prompt CTA → 5-col newsletter footer.
- **Pitfalls Caught & Avoided:** Never duplicate the same screenshot across 2 bento cards, never leave placeholder testimonials ("Jane Smith"), never embed non-clickable fake video thumbnails, and guard `_next/image` loading so icon grids never render empty.

## 4. `https://usetroupe.dev/` — Precision Dark Developer Tool
- **Stack:** Vite/React + Tailwind v4 OKLCH cool slate (`Inter Variable` + `Paper Mono`).
- **Flow (`7716px` total):**
  1. `57px` `0.5px`-bordered header + embossed `Download` dropdown (`32px`).
  2. Left-aligned Hero (`pt: 120px`, `56px` H1, `44px` `.shadow-emboss` Windows dropdown CTA + `.shadow-control` GitHub button) above `.dither`-framed macOS app screenshot (`1217×761px`).
  3. Agents Strip (`py: 48px`, 7 monochrome/brand SVG agent marks).
  4. Interactive Product Tour (`#tour`, `pt: 144px`): 5-tab sliding bar (`Accounts`, `Canvas`, `Automation`, `Browser`, `Remote`) + `Pause/Play`, `320px` numbered 4-step rail + `888px` pure-CSS choreographed stage.
  5. Asymmetric 5-card Bento (`66/34`, `50/50`, full-width `400px + 848px`).
  6. 4-col Isometric Wireframe Strip (`380px` tall cards with pure-CSS animated SVG loops).
  7. Full-bleed `.dither` closing CTA (`720px` masked into canvas with top/bottom fades).
  8. 3-col `0.5px`-divided Facts Strip (`64px` metrics: `MIT`, `3 + web`, `Any agent`).
  9. `3 + 2` centered Testimonials (`405px` cards) → Split `320px / 760px` FAQ accordion → `317px` `bg-card` Footer.
- **Pitfall Caught & Avoided:** Always apply `overflow-x: clip` on root containers so off-canvas mockups/masks never trigger a horizontal scrollbar; audit community quotes for consistent product naming.

## 5. `https://cgventura.com/` — Institutional Dark Finance
- **Stack:** Tailwind v4.3.3 + Base UI (`Mona Sans Variable`, forced `.dark`).
- **Flow (`5766px` total):**
  1. Fixed glass pill scroll-spy navbar (`92px` → compact on scroll).
  2. `min-h-svh` (`800px`) WebGL bronze/gold sculpted canvas hero + bottom split lockup.
  3. About (`max-w-4xl` `2-col` `4:5` dark photography cards with `26px` radius + bottom scrim).
  4. Thesis: Two-tone `h2` (`"Buy wonderful companies."` / `"Hedge with gold."`) + offset 6-col bento (`3` top, `2` centered bottom) with `32%` grain overlay + `148×148` `conic-gradient` metallic icon medallions.
  5. Milestone: `2-col` photo/story card + 7-year (`2019–2025`) sliding-pill tab bar.
  6. Public Portfolio: `320px` left rail (4 KPI cards) + right dual-line SVG performance chart (gold `#EFB100` vs violet `#B897E6`, `<input type="range">` crosshair scrubber, 6 sliding timeframe pills `1W–All`) + 7-column `tabular-nums` Holdings table.
  7. Split Contact (`py: 112px`) + 4-col regulatory disclaimer Footer (`44px` links).
- **Pitfall Caught & Avoided:** Clamp chart endpoint tooltips inside container bounds during timeframe transitions so labels never clip on the right edge.

## 6. `https://mayar.id/pos` — Fintech / Interactive POS SaaS
- **Stack:** Container-query `.mpos` system (`Plus Jakarta Sans`) hosted in Framer shell.
- **Flow (`8819px` total):**
  1. Hero (`.screen-bg` soft radial indigo/pink wash): Eyebrow pill, `60px/1.05` H1, `560px` lead, `48px` `#253CE2` primary + ghost CTA, 3-step live progress rail (`1 Pilih produk > 2 Bayar > 3 Cek pesanan`), and an `1100×844` iPad bezel running a live `1024×768` interactive POS app (search, filters, stock-out states, live cart, pulsing `Bayar` cue, QRIS modal).
  2. `3×2` Feature Bento (`20px` radius): Code-rendered HTML/CSS mini-UI panels floated inside `299px` nature backdrops above `23×27px` copy blocks.
  3. 4-Tab Multi-Device Showcase (`Laporan`, `Pesanan`, `Produk`, `Denah meja`) cross-fading iMac, iPad, and iPhone simultaneously (`200ms`).
  4. Cross-Device Parity (`412px` copy/checklist + layered hardware stage).
  5. 3-Step Onboarding (3 Android phone frames in nature cards + 3-col bordered reassurance strip).
  6. Split FAQ (`440px` heading + WhatsApp card left, 9 `grid-template-rows` accordions right) → Lifestyle photo CTA with `80%` white scrim → Full-bleed `#0C54EC` Footer.
- **Pitfall Caught & Avoided:** Keep navbar/footer shell tokens (brand blue, font, container max-width) unified with page body tokens to avoid visual seam drift.
