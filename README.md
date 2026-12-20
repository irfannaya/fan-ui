# fan-ui

Personal UI/UX design engineering skill pack & anti-slop plugin for AI coding agents (**Antigravity**, Claude Code, Cursor, Codex).

Bundles **24 progressive-disclosure UI/UX, motion, audit, React/RN & design-interview skills**, **1 compact always-on core guardrail** (`rules/AGENTS.md`), and **420+ reference guides & audit scripts** in a single searchable repository.

---

## Included Skills & Guardrails

### Core Guardrail
| Component | Path | Files | Focus |
|---|---|---:|---|
| **Core Anti-Slop Guardrail** | [`rules/AGENTS.md`](./rules/AGENTS.md) | 1 | Always-on design prohibitions, clean typography (zero decorative status dots), calm mobile layouts, theme-matched dropdowns, Dark/Light parity, full-scroll + interactive states, and 1:1–3× SVG QA rules |

### Umbrella Design Systems & Motion Packs
| Skill | Path | Files | Source / Focus |
|---|---|---:|---|
| **Faiz Design Craft** | [`skills/faiz-design-craft/`](./skills/faiz-design-craft/SKILL.md) | 5 | Distilled from 6 live production sites (`faizintifada.com`, `absenin.id`, `isometricon.com`, `usetroupe.dev`, `cgventura.com`, `mayar.id/pos`) — exact tokens, `.shadow-emboss` semi-3D buttons, `0.5px` hairlines, styled dropdowns, CSS/WAAPI motion & FigCraft precision math |
| **Interface Craft (`better-interface`)** | [`skills/interface-craft/`](./skills/interface-craft/SKILL.md) | 63 | `jakubkrehel/skills` — `better-interface`, `better-ui`, `better-typography`, `better-colors`, `better-layout`, `better-motion`, `better-accessibility`, `better-writing`, `break`, `build-design`, `explain-interface`, `interface-review`, `state-machine`, `variant` |
| **Viewport Audit** | [`skills/viewport-audit/`](./skills/viewport-audit/SKILL.md) | 9 | `jakubkrehel/skills` — multi-viewport layout & regression audit with `measure.js` & `sweep.mjs` |
| **High-Taste Frontend** | [`skills/high-taste-frontend/`](./skills/high-taste-frontend/SKILL.md) | 39 | `julianromli/ai-skills` — editorial variance, `shadcn`, `composition-patterns`, `react-view-transitions`, `grainy-gradient`, `skeleton-dither`, `clone-website`, `make-interfaces-feel-better`, `ui-ux-pro-max` |
| **UI Skills — Motion & Baseline** | [`skills/ui-skills-motion-baseline/`](./skills/ui-skills-motion-baseline/SKILL.md) | 15 | `ibelick/ui-skills` — baseline UI, compositor-only motion performance, accessibility, metadata, `DESIGN.md` exemplars, canvases & device frames |
| **Transitions.dev (3 Skills)** | [`transitions-dev`](./skills/transitions-dev/SKILL.md) · [`transitions-polish`](./skills/transitions-polish/SKILL.md) · [`transitions-ui-generation`](./skills/transitions-ui-generation/SKILL.md) | 71 | `Jakubantalik/transitions.dev` — 43+ pure CSS `.t-*` transition recipes, motion polish & token-driven UI generation with `prefers-reduced-motion` |
| **Emil Motion & Design Eng** | [`skills/emil-motion-design-eng/`](./skills/emil-motion-design-eng/SKILL.md) | 32 | `emilkowalski/skills` / `aiforui.dev` — springs, choreography, gestures, mobile-native feel, Sonner toasts & stress-testing |
| **Anti-Slop Design** | [`skills/anti-slop-design/`](./skills/anti-slop-design/SKILL.md) | 14 | `miqdadbadjuber/anti-slop` — visual, layout, mobile, copywriting, accessibility & WCAG contrast audit script |
| **Logo & Brand Craft** | [`skills/logo-brand-craft/`](./skills/logo-brand-craft/SKILL.md) | 24 | `kaankiziltug/logo-design-skill` — geometric SVG logo workflow, optical audits, brand guidelines & 7 Python SVG scripts |

### Specialist UI Micro-Craft, Audits & React/RN (`julianromli/ai-skills`)
| Skill | Path | Files | Focus |
|---|---|---:|---|
| **Color Audit** | [`skills/color-audit/`](./skills/color-audit/SKILL.md) | 10 | Screen color & contrast auditing with Python/JS capture & probe scripts |
| **Design Process** | [`skills/design-process/`](./skills/design-process/SKILL.md) | 1 | Structured UI design engineering workflow |
| **Flat Isometric Motion** | [`skills/flat-isometric-motion/`](./skills/flat-isometric-motion/SKILL.md) | 8 | Isometric projection & flat motion choreography |
| **Morphing Avatar Menu** | [`skills/morphing-avatar-menu/`](./skills/morphing-avatar-menu/SKILL.md) | 1 | 3-stage `clip-path` morphing contact dock (`faizintifada.com`) |
| **Plus-Lighter Text** | [`skills/plus-lighter-text/`](./skills/plus-lighter-text/SKILL.md) | 4 | Optical `mix-blend-mode: plus-lighter` text craft |
| **Nice Scrollbar & Gutter** | [`nice-scrollbar`](./skills/nice-scrollbar/SKILL.md) · [`scrollbar-gutter`](./skills/scrollbar-gutter/SKILL.md) | 2 | Subtle cross-browser scrollbars & zero layout-shift scrollbar gutters |
| **Sidebar Polish** | [`skills/sidebar-polish/`](./skills/sidebar-polish/SKILL.md) | 1 | Crisp sidebar interaction, spacing & collapse details |
| **React & React Native UI** | [`react-best-practices`](./skills/react-best-practices/SKILL.md) · [`react-native-skills`](./skills/react-native-skills/SKILL.md) | 118 | Production React web & React Native/Expo UI performance and component patterns |

### Design Interview & Architecture (`mattpocock`)
| Skill | Path | Files | Focus |
|---|---|---:|---|
| **Matt Pocock Grilling (3 Skills)** | [`grilling`](./skills/grilling/SKILL.md) · [`grill-me`](./skills/grill-me/SKILL.md) · [`grill-with-docs`](./skills/grill-with-docs/SKILL.md) | 6 | Relentless design-tree interview workflow to stress-test UI/architecture decisions and generate ADRs before building |

---

## Quick Setup (Any Machine)

### Antigravity (Global Plugin)
```bash
git clone https://github.com/irfannaya/fan-ui.git ~/.gemini/config/plugins/fan-ui
```

### Project-Local Skills (`.agents/`)
Copy or clone into any repository's `.agents/` folder so the skills and `AGENTS.md` apply automatically for that project.
