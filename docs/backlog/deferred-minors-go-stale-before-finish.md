# Deferred minors go stale in the ledger before Finish files them

## Observation

- A minor that rides no wave becomes a line under the ledger's
  `## Deferred minors` (`skills/requesting-code-review/SKILL.md` § The
  branch-review loop), and Finish sends what is left open to the project's
  home (`skills/subagent-driven-development/references/finish.md`, step
  4). Nothing between the two marks a line whose defect a later wave
  removed: a fix wave's report and its scoped re-review speak of the
  findings they were handed, not of the ledger's older lines.
- On one code project's feature (fourteen tasks, six fix waves, closed
  2026-12-12), the ledger held 131 deferred-minor bullets at Finish. A
  read-only check of each against the tree found 47 still holding, 54
  fixed by later waves, 10 partly fixed, 17 that made no claim about the
  tree, and 3 it could not check. No ledger line said which.
  - The check was the controller's own addition: one agent on the default
    role, about 150 tool calls, eleven minutes. Step 4 does not ask for
    it.
  - Without it, about half the open items written would have described
    defects that no longer existed.
- Again on another feature of the same project (closed 2026-12-17, six
  full-scope passes, five waves, 55 deferred-minor lines). The last
  pass's other-host seat triaged the ledger lines it was handed against
  the tree. The controller's close readout, assembled from the ledger,
  still proposed filing three minors the branch had already fixed, two of
  them answered fixed in one wave's fix report; a check against the tree
  while writing the open item at step 4 caught them.
- The same ledger lines go, verbatim, to every full-scope pass as leads
  (the branch reviewer's card), so a pass after several waves is also
  handed leads the branch has already answered.

## Follow-up

Two places a change could go; weigh them against each other.

- In the fix report's form or the scoped re-review's: the
  `## Deferred minors` lines the wave's diff made moot, which the
  controller then marks in the ledger. It keeps the ledger true as waves
  run, and costs each wave a read of a list that grows.
- In `finish.md` step 4: each deferred minor is checked against the tree
  before it is written as an open item. One check at the end, of the size
  measured above; it leaves the passes' leads stale meanwhile.
