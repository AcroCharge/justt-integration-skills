# Claude Code

## Install

```bash
claude plugin install justt-integration --marketplace AcroCharge/justt-integration-skills
```

This needs Claude Code 2.1.292 or later. On an older version, run these inside Claude Code:

```
/plugin marketplace add AcroCharge/justt-integration-skills
/plugin install justt-integration@justt
```

## Use

Start a new session in your project and describe what you want. Claude picks the skill from your request. To choose one yourself, type its name:

```
/justt-integration:find-justt-enrichment-data
/justt-integration:enrich-justt-chargebacks
/justt-integration:receive-justt-webhooks
```

## Update

```bash
claude plugin update justt-integration@justt
```

## Remove

```bash
claude plugin uninstall justt-integration@justt
```

[Claude Code plugin documentation](https://code.claude.com/docs/en/plugins)
