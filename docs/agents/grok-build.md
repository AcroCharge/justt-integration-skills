# Grok Build (formerly Cursor)

Cursor was renamed Grok Build in November 2026. This guide covers its Agents Window and its Terminal UI.

## Install

This needs Node.js 22.20 or later:

```bash
npx skills add AcroCharge/justt-integration-skills --skill '*' -a cursor -g
```

It installs the skills in `~/.agents/skills/`, the one folder that both the Agents Window and the Terminal UI read.

**Cloud Agents and remote SSH sessions** do not get skills from that folder. To use the skills there, install them in your project and commit the files:

```bash
npx skills add AcroCharge/justt-integration-skills --skill '*' -a cursor
```

If you already installed the [Claude Code plugin](claude-code.md), the Terminal UI reads it and needs no separate install.

## Use

Start a new session in your project and describe what you want. To choose a skill yourself, type `/` and its name:

```
/find-justt-enrichment-data
/enrich-justt-chargebacks
/receive-justt-webhooks
```

## Update

Run `npx skills update -g`, or `npx skills update` in the project for a project install.

## Remove

```bash
npx skills remove find-justt-enrichment-data enrich-justt-chargebacks receive-justt-webhooks -g
```

Leave out `-g` for a project install.

[Grok Build skills documentation](https://docs.grok.com/build/agents-window/skills)
