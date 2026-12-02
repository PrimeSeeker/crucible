# On the very-small lane the scoped re-review checks the controller's fix against the controller's own account

## Observation

- On the very-small lane the controller applies each wave's fixes and writes
  the fix report itself
  (`skills/subagent-driven-development/references/very-small-lane.md`). The
  re-review template tells its seat not to re-run the suite and to accept
  the runs the report quotes (`skills/subagent-driven-development/references/seat-rules.md` § Review evidence, spliced into the re-review template), and
  its card allows the bounded role. So the scoped re-review checks the
  author's account of the author's own fix.
- In one lane run (one branch, three waves), the wave-1 re-reviewer on the
  bounded role passed a cleanup wave after two tool calls, relying on the
  quoted runs. The next full-scope pass found a new defect in that wave's
  fix. The wave-2 and wave-3 re-reviewers ran on the default role, told by
  the controller to check the changed text against the code and to run the
  covering tests themselves; each found a new defect in the controller's
  one-sentence fix that the controller had missed. A fourth wave, opened
  past the cap by the operator, ran the same way, and its re-reviewer again
  found one.
- The full-scope pass that follows every wave catches what a re-review
  misses, so this costs passes rather than leaving a hole: a defect the
  re-review lets through costs one more full-scope pass and a wave.

## Follow-up

Decide one of: on the very-small lane, run the re-reviewer on the default
role and have it run the covering tests the fix report names; or drop the
lane's scoped re-review and rely on the full-scope pass after each wave.
One run is the evidence so far; a second lane run with the same shape would
settle whether the default-role catch was the role, the extra instructions,
or chance.
