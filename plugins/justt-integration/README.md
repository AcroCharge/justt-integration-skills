# Justt integration

Official skills that teach your AI coding agent to integrate your system with [Justt](https://justt.ai).

## Install

Follow the guide for [Claude Code](https://github.com/AcroCharge/justt-integration-skills/blob/main/docs/agents/claude-code.md), [Codex](https://github.com/AcroCharge/justt-integration-skills/blob/main/docs/agents/codex.md), [Grok Build (formerly Cursor)](https://github.com/AcroCharge/justt-integration-skills/blob/main/docs/agents/grok-build.md), [GitHub Copilot](https://github.com/AcroCharge/justt-integration-skills/blob/main/docs/agents/github-copilot.md), [Antigravity and Gemini CLI](https://github.com/AcroCharge/justt-integration-skills/blob/main/docs/agents/antigravity.md) or [other agents](https://github.com/AcroCharge/justt-integration-skills/blob/main/docs/agents/other-agents.md).

## Skills

| Skill | Use it to |
| --- | --- |
| `find-justt-enrichment-data` | Work out where the data Justt needs lives in your databases, warehouse, CRM and other systems, and how to join it to a chargeback |
| `enrich-justt-chargebacks` | Send your order, customer and delivery data to Justt with `PATCH /chargebacks/{id}` |
| `receive-justt-webhooks` | Receive and verify Justt webhooks such as `chargeback.created` |

## Before you start

1. **Create an API key** in the Hub under Developer → API Integration. For development, use a [sandbox account](https://developers.justt.ai/docs/sandbox-environment). The agent uses it to read the list of data points Justt needs, which is specific to your account. Without a key, export the list as both JSON and CSV from [your data points page](https://app.justt.ai/datapoints-list) instead.
2. **Decide what the agent may explore.** To find your data, the agent uses the access you give it: your code, a database or warehouse command-line tool, or MCP connectors for systems such as your CRM. Use read-only access. For systems it cannot reach, it gives you queries or questions to pass on.
3. **Keep secrets out of the chat.** Store the API key and webhook signing secret the way your project already stores secrets.

## Use

Open your agent in your project and describe what you want:

> Integrate us with Justt. When a chargeback is created, send our order data. The API key is in the JUSTT_API_KEY environment variable.

If you do not know yet where the data is:

> Get our Justt data points and find where we have this data. We use Postgres, Snowflake and a CRM.

The agent reads your code, proposes a mapping from Justt's fields to your data, and asks about anything it cannot work out.

If it does not pick up a skill by itself, name the skill in your request. In Codex, always do this.

## Help

- [Developer documentation](https://developers.justt.ai)
- [Contact Justt](https://developers.justt.ai/docs/contact-us)

## License

[MIT](LICENSE)
