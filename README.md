# Justt integration skills

Official skills that teach your AI coding agent to integrate your system with [Justt](https://justt.ai). They follow the open [Agent Skills](https://agentskills.io) format, so they work with any agent that supports it.

| Skill | What it does |
| --- | --- |
| [find-justt-enrichment-data](plugins/justt-integration/skills/find-justt-enrichment-data/SKILL.md) | Finds where the data Justt needs lives in your systems and how to join it to a chargeback |
| [enrich-justt-chargebacks](plugins/justt-integration/skills/enrich-justt-chargebacks/SKILL.md) | Sends that data to Justt through its API |
| [receive-justt-webhooks](plugins/justt-integration/skills/receive-justt-webhooks/SKILL.md) | Adds an endpoint that receives and verifies Justt webhooks |

## Install

Follow the guide for your agent:

- [Claude Code](docs/agents/claude-code.md)
- [Codex](docs/agents/codex.md)
- [Grok Build (formerly Cursor)](docs/agents/grok-build.md)
- [GitHub Copilot](docs/agents/github-copilot.md)
- [Antigravity and Gemini CLI](docs/agents/antigravity.md)
- [Other agents](docs/agents/other-agents.md)

Then see [what to prepare and what to ask for](plugins/justt-integration/README.md#before-you-start).

## Contributing

The skills in `plugins/justt-integration/skills` are shared by every agent. Keep them neutral: do not name an agent, its tools or its commands. Anything specific to one agent goes in its guide in `docs/agents`.

| File | Read by |
| --- | --- |
| `plugins/justt-integration/plugin.json` | Codex and other agents that support [Agent Plugins](https://agent-plugins.org) |
| `plugins/justt-integration/.claude-plugin/plugin.json` | Claude Code |
| `.agents/plugins/marketplace.json` | Codex |
| `.claude-plugin/marketplace.json` | Claude Code |

Raise `version` in **both** `plugin.json` files with every release, to the same value. Plugin users do not get changes without it.

Check your changes before opening a pull request:

```bash
claude plugin validate --profile directory --strict plugins/justt-integration
npx skills add . --list
```

The second command should find all three skills.

## Help

- [Developer documentation](https://developers.justt.ai)
- [Contact Justt](https://developers.justt.ai/docs/contact-us)

## License

[MIT](LICENSE)
