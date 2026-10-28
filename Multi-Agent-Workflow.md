# Multi-Agent Workflow (Advanced)

Welcome to one of the more advanced pages! Don't worry if this is new. We'll go step by step and explain each term the first time it shows up.

**Quick terms**
- **Agent**: an AI coding tool you chat with or run from the terminal (for example Claude Code, GitHub Copilot, or OpenCode).
- **Model**: the AI "brain" an agent uses. One agent can often use different models.
- **Token**: a small chunk of text. Models charge (or rate-limit) by tokens, so fewer tokens means lower cost.
- **Model tier**: a rough grouping. *Strong* models are better at judgment but cost more. *Cheap* (or free) models are fast and inexpensive but make more mistakes.

## 1. Why mix agents?

Not every step needs the smartest model. Deciding *what* to build and checking whether it's right takes careful judgment. Creating folders, filling in boilerplate (repetitive starter code), or ticking off a clear checklist item is mostly mechanical.

So the idea is simple: **use a strong model for judgment work and a cheap or free model for mechanical work.** You save tokens (and money) without giving up quality where it matters.

## 2. How Spec Kit makes this possible

Spec Kit's main files, called **artifacts**, are plain Markdown:

- the **constitution**: your project's ground rules
- `specs/`: one folder per feature, holding the spec (what to build and why)
- `plan.md`: how you'll build it
- `tasks.md`: the step-by-step checklist

These files **don't belong to any one agent**. Any agent (or person) can read and edit them. Each agent only adds its *own* folder of commands or skills. For example, according to the [Spec Kit integrations reference](https://github.github.io/spec-kit/integrations/):

| Agent | Folder it adds (typical) |
|---|---|
| Claude Code | `.claude/skills` |
| GitHub Copilot | `.github/skills/` (default) |
| OpenCode | `.opencode/commands` |

Folder layouts change between releases, so check the reference page for your version.

**More than one agent in a project.** Spec Kit calls each agent setup an **integration**. The docs describe:

- `specify init <project> --integration <key>` to start a project with one agent
- `specify integration install <key>` to add another agent to an existing project
- `specify integration use <key>` to change which one is the **default**
- `specify integration list` to see what's installed

A few caveats from the docs, in plain words:
- Multi-install arrived in Spec Kit **0.8.5**. If it doesn't work, run `specify version` and upgrade.
- Some integrations are marked "multi-install safe" and some aren't (for example, when two agents share the same folder). The CLI will warn you, so read its message before forcing anything.
- Extensions and presets follow the *default* integration only.

## 3. Which model tier for which phase?

| Phase | Tier | Why |
|---|---|---|
| constitution | Strong | Ground rules shape everything after; mistakes here spread. |
| specify | Strong | Turning a fuzzy idea into a clear spec is judgment work. |
| clarify | Strong | Spotting what's missing or ambiguous needs careful reasoning. |
| plan | Strong | Choosing an approach and its trade-offs is a design decision. |
| tasks | Cheap | Breaking an approved plan into a checklist is mostly mechanical. |
| implement | Cheap | Small, clearly defined tasks are what cheap models do well (with review!). |
| analyze / review | Strong | Catching drift and bugs needs judgment, and a fresh pair of eyes. |

Treat this as a starting point. If a cheap model struggles with a task, hand that one task to a strong model.

## 4. Handoff ground rules

A **handoff** is when one agent stops and another picks up the work.

1. **`tasks.md` is the shared checklist.** Every agent reads it to find the next task and ticks items off when done.
2. **Only one agent edits the spec at a time.** Two agents changing it at once leads to conflicting versions.
3. **Commit between handoffs.** Save a git commit before the next agent starts, so you can see exactly what each agent changed (and undo it if needed).
4. **The reviewer must not be the agent that wrote the code.** An agent checking its own work tends to agree with itself.

## 5. A real lesson from this repo's R0 run

In R0, a free model (OpenCode with a free DeepSeek "flash" model) did the scaffolding very quickly. But two problems showed up:

- It **drifted from the spec**: some outputs didn't match what was asked for.
- Its **tests graded its own work**: it wrote both the answer key and the tests, so all-green tests only proved it agreed with itself.

That's exactly why rules 3 and 4 above exist. Read the full story in [[R0-Results-and-Lessons]].

## 6. Try it: Invoice Exception Desk

A small, safe way to practise:

1. With a **strong** model, run the constitution, specify, clarify, and plan steps for one feature, for example "flag duplicate invoices." Commit.
2. With a **cheap** model, generate `tasks.md` and implement the first two or three tasks. Commit.
3. Switch back to a **strong** model (a different agent from the one that wrote the code) and run analyze/review. Ask it to compare the code against the spec line by line.
4. Check the results against an answer key the builder never saw.

Compare the token use and the number of fixes with doing everything on one strong model. That tells you whether the split is worth it for you.

For a real two-agent handoff on this project, see [L3.5: Handing work between coding agents](https://tosin2013.github.io/invoice-exception-desk/L35-agent-handoff.html) on the guide site.
