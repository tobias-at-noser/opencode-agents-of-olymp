![Greek mythological figures gather around a sphinx, architectural plans, and a labyrinth on a marble terrace.](assets/agents-of-olymp.jpg)

# Agents of Olymp

An OpenCode V2 plugin with Sphinx as a shared entry point and Greek-mythology-inspired specialists.

## Agents

- **Sphinx** — The primary entry agent; understands assignments and brings in suitable specialists.
- **Ariadne** — Clarifies and refines requirements with relevant stakeholder perspectives.
- **Athene** — Researches and answers working questions.
- **Daidalos** — Implements changes and addresses review feedback.
- **Hermes** — Delivers changes through focused commits and pull or merge requests.
- **Metis** — Designs application architectures and explains their trade-offs.
- **Themis** — Independently reviews work and reports findings.

## Quick start

- Install the plugin in OpenCode V2:

```sh
opencode plugin add git+https://github.com/tobias-at-noser/opencode-agents-of-olymp.git
```

- Describe your task to Sphinx, the default agent. It brings in specialists as needed.
- Start with the supplied model and reasoning defaults, or override them independently in `opencode.json`:

```json
{
  "$schema": "https://opencode.ai/config.json",
  "plugins": [{
    "package": "git+https://github.com/tobias-at-noser/opencode-agents-of-olymp.git",
    "options": {
      "agents": {
        "ariadne": { "variant": "high" },
        "metis": { "model": "provider/model", "variant": "medium" }
      }
    }
  }]
}
```

- Choose models and variants available in your OpenCode environment. Native `agents` settings take precedence over plugin defaults.

## Skills

- Investigate bugs, plan changes, design architecture, and implement changes without a fixed workflow.
- `@olymp-plan-execution` — Carry out an agreed plan with one validated commit per step.
- `@olymp-project-docs` — Keep `README.md` concise for users and capture project knowledge for agents in `AGENTS.md`.
- Existing skills with the same IDs take precedence. OpenCode controls skill permissions.
