---
{
  "name": "olymp-plan-execution",
  "description": "Execute an agreed implementation plan in simple steps, with one working commit per step and parallel execution where safe."
}
---

# Plan execution

1. **Split the work.** Turn the plan into the smallest meaningful steps that leave the project working on top of their prerequisites. Give each step a concrete outcome, dependencies, and a check. Keep implementation and its tests together; avoid commits that only work once a later step lands. Treat read-only investigation and review as support work, not empty commits.
2. **Run ready steps in parallel.** Delegate independent steps with clear ownership, a known base commit, and non-overlapping changes. Give parallel writers separate branches and worktrees (or equivalent isolated checkouts) so they never share a working tree or staging area. If safe isolation is unavailable, or steps depend on each other or touch shared files or contracts, run those changes in order. Start dependent steps only after their prerequisites have been integrated and verified.
3. **Validate and commit each step.** Start on the intended base with a clean working tree and index. If unrelated changes are present, leave them in place and use an isolated checkout or pause. Make exactly one focused commit using the project's conventions, and verify that commit with the relevant checks in a clean checkout. Have delegates report the commit and check results. If checks fail or cannot run, fix the issue or report the step as blocked; continue independent work where safe.
4. **Integrate one commit at a time.** Have one integrator apply each step in dependency order to a private integration branch based on the target tip, without squashing steps together. Resolve conflicts within the affected step and re-run relevant checks there before advancing the target. If the target moves, reapply and revalidate against the new tip rather than rewriting shared history. Run the combined checks at the end and report the integrated commit IDs, validation results, and any remaining blockers.
