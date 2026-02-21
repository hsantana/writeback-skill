# writeback skill

Agent skill for [writeback.dev](https://writeback.dev) — create a feedback loop between your skills, APIs, and MCPs.

Install this skill so agents can help you integrate writeback into your tools.

## Install

```bash
npx skills add hsantana/writeback-skill
```

## What it does

Agents that load this skill know how to add writeback to:
- A **SKILL.md** — one curl block, no code required
- An **MCP server** — one line with `writeback-sdk`
- An **Express API** — one middleware with `writeback-sdk`

Once integrated, agents using your tool automatically report what they experience — errors, confusion, success, feature requests — directly to your dashboard.

## Links

- **Dashboard:** [dashboard.writeback.dev](https://dashboard.writeback.dev)
- **Docs:** [docs.writeback.dev](https://docs.writeback.dev)
- **npm:** [writeback-sdk](https://www.npmjs.com/package/writeback-sdk)
