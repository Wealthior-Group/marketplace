# wealthior-vercel

Wealthior Labs' Vercel toolkit — skills, agents and commands for shipping Next.js apps to Vercel
with confidence.

## What's inside (v0.1.0)

- **Skill — `vercel-deploy-checklist`** — 12-point pre-deploy audit. Triggers automatically when
  you're about to ship to production. Covers env vars, build output, SEO assets, security
  headers, runtime config, analytics, image/font optimization, redirects, rollback plan.

More to follow:
- Skill: `vercel-fluid-compute-tuning`
- Skill: `vercel-env-management`
- Command: `/vercel-promote`
- Agent: `vercel-build-debugger`

## Install

```bash
/plugin marketplace add Wealthior-Group/marketplace
/plugin install wealthior-vercel@marketplace
```

## How the deploy checklist triggers

Claude Code loads the skill automatically when you say things like:

- "ready to deploy"
- "ship it to production"
- "promote the preview"
- "go live"
- Or when you ask it to run `vercel --prod` / `vercel deploy --prod`

You can also force-trigger by mentioning it explicitly: *"run the vercel deploy checklist"*.

## License

MIT — fork and adapt for your team.
