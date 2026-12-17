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

## Install

Install from the upstream Git repository:

```sh
opencode plugin add git+https://github.com/tobias-at-noser/opencode-agents-of-olymp.git
```

OpenCode loads Sphinx as the default entry agent. Describe the work normally; Sphinx can involve suitable specialists. The plugin supplies model and reasoning defaults for each specialist. To override either independently, configure the plugin in `opencode.json`, for example:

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

Use a model and variant available in your own OpenCode environment. Models also accept OpenCode's expanded model-reference form. Native OpenCode `agents` configuration takes precedence over plugin defaults. GitHub is only the distribution source; project work does not depend on a particular host or stack.

The plugin also advertises task-specific skills for bug investigation, proportionate planning, architecture design, implementation, and plan execution. Use `olymp-plan-execution` to carry out an agreed plan with one validated commit per step and run independent steps in parallel when they can be safely isolated. Agents can load skills when relevant; they do not impose a fixed workflow. Existing skills with the same IDs take precedence. Skill permissions remain controlled by OpenCode.

For example, a substantive result might end: “The trade-off is lower coupling at the cost of another network hop. Like Ariadne's thread, the interface keeps the path through that complexity visible.”
