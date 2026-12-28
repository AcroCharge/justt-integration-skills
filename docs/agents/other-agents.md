# Other agents

The skills follow the open [Agent Skills](https://agentskills.io) format: each one is a folder with a `SKILL.md` file, with no scripts and no dependencies.

## Install with a tool

With Node.js 22.20 or later, run this in your project and select your agent from the list:

```bash
npx skills add AcroCharge/justt-integration-skills
```

It supports OpenCode, Windsurf, Cline, Devin and [many more](https://github.com/vercel-labs/skills/blob/main/docs/agents.md). Add `-g` to install for all your projects. `skills` is a third-party tool that sends anonymous usage data; set `DISABLE_TELEMETRY=1` to turn that off.

## Install by hand

Copy the folders inside [`plugins/justt-integration/skills`](../../plugins/justt-integration/skills) to your agent's skills folder. Many agents read `.agents/skills/` in the project:

```bash
git clone https://github.com/AcroCharge/justt-integration-skills.git /tmp/justt-skills
mkdir -p .agents/skills
cp -R /tmp/justt-skills/plugins/justt-integration/skills/* .agents/skills/
```

## Agents without skills support

Give the agent the file for your task, as an attachment or a link:

- [find-justt-enrichment-data](https://raw.githubusercontent.com/AcroCharge/justt-integration-skills/main/plugins/justt-integration/skills/find-justt-enrichment-data/SKILL.md)
- [enrich-justt-chargebacks](https://raw.githubusercontent.com/AcroCharge/justt-integration-skills/main/plugins/justt-integration/skills/enrich-justt-chargebacks/SKILL.md)
- [receive-justt-webhooks](https://raw.githubusercontent.com/AcroCharge/justt-integration-skills/main/plugins/justt-integration/skills/receive-justt-webhooks/SKILL.md)

The skills refer to each other by name, so give it all three if the task covers more than one.
