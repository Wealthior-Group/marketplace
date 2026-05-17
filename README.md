# Wealthior Marketplace — public Claude Code plugins

The public catalog of Claude Code plugins, skills, agents, commands, hooks and MCP servers
curated by **Wealthior Labs**.

Web index: **[market.wealthior-group.ch](https://market.wealthior-group.ch)**

## Install

In any Claude Code session:

```bash
/plugin marketplace add Wealthior-Group/marketplace
/plugin install wealthior-vercel@marketplace
```

`/plugin list` shows everything installed.

## What's inside

```
.
├── .claude-plugin/
│   └── marketplace.json            ← registry manifest (Claude Code reads this)
└── <plugin-name>/                  ← one folder per plugin
    ├── .claude-plugin/plugin.json
    ├── skills/<skill>/SKILL.md
    └── README.md
```

Currently published:

- **`wealthior-vercel`** — Vercel toolkit. Skill: `vercel-deploy-checklist`.

## Submitting a plugin

Open a pull request:

1. Fork this repo.
2. Add `your-plugin/` at the root, including `.claude-plugin/plugin.json` and at least one skill,
   agent, command, hook or MCP entry.
3. Add your plugin to `.claude-plugin/marketplace.json`.
4. Open the PR. We review within 48 hours.

Full guide: [market.wealthior-group.ch/docs/guide](https://market.wealthior-group.ch/docs/guide).

## License

MIT — each plugin keeps its own license file. See individual plugin folders.

---

© 2026 Wealthior Group · Switzerland · [info@wealthior-group.ch](mailto:info@wealthior-group.ch)
