# fan-ui

Personal UI/UX design engineering skill pack & anti-slop plugin for AI coding agents (**Antigravity**, Claude Code, Cursor, Codex).

Bundles **13 progressive-disclosure UI/UX, motion & design-interview skills**, **1 compact always-on core guardrail** (`rules/AGENTS.md`), and **270+ reference guides & audit scripts** in a single searchable repository.

---

## Included Skills & Guardrails

| Component | Path | Files | Focus |
|---|---|---:|---|
| **Core Anti-Slop Guardrail** | [`rules/AGENTS.md`](./rules/AGENTS.md) | 1 | Always-on design prohibitions, clean typography (zero decorative status dots), calm mobile layouts, theme-matched dropdowns, Dark/Light parity, full-scroll + interactive states, and 1:1–3× SVG QA rules |
| **Faiz Design Craft** | [`skills/faiz-design-craft/`](./skills/faiz-design-craft/SKILL.md) | 5 | Distilled from 6 live production sites (`faizintifada.com`, `absenin.id`, `isometricon.com`, `usetroupe.dev`, `cgventura.com`, `mayar.id/pos`) — exact tokens, `.shadow-emboss` semi-3D buttons, `0.5px` hairlines, styled dropdowns, CSS/WAAPI motion & FigCraft precision math |
| **Interface Craft (`better-interface`)** | [`skills/interface-craft/`](./skills/interface-craft/SKILL.md) | 63 | Complete `jakubkrehel/skills` suite (`better-interface`, `better-ui`, `better-typography`, `better-colors`, `better-layout`, `better-motion`, `better-accessibility`, `better-writing`, Figma handoff & audits) |
| **UI Skills — Motion & Baseline** | [`skills/ui-skills-motion-baseline/`](./skills/ui-skills-motion-baseline/SKILL.md) | 15 | Complete `ibelick/ui-skills` — baseline UI, compositor-only motion performance, accessibility, metadata, `DESIGN.md` exemplars, canvases & device frames |
| **Transitions.dev (3 Skills)** | [`skills/transitions-dev/`](./skills/transitions-dev/SKILL.md) · [`transitions-polish`](./skills/transitions-polish/SKILL.md) · [`transitions-ui-generation`](./skills/transitions-ui-generation/SKILL.md) | 71 | Complete `Jakubantalik/transitions.dev` — 43+ pure CSS `.t-*` transition recipes, motion polish & token-driven UI generation with `prefers-reduced-motion` |
| **Emil Motion & Design Eng** | [`skills/emil-motion-design-eng/`](./skills/emil-motion-design-eng/SKILL.md) | 32 | Springs, choreography, gestures, mobile-native feel, Sonner toasts, UI libraries & stress-testing (`emilkowalski/skills` / `aiforui.dev`) |
| **High-Taste Frontend** | [`skills/high-taste-frontend/`](./skills/high-taste-frontend/SKILL.md) | 39 | Editorial layout variance, compounding micro-polish, shadcn/UI composition, React View Transitions & dither/grain textures (`julianromli/ai-skills`) |
| **Anti-Slop Design** | [`skills/anti-slop-design/`](./skills/anti-slop-design/SKILL.md) | 14 | Visual, layout, mobile, copywriting, accessibility & WCAG contrast audit script (`miqdadbadjuber/anti-slop`) |
| **Logo & Brand Craft** | [`skills/logo-brand-craft/`](./skills/logo-brand-craft/SKILL.md) | 24 | Geometric SVG logo workflow, optical audits, brand guidelines & 7 Python SVG preview/export scripts (`kaankiziltug/logo-design-skill`) |
| **Matt Pocock Grilling (3 Skills)** | [`skills/grilling/`](./skills/grilling/SKILL.md) · [`grill-me`](./skills/grill-me/SKILL.md) · [`grill-with-docs`](./skills/grill-with-docs/SKILL.md) | 6 | Relentless design-tree interview workflow to stress-test UI/architecture decisions and generate ADRs before building |

---

## Repository Structure

```text
fan-ui/
├── plugin.json
├── README.md
├── assets/
│   └── logo.svg
├── rules/
│   └── AGENTS.md
└── skills/
    ├── anti-slop-design/
    ├── emil-motion-design-eng/
    ├── faiz-design-craft/
    ├── grill-me/
    ├── grill-with-docs/
    ├── grilling/
    ├── high-taste-frontend/
    ├── interface-craft/
    ├── logo-brand-craft/
    ├── transitions-dev/
    ├── transitions-polish/
    ├── transitions-ui-generation/
    └── ui-skills-motion-baseline/
```

---

## Quick Setup (Any Machine)

### Antigravity (Global Plugin)
Clone directly into your Antigravity plugins directory:

```bash
git clone https://github.com/irfannaya/fan-ui.git ~/.gemini/config/plugins/fan-ui
```

### Project-Local Skills (`.agents/`)
Copy or clone into any repository's `.agents/` folder so the skills and `AGENTS.md` apply automatically for that project.
