# FigCraft & Figma Precision Engineering Playbook

On-demand engineering invariants and visual QA workflow for building pixel-faithful, zero-slop UI mockups and interactive state galleries in FigCraft / Figma.

---

## 1. FigCraft MCP Command & Property Invariants

- **`node.create` vs. `node.set` parameter nesting:** Place visual styles (`fill`, `fills`, `stroke`, `strokeWeight`, `cornerRadius`, `effects`, `fontFamily`, `fontSize`, `fontStyle`, `textAutoResize`, `opacity`) inside `props: { ... }` on `node.create`, and top-level on `node.set`.
- **Gradients require plural `fills`:** Never pass a gradient object to singular `fill` (which only accepts a `#hex` string, variable ref, or `null`). Always use:
  ```json
  "fills": [{
    "type": "linearGradient",
    "from": [0.5, 0],
    "to": [0.5, 1],
    "stops": [
      {"position": 0, "color": "#1C8CF7"},
      {"position": 1, "color": "#0D6DC9"}
    ]
  }]
  ```
- **Correct layer mutation commands:**
  - Delete layers: `edit.delete` with `{"ids": [...]}` (not `node.delete`).
  - Reorder z-index to top: `arrange.front` with `{"ids": [...]}` (not `order.bringToFront`).
  - Always pass explicit `"document": <id>` when multiple tabs/files are open.

---

## 2. Tactile Semi-3D `.shadow-emboss` Button Recipe (Dark Dev UI)

Never leave dark-mode primary CTAs as flat blue rectangles. Stack a vertical sheen gradient, subtle dark contour, top specular lip, bottom bevel, and elevation shadow:

- **Fill (`fills`):** `linearGradient` top `[0.5, 0]` `#1C8CF7` → bottom `[0.5, 1]` `#0D6DC9`
- **Outer Contour:** `stroke: "#09274A"`, `strokeWeight: 1`, `cornerRadius: 8`–`9`
- **Effects (`effects`):**
  1. Top specular highlight: `{type: "innerShadow", color: "#99D0FFA6", offset: [0, 1.5], radius: 0.5}`
  2. Bottom 3D bevel: `{type: "innerShadow", color: "#03234799", offset: [0, -2.5], radius: 0.5}`
  3. Ambient drop shadow: `{type: "dropShadow", color: "#00000099", offset: [0, 3], radius: 7}`
- Pair with crisp SVG vectors (4-pane Windows logo, `1.6px` stroked downward chevron `M1 1 L5 5 L9 1`, GitHub Octocat silhouette) rather than text characters (`▾`, circles).

---

## 3. SVG Vector Bounding-Box Normalization Math (0.0px Drift & Continuous Curves)

FigCraft normalizes every `vector` node's SVG path bounding box to `(0, 0, width, height)`. If multiple vector layers share a coordinate grid (e.g., 5 intensity shades of a 7×39 contribution heatmap) or split a continuous chart line at a crosshair (active segment vs. dimmed future segment), naive placement causes visible drift and vertical jumps.

**Exact Formula (Zero Drift / Zero Discontinuity):**
1. Compute the exact `(minX, minY, maxX, maxY)` of all coordinates inside each individual vector path.
2. Subtract `(minX, minY)` from every coordinate in that path so its local geometry starts cleanly at `(0, 0)`.
3. Place the FigCraft vector node at:
   - `x = baseX + minX`
   - `y = baseY + minY`
   - `width = maxX - minX`
   - `height = maxY - minY`
4. For rounded heatmap grids, keep the container frame at `cornerRadius: 0` (so corner cell `[0, 0]` is never clipped) and encode rounded squares (`rx = 2`) directly in the SVG path (`M x+r y h s-2r a r r 0 0 1 r r ... z`).
5. For chart scrubbers, place white-ringed series dots (`12×12px`, `2px #FFFFFF` stroke) at `(joinX - 6, joinY - 6)` so both curves join dead-center inside the dot.

---

## 4. Typography Wrapping, Icons & Micro-Spacing Discipline

- **Card Paragraph Wrapping:** FigCraft defaults text to `textAutoResize: "widthAndHeight"`, which causes multi-line copy to overflow right past card boundaries. Always set `textAutoResize: "height"` + explicit `width` (`cardWidth - horizontalPadding`) on wrapped paragraphs.
- **No Literal `\n` in `batch` Strings:** Avoid embedding `\n` in JSON `batch` text params where double-escaping can render literal `\n`. Create separate single-line Title and Body text layers—this also enables clean weight/color hierarchy (`SemiBold #0A0A0A` over `Regular #6B7280`).
- **Real Uniform SVG Stroke Icons Only:** Never use text/unicode/emoji placeholders (`𝕏`, `in`, `▶`, `gh`, `✉`, `↔`, `▾`, `✓`) or empty colored boxes for icons. Use uniform `1.5px` stroke SVG paths on an exact equal horizontal pitch (`40–42px` in dock bars), crisp SVG checkmarks in toast pills, `< >` double-chevrons in slider handles, and authentic brand glyphs inside tool icon tiles.
- **Symmetric Padding & Underline Boundaries:** Verify pills/toasts (`✓ Copied`, `Flip`, status chips, demo tooltips) have symmetric left/right padding (`textAlign: "center"` on full-width labels or mathematically centered icon+text pairs). Stop link underlines strictly under the word before trailing punctuation (`.`).
- **Clean Resting State vs. Dedicated Interactive States:** Never paste floating hover popovers on top of resting-state artboards where they cover prose. Build complete full-scroll resting pages (Header → Footer, trimmed flush with zero blank bottom tail) in Section `01`, and showcase hover previews, open dropdowns, modals, 3D flips, tooltips, morphing docks, and exact CSS/WAAPI timing specs in a dedicated Interactive States section.

---

## 5. Mandatory 3-Pass Visual QA Loop Before Saving

Never finish a FigCraft task from a single zoomed-out overview:
1. **Pass 1 (Full-Page Panorama):** Check section cadence, card balance, empty tails, and z-index stacking across all artboards.
2. **Pass 2 (1:1–3× Close-Up Audit):** Render zoomed screenshots (`scale: 2–3`) of primary `.shadow-emboss` buttons, pills/toasts, social icon bars, tool icons, multi-layer SVG grids, split chart curves, and wrapped card copy.
3. **Pass 3 (Fix, Re-Verify & Save):** Fix every detected flaw, re-screenshot every modified region to verify `0` regressions or leftover layers, and only then call `save_file`.
