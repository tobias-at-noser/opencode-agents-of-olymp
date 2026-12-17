---
{
  "name": "olymp-plan-execution",
  "description": "Execute an agreed implementation plan in simple steps, with one working commit per step and parallel execution where safe."
}
---

# Plan execution

1. **Split the work.** Turn the plan into the smallest meaningful steps that leave the project working on top of their prerequisites. Give each step a concrete outcome, dependencies, and a check. Keep implementation and its tests together; avoid commits that only work once a later step lands. Treat read-only investigation and review as support work, not empty commits.
2. **Run ready steps in parallel.** Delegate independent steps with clear ownership, a known base commit, and non-overlapping changes. Give parallel writers separate branches and worktrees (or equivalent isolated checkouts) so they never share a working tree or staging area. If safe isolation is unavailable, or steps depend on each other or touch shared files or contracts, run those changes in order. Start dependent steps from a base that includes their checked prerequisite commits.
3. **Check and commit each step.** Start on the intended base with a clean working tree and index. If unrelated changes are present, leave them in place and use an isolated checkout or pause. Run a quick check or focused unit tests for the step, then make exactly one focused commit using the project's conventions. Have delegates report the commit and check results. If a check fails or cannot run, fix the issue or report it; continue independent work where safe.
4. **Validate the combined result once.** Have one integrator apply the commits in dependency order to a private integration branch based on the target tip, preserving one commit per step. Resolve any conflicts, then run one final integration validation on the combined result before advancing the target. No integration check is required after each commit. If fixes are needed or the target moves, validate the updated combined result before advancing. Report the integrated commit IDs, validation results, and any remaining blockers.
