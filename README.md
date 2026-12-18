# fan-ui

Personal UI/UX design engineering skill pack & anti-slop plugin for AI coding agents (**Antigravity**, Claude Code, Cursor, Codex).

Bundles **7 progressive-disclosure UI/UX skills**, **1 compact always-on core guardrail** (`rules/AGENTS.md`), and **190+ reference guides & audit scripts** in a single searchable repository.

---

## Included Skills & Guardrails

| Component | Path | Files | Focus |
|---|---|---:|---|
| **Core Anti-Slop Guardrail** | [`rules/AGENTS.md`](./rules/AGENTS.md) | 1 | Always-on design prohibitions, clean typography (zero decorative status dots), calm mobile layouts, theme-matched dropdowns, Dark/Light parity, full-scroll + interactive states, and 1:1–3× SVG QA rules |
| **Faiz Design Craft** | [`skills/faiz-design-craft/`](./skills/faiz-design-craft/SKILL.md) | 5 | Distilled from 6 live production sites (`faizintifada.com`, `absenin.id`, `isometricon.com`, `usetroupe.dev`, `cgventura.com`, `mayar.id/pos`) — exact tokens, `.shadow-emboss` semi-3D buttons, `0.5px` hairlines, styled dropdowns, CSS/WAAPI motion & FigCraft precision math |
| **Anti-Slop Design** | [`skills/anti-slop-design/`](./skills/anti-slop-design/SKILL.md) | 14 | Visual, layout, mobile, copywriting, accessibility & WCAG contrast audit script (`miqdadbadjuber/anti-slop`) |
| **Interface Craft** | [`skills/interface-craft/`](./skills/interface-craft/SKILL.md) | 63 | Design systems, OKLCH color tokens, typography, layout rhythm, surfaces, Figma handoff, visual reverse-engineering & audits (`jakubkrehel/skills`) |
| **Emil Motion & Design Eng** | [`skills/emil-motion-design-eng/`](./skills/emil-motion-design-eng/SKILL.md) | 32 | Springs, choreography, gestures, mobile-native feel, Sonner toasts, UI libraries & stress-testing (`emilkowalski/skills` / `aiforui.dev`) |
| **UI Skills — Motion & Baseline** | [`skills/ui-skills-motion-baseline/`](./skills/ui-skills-motion-baseline/SKILL.md) | 15 | Strict UI baseline, compositor-only motion budgets, accessibility, `DESIGN.md` exemplars & software frames (`ibelick/ui-skills`) |
| **High-Taste Frontend** | [`skills/high-taste-frontend/`](./skills/high-taste-frontend/SKILL.md) | 39 | Editorial layout variance, compounding micro-polish, shadcn/UI composition, React View Transitions & dither/grain textures (`julianromli/ai-skills`) |
| **Logo & Brand Craft** | [`skills/logo-brand-craft/`](./skills/logo-brand-craft/SKILL.md) | 24 | Geometric SVG logo workflow, optical audits, brand guidelines & 7 Python SVG preview/export scripts (`kaankiziltug/logo-design-skill`) |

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
    ├── high-taste-frontend/
    ├── interface-craft/
    ├── logo-brand-craft/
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
