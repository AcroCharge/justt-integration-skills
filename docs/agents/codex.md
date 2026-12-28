# Codex

## Install

For Codex CLI:

```bash
codex plugin marketplace add AcroCharge/justt-integration-skills
codex plugin add justt-integration@justt
```

The Codex IDE extension does not support plugins. Install the skills on their own instead, which needs Node.js 22.20 or later:

```bash
npx skills add AcroCharge/justt-integration-skills --skill '*' -a codex -g
```

Use one method, not both, or every skill is listed twice.

## Use

Start a new session in your project. **Name the skill in your request.** From version 0.176.0, Codex CLI shows the model only the names of skills, not their descriptions, so it may not pick the right one by itself.

Type `$` and select the skill, or run `/skills`:

| Installed as | Skill names |
| --- | --- |
| Plugin | `$justt-integration:find-justt-enrichment-data`, `$justt-integration:enrich-justt-chargebacks`, `$justt-integration:receive-justt-webhooks` |
| Skills only | `$find-justt-enrichment-data`, `$enrich-justt-chargebacks`, `$receive-justt-webhooks` |

For example:

> $justt-integration:enrich-justt-chargebacks Send Justt the data it needs for new chargebacks.

To let Codex choose by description, add this to `~/.codex/config.toml` and restart Codex:

```toml
[features]
omit_skill_descriptions = false
```

If the sandbox blocks the network, Codex asks for approval before it calls `api.justt.ai`.

## Update

```bash
codex plugin marketplace upgrade justt
```

For the skills-only install, run `npx skills update -g`.

## Remove

```bash
codex plugin remove justt-integration@justt
```

[Codex skills documentation](https://developers.openai.com/codex/skills)
