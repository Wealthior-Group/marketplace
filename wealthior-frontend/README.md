# wealthior-frontend

Wealthior's anti-AI-slop ruleset for React and Next.js projects.

Every AI-generated codebase looks the same: shadcn defaults, Feather/Lucide
icons, hex `#000` text, the same five tailwind colors. This plugin nudges
Claude away from those defaults so your project doesn't end up
indistinguishable from every other generated app.

## What's inside (v0.2.0)

- **Skill — `no-lucide-react-icons`** — hard-blocks every `lucide-react`
  import and steers Claude toward [Phosphor Icons](https://phosphoricons.com/)
  (`@phosphor-icons/react`). 6 weights, 9000+ icons, distinctive character,
  still MIT and tree-shakable. Triggers whenever a React / Next.js project
  imports `lucide-react`, runs `npm install lucide-react`, or asks Claude to
  add an SVG icon.

- **Agent — `anti-slop-reviewer`** — invokable subagent that audits
  React/Next.js components on a 10-point visual-layer rubric: icons,
  colors, typography, radius, shadows, motion, emoji-as-icons, default
  shadcn primitives, inline SVGs, dark mode. Returns ASCII review table
  with FAIL/WARN/PASS per check + file:line refs + concrete rewrites.
  Read-only — no auto-fix.

More to follow:
- Skill: `no-default-shadcn-colors`
- Skill: `editorial-typography`
- Skill: `motion-restraint`

## Install

```bash
/plugin marketplace add Wealthior-Group/marketplace
/plugin install wealthior-frontend@wealthior
```

## When things trigger

**Skills** auto-load based on their `description` — no manual activation.
Open a React/Next file, import an icon library, or ask Claude to add
icons, and the relevant skill kicks in.

**The agent** runs when you invoke it explicitly:

> *"Use the anti-slop-reviewer agent on apps/web/components/site-header.tsx"*

or after a UI change:

> *"Review the changes for AI slop."*

You can also force-trigger any skill by mentioning it:
*"use the no-lucide-react-icons skill"*.

## License

MIT — fork and adapt the rules for your team's aesthetic.
