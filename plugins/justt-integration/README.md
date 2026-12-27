# Justt integration

The official [Claude Code](https://code.claude.com) plugin for integrating your system with [Justt](https://justt.ai).

## Install

```bash
claude plugin install justt-integration --marketplace AcroCharge/justt-integration-skills
```

This needs Claude Code 2.1.292 or later. On an older version, run these inside Claude Code:

```
/plugin marketplace add AcroCharge/justt-integration-skills
/plugin install justt-integration@justt
```

To get a newer version later, run `claude plugin update justt-integration@justt`.

## Skills

| Skill | Use it to |
| --- | --- |
| `find-enrichment-data` | Work out where the data Justt needs lives in your databases, warehouse, CRM and other systems, and how to join it to a chargeback |
| `enrich-chargebacks` | Send your order, customer and delivery data to Justt with `PATCH /chargebacks/{id}` |
| `receive-webhooks` | Receive and verify Justt webhooks such as `chargeback.created` |

## Before you start

1. **Export your data points.** The fields Justt needs are specific to your account. Open [your data points page](https://app.justt.ai/datapoints-list), export the list as both **JSON** and **CSV** (or **Download CSV** if that is the only option) and save the files where Claude Code can read them.
2. **Create an API key** in the Hub under Developer → API Integration. For development, use a [sandbox account](https://developers.justt.ai/docs/sandbox-environment).
3. **Decide what Claude may explore.** To find your data, Claude uses the access you give it: your code, a database or warehouse command-line tool, or MCP connectors for systems such as your CRM. Use read-only access. For systems it cannot reach, it gives you queries or questions to pass on.
4. **Keep secrets out of the chat.** Store the API key and webhook signing secret the way your project already stores secrets.

## Use

Open Claude Code in your project and describe what you want:

> Integrate us with Justt. When a chargeback is created, send our order data. The data points export is in ./justt-data-points.json.

If you do not know yet where the data is:

> Here is our Justt data points export. Find where we have this data. We use Postgres, Snowflake and a CRM.

Claude reads your code, proposes a mapping from Justt's fields to your data, and asks about anything it cannot work out.

## Help

- [Developer documentation](https://developers.justt.ai)
- [Contact Justt](https://developers.justt.ai/docs/contact-us)

## License

[MIT](LICENSE)
