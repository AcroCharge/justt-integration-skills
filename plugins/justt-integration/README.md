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
| `enrich-chargebacks` | Send your order, customer and delivery data to Justt with `PATCH /chargebacks/{id}` |
| `receive-webhooks` | Receive and verify Justt webhooks such as `chargeback.created` |

## Before you start

1. **Export your data points.** The fields Justt needs are specific to your account. Open [your data points page](https://app.justt.ai/datapoints-list), choose **Export List → JSON** (or **Download CSV** if that is the only option) and save the file where Claude Code can read it.
2. **Create an API key** in the Hub under Developer → API Integration. For development, use a [sandbox account](https://developers.justt.ai/docs/sandbox-environment).
3. **Keep secrets out of the chat.** Store the API key and webhook signing secret the way your project already stores secrets.

## Use

Open Claude Code in your project and describe what you want:

> Integrate us with Justt. When a chargeback is created, send our order data. The data points export is in ./justt-data-points.json.

Claude reads your code, proposes a mapping from Justt's fields to your data, and asks about anything it cannot work out.

## Help

- [Developer documentation](https://developers.justt.ai)
- [Contact Justt](https://developers.justt.ai/docs/contact-us)

## License

[MIT](LICENSE)
