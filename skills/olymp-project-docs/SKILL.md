---
{
  "name": "olymp-project-docs",
  "description": "Create, shorten, or maintain README.md for users and capture durable project knowledge for agents in AGENTS.md."
}
---

# Project documentation

Read the existing files and relevant project sources before editing. Update only the files in scope; don't create both by default. Keep the project's language and conventions unless asked to change them.

## README.md — for users

- Explain what the project does, who it helps, and how to get started. Include only the prerequisites, commands, and options needed for common use.
- Use short headings and concise bullets. Describe capabilities and outcomes at a high level; use concrete, verified commands where users need to act.
- When rewriting, cut repetition, stale examples, and internal detail. Preserve essential setup and usage information, warnings, and useful links. Link to deeper documentation rather than duplicating it.

## AGENTS.md — for agents

- Capture durable project-specific setup and validation commands, design decisions and their rationale, and verified findings or pitfalls that change how agents should work. Say when each applies and what to do.
- Keep shared rules at the repository root and component-specific notes with the affected code where scoped instructions are supported. Preserve existing constraints; reconcile conflicting or obsolete guidance instead of appending duplicates.
- Prefer links to authoritative code or docs over copied detail. Leave out secrets, generic advice, temporary task status, and unverified guesses. Put unresolved work in the project's tracker.

Before finishing, verify changed commands, paths, and links against the project. Check that each file serves its audience and does not repeat the other.
