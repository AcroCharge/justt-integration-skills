# Justt integration skills

Official [Claude Code](https://code.claude.com) plugins for integrating your system with [Justt](https://justt.ai).

| Plugin | What it does |
| --- | --- |
| [justt-integration](plugins/justt-integration/README.md) | Find the data Justt needs in your systems, send it to Justt and receive Justt webhooks |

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

See the [plugin README](plugins/justt-integration/README.md) for what to prepare and how to use it.

## Contributing

Check your changes before opening a pull request:

```bash
claude plugin validate --profile directory --strict plugins/justt-integration
```

Raise `version` in `plugins/justt-integration/.claude-plugin/plugin.json` with every release. Users do not get changes without it.

## Help

- [Developer documentation](https://developers.justt.ai)
- [Contact Justt](https://developers.justt.ai/docs/contact-us)

## License

[MIT](LICENSE)
