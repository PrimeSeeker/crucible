# A reviewer held missing failing-first evidence beyond repair

## Observation

- Work with neither a failing run before its passing one nor a logged
  exception is a finding
  (`skills/subagent-driven-development/task-reviewer-prompt.md`
  § Test-first evidence). Neither that section nor the implementer's
  (`skills/subagent-driven-development/implementer-prompt.md`
  § Test-first evidence) says how the evidence is supplied once the work
  exists.
- On one code project's feature (2026-12-04), a task's reviewer raised the
  finding, held that no fix wave can produce the evidence after the fact,
  and asked the controller for a ruling.
- It can be produced: the new tests are run against the source as it stood
  at the task's base, and the source is then restored. The fix wave did so.
  Of the task's new tests, 139 failed as they should and four passed either
  way; the implementer strengthened those four. The run found weak tests
  that the passing suite had not shown.

## Follow-up

Weigh one sentence in both sections: missing failing-first evidence is
supplied by a run of the new tests on the base's source, its output quoted.
One instance so far.
