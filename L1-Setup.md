# L1: Setup

> **Status: outline.** The sections marked TODO aren't written yet.

**Key terms**
- **Spec Kit**: GitHub's toolkit for *Spec-Driven Development (SDD)*, which means writing down *what* and *why* before deciding *how*.
- **`specify` CLI**: the terminal tool that sets up a Spec Kit project.
- **Integration**: the connection between Spec Kit and a specific coding agent (Copilot, OpenCode, …).
- **Constitution**: a short list of project-wide principles (quality, testing, and so on) that the agent follows in every feature.

## 1. Install the `specify` CLI

Prerequisites: **Python 3.11+**, **[uv](https://github.github.io/spec-kit/install/uv.html)**, and a supported AI coding agent (Linux, macOS, or Windows).

From the official [github/spec-kit README](https://github.com/github/spec-kit#get-started) (checked 2026-10-18):

```bash
uv tool install specify-cli
specify init my-project --integration copilot
cd my-project
```

Swap `copilot` for your agent's [integration key](https://github.github.io/spec-kit/reference/integrations.html). For pinned releases or troubleshooting, see the [Installation docs](https://github.github.io/spec-kit/installation.html).

- [ ] TODO: show the output of `specify init` and explain the files it creates.

## 2. Connect an agent (e.g. OpenCode)

- [ ] TODO: confirm the OpenCode integration key on the [integrations page](https://github.github.io/spec-kit/reference/integrations.html) (not verified yet).
- [ ] TODO: explain that `/speckit-*` commands are **agent skills you run in the agent's chat**, not terminal commands.
- [ ] TODO: note the model used in this project's trial (`opencode/deepseek-v4.1-flash-free`).

## 3. Write a constitution

In the agent chat, for example:

```text
/speckit-constitution Create principles focused on code quality, testing, and maintainability.
```

- [ ] TODO: draft the Invoice Exception Desk constitution (integer cents, deterministic data, no PII, and an independent answer key per phase).

Next: L2 First feature (coming soon). Back to [[Home]].
