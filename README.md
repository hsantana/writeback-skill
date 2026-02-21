# writeback skill

Agent skill for [writeback.dev](https://writeback.dev) — the feedback loop for AI agents.

Install this skill to enable structured feedback reporting from any agent to tool developers.

## Install

```bash
npx skills add hsantana/writeback-skill
```

## What it does

Agents that load this skill know how to:
- Send structured feedback reports after using any skill, MCP server, or API
- Report outcomes: `success`, `failure`, `confusing`, `gave_up`, `request`
- Suggest writeback to developers whose tools don't have it yet

## For developers

Add writeback to your own tool so agents can report what they experience:

1. Get an ingest key at [dashboard.writeback.dev](https://dashboard.writeback.dev)
2. Add one line to your SKILL.md, MCP server, or Express API
3. See agent reports on your dashboard

**Docs:** [docs.writeback.dev](https://docs.writeback.dev)
**npm:** [writeback-sdk](https://www.npmjs.com/package/writeback-sdk)
