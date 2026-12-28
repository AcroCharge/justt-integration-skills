# Antigravity and Gemini CLI

## Install

This needs Node.js 22.20 or later. For Antigravity (app, CLI and IDE):

```bash
npx skills add AcroCharge/justt-integration-skills --skill '*' -a antigravity -a antigravity-cli -g
```

For Gemini CLI:

```bash
npx skills add AcroCharge/justt-integration-skills --skill '*' -a gemini-cli -g
```

Leave out `-g` to install in the current project instead, in `.agents/skills/`. Commit that folder to use the skills with Antigravity's remote agents.

## Use

Start a new session in your project and describe what you want.

- **Antigravity**: to choose a skill yourself, type `/` and its name, such as `/enrich-justt-chargebacks`. After installing during a CLI session, run `/skills reload`.
- **Gemini CLI**: `/skills list` shows what is installed. Gemini asks for your approval before it uses a skill.

## Update

```bash
npx skills update -g
```

## Remove

```bash
npx skills remove find-justt-enrichment-data enrich-justt-chargebacks receive-justt-webhooks -g
```

Documentation: [Antigravity skills](https://antigravity.google/docs/skills), [Gemini CLI skills](https://geminicli.com/docs/cli/skills/)
