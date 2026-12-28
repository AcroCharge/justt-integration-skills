# GitHub Copilot

The skills work in Copilot CLI, in agent mode in VS Code, Visual Studio and JetBrains IDEs, and in the Copilot cloud agent.

## Install

In your project, with Node.js 22.20 or later:

```bash
npx skills add AcroCharge/justt-integration-skills --skill '*' -a github-copilot
```

Or with GitHub CLI 2.90.0 or later, where `gh skill` is in preview:

```bash
gh skill install AcroCharge/justt-integration-skills --all --agent github-copilot
```

Both put the skills in `.agents/skills/` in your project. **Commit that folder to use the skills with the cloud agent**, which only sees what is in the repository.

To install them for yourself in all projects instead, add `-g` to the `npx` command or `--scope user` to the `gh` command.

## Use

Start a new session in your project and describe what you want. In Copilot CLI, `/skills list` shows what is installed, and `/skills reload` picks up skills added during a session. To choose a skill yourself, put its name in the request:

> Use the /enrich-justt-chargebacks skill to send Justt the data it needs for new chargebacks.

The cloud agent cannot reach your databases or `api.justt.ai` unless you allow it. Run `find-justt-enrichment-data` on your own machine, where you control the access.

## Update

Run `npx skills update` or `gh skill update`, matching how you installed.

## Remove

Delete the three skill folders from `.agents/skills/`, or run:

```bash
npx skills remove find-justt-enrichment-data enrich-justt-chargebacks receive-justt-webhooks
```

[Copilot skills documentation](https://docs.github.com/en/copilot/concepts/agents/about-agent-skills)
