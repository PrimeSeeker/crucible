# A gap found in a plan's census stays in the plan

## Observation

- A fix list or plan-phase repair takes BLOCKER and MAJOR findings, MINORs
  against binding text and MINORs correcting a statement of fact shown
  false (`skills/redteaming/references/fix-application.md`). A plan's
  binding content there is its Inter-task contracts and each task's
  Contract and Acceptance, so a MINOR showing a row missing from the
  plan's census, or a file missing from a task's Files, is
  `deferred-minor` wherever the gap makes no statement of the plan false
  (`skills/redteaming/references/merge-and-finding-hygiene.md`). Whether
  a census that omits a row states something false is left to the
  controller's reading.
- On one code project's feature (2026-12-04), the plan phase's findings
  named three rows missing from the plan's census, tests that two of its
  tasks would break. The controller repaired them as its own departure,
  for the reasons it recorded: a census known to be wrong misleads each
  task's reviewer, and three rows cost less to fix than to carry to the
  branch review.

## Follow-up

Look for the same departure in other features' plan records. If it
recurs, weigh whether a plan's census and each task's Files count as text
a fix list takes. One feature is no ground for the change.
