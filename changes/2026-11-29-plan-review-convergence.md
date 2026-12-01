# Plan-review convergence

- Date: 2026-11-29
- Branch: `feature/opencode-engine-plan`
- Changed the plan-review convergence contract so post-audit reviews cannot introduce non-critical
  findings. A genuinely new finding must be a critical blocker with an explicit category, a
  distinctness reason and a missed reason; duplicate concerns retain their existing point ID.
- Made planner pushback adjudication terminal. The reviewer either accepts the rebuttal or records a
  documented disagreement; either way the ID leaves `## Points` and cannot continue into another
  round. A second-audit merge never reopens an adjudicated ID.
- Added `READY_WITH_DISAGREEMENTS` as an honest closing verdict and
  `ready-with-disagreements` as its awaiting-user outcome. A second-audit merge produces it, and
  with `Audit: pending` it continues like `NO_FURTHER_COMMENTS` (next round, or `limit-reached`
  at the limit).
- Reduced the new-run default from four iterations to three: one audit plus at most two
  fix/verification rounds.
- Migration/breaking note: existing task limits are unchanged. Review output and status consumers
  must accept the new closing verdict and outcome.
