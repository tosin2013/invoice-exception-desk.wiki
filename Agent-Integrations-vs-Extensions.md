# Agent Integrations vs Extensions

> **Stub.** This page will be expanded later.

According to the [Spec Kit README](https://github.com/github/spec-kit#capabilities):

- **Integration**: connects Spec Kit to a coding agent, or switches between agents (e.g. `specify init … --integration copilot`). [Reference](https://github.github.io/spec-kit/integrations/)
- **Extension**: adds a command, quality gate, or whole process (e.g. `specify extension add bug`). [Reference](https://github.github.io/spec-kit/reference/extensions.html)

Rule of thumb: an integration picks *which agent*, and an extension adds *what it can do*.

## Presets, workflows, and bundles

Per the same [Spec Kit README](https://github.com/github/spec-kit#capabilities), three more building blocks sit next to integrations and extensions:

- **Preset**: adapts templates, commands, terminology, or methodology, for example to enforce an organizational or regulatory standard such as traceability in plans. [Reference](https://github.github.io/spec-kit/reference/presets.html)
- **Workflow**: automates prompts, commands, gates, and shell tasks; an overlay changes an installed workflow without forking it. [Reference](https://github.github.io/spec-kit/reference/workflows.html)
- **Bundle**: packages extensions, presets, workflows, and workflow steps into one curated setup for a role or team. [Reference](https://github.github.io/spec-kit/reference/bundles.html)

You can browse community ones with `specify preset search`, `specify workflow search`, and `specify bundle search`; catalog listings aren't audits, so review the source before installing.

**What this project uses:** the OpenCode integration, and from L5 on the Ralph Loop extension. On `l5-setup`, `specify init` also installed the bundled "Full SDD Cycle" workflow (`.specify/workflows/speckit/`), but the guide doesn't use it. No presets or bundles.

Back to [[Home]].
