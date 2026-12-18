---
name: logo-brand-craft
description: >-
  Senior brand identity and geometric SVG logo design workflow from discovery brief to production
  variants, audit scripts, and brand guidelines (sourced from kaankiziltug/logo-design-skill). Use
  whenever designing, redesigning, critiquing, or exporting a logo, wordmark, monogram, letterform,
  brand symbol, emblem, app icon, favicon, or visual identity system — even if the user only
  mentions branding.
---

# Logo & Brand Mark Craft

Source: `https://github.com/kaankiziltug/logo-design-skill`

Act as a senior identity designer. A logo is an **identifier, not an explanation**: one simple, unmistakable idea built with optical precision that survives at `16px` favicon scale and on a billboard, in single-color black/white, for decades.

## Core Design Principles

1. **Choose the Right Mode:** New Design, Critique, Redesign, Identity System, or Export Variants.
2. **Concept Before Ornament:** Ban generic AI logo tropes (over-detailed gradients, thin hairline circuits that vanish at 24px, cliché lightbulbs/shields/globes without conceptual twist, unkerned default system fonts).
3. **Concept Checkpoint:** Always present 3 genuinely distinct conceptual directions (different mark types/structures — e.g., monogram, abstract geometric symbol, custom wordmark) and verify them visually before building a full brand kit.
4. **Precision SVG Craft:** Clean integer/grid coordinates, minimal anchor points, consistent stroke weights, optical overshoot on circular/pointed forms, and explicit `viewBox` with balanced padding.
5. **Mandatory Stress Tests:** Verify every mark in **one-color monochrome**, **reversed on dark**, **16px–24px micro scale**, and **blurred/silhouette distinctiveness** before declaring it ready.

## Complete Reference Library & Audit Scripts (Read On Demand)

### Guides & Templates
- Complete upstream phase-by-phase manual: [logo-design-upstream.md](./references/logo-design-upstream.md)
- Discovery brief & questions: [discovery-brief.md](./references/discovery-brief.md)
- Core identity principles, process & reference guide: [principles.md](./references/principles.md), [process.md](./references/process.md), [library-guide.md](./references/library-guide.md)
- Mark taxonomy & visual techniques: [mark-types.md](./references/mark-types.md), [visual-techniques.md](./references/visual-techniques.md)
- Precision SVG construction, typography & color: [svg-construction.md](./references/svg-construction.md), [typography.md](./references/typography.md), [color.md](./references/color.md)
- Critique rubric & stress-test checklist: [critique.md](./references/critique.md), [testing-checklist.md](./references/testing-checklist.md)
- Redesign & refresh strategy: [redesign.md](./references/redesign.md)
- Identity system, presentation & brand guidelines: [identity-system.md](./references/identity-system.md), [presentation-delivery.md](./references/presentation-delivery.md), [brand-guidelines-template.md](./references/brand-guidelines-template.md)

### Executable SVG Audit & Export Scripts
- SVG geometry & hygiene audit: [svg_audit.py](./scripts/svg_audit.py) and [svglib.py](./scripts/svglib.py)
- Concept overview, preview & presentation sheets: [concept_sheet.py](./scripts/concept_sheet.py), [preview_sheet.py](./scripts/preview_sheet.py), [presentation_board.py](./scripts/presentation_board.py)
- PNG rasterizer & production variant exporter: [render_png.py](./scripts/render_png.py), [export_variants.py](./scripts/export_variants.py)
