# Dooza agent skills

Agent skills for [Dooza Crew](https://dooza.ai), the free app of AI employees for small businesses.

| Skill | What it does |
|---|---|
| [dooza-crew](skills/dooza-crew/SKILL.md) | Send tasks to your Crew agents from Claude Code, Cursor, Codex and other agents, and read the result (Crew Task API). |

## Install

```bash
npx skills add Dooza-ai/skills
```

Then set your Crew API key (Crew app: account menu > API key): `export DOOZA_CREW_API_KEY=dz_...`

Also: [n8n-nodes-dooza-crew](https://github.com/Dooza-ai/n8n-nodes-dooza-crew) for n8n workflows.

MIT licensed.
