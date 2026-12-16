# A controller's change request paraphrased a task's scope narrower than the task

## Observation

- In the task loop, a review's findings reach the fix wave verbatim, but
  a change the controller writes itself (a `Change (…)` line, or the
  wording of what a wave is to cover) carries no such rule: the
  controller may restate the binding text it serves in its own words.
- On a code project's feature (2026-12-14, folded route), one task's
  binding text set a census's scope as every module defining a registered
  tool, one subsystem named as included. The controller's change request
  for the task's second fix wave listed the stage and prompt modules and
  dropped that subsystem. The implementer covered the narrower list, the
  re-review found the dropped part again, and the task took a third wave,
  the last under its cap, for one coverage gap.

## Follow-up

Weigh requiring a controller-written change, in a task's or a branch
review's fix wave, to quote the binding text it serves, as a finding is
quoted, so the implementer reads the scope from the source rather than
from a paraphrase (`skills/subagent-driven-development/references/task-loop.md`
and the implementer card's fix-wave rules). One instance so far.
