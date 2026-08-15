# Agent Skills Directory

A curated, centralized directory of **free, downloadable AI-agent skills** — biased toward what
**marketers, product owners, founders, startup teams and sales** actually use: content, SEO,
copywriting, outreach, positioning, decks, research, docs and data.

Maintained by [ReachPill](https://reachpill.com). Browse it on the web at
**[reachpill.com/resources/skills](https://reachpill.com/resources/skills)**.

## What's a skill?

A skill is a packaged instruction set an AI agent loads to get good at a specific job — for
Claude Code and claude.ai that's a `SKILL.md` file (often with helper assets); Cursor has rules
files; other agents have their own equivalents. This directory indexes skills wherever they live,
with the owner, source repository, and a direct fetch URL when one exists.

## Using a skill

**Claude Code** — drop the skill into your skills folder and it loads automatically:

```bash
mkdir -p ~/.claude/skills/<slug>
curl -fsSL <skillUrl> -o ~/.claude/skills/<slug>/SKILL.md
```

(Project-scoped: use `.claude/skills/<slug>/` inside your repo instead. Skills with extra assets
are best installed by cloning their source repo and copying the skill's folder.)

**claude.ai** — download the `SKILL.md` (and any assets) and upload it under
Settings → Capabilities → Skills.

**Cursor / other agents** — follow the entry's `variants` link for the agent-specific file, or
the source repo's own install notes.

## The data

Everything lives in [`skills.json`](./skills.json) — one entry per skill:

```json
{
  "name": "…", "slug": "…", "description": "…", "category": "marketing",
  "agents": ["claude-code"], "owner": "…", "ownerUrl": "…",
  "repoUrl": "…", "skillUrl": "… direct SKILL.md or null …",
  "license": "MIT", "variants": [{ "agent": "cursor", "url": "…" }]
}
```

If the same skill exists for several agents it appears **once**, with the alternates under
`variants` — one skill, per-agent flavors.

## Contributing

PRs welcome: add an entry to `skills.json` (keep the shape above, verify your links, note the
license). Skills must be freely accessible — no paywalls, no sign-up walls.

## License & attribution

This directory (the JSON + docs) is MIT. **Each skill belongs to its owner** and carries its own
license — the entry links to both. We index; we don't relicense.
