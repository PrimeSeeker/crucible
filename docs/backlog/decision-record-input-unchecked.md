# Nothing checks that a task editing a decision record names the brainstorm record

## Observation

- `crucible:writing-plans` § Per-task structure asks a task that writes or
  edits a decision record to name `brainstorm-decisions.md` among its
  inputs. The plan's § Self-review has no line for it, and neither has the
  mechanical pre-pass, on the standard route or the folded lane.
- On one code project's feature on the folded lane (2026-12-28), the last
  task amended three decision records and its Files row did not name the
  brainstorm record. The document's author, round 0, three round-1 seats,
  the blind verifier and the terminal pass all let it through. The
  controller filled the implementer's card from the task and left it out
  as well.
- The amendments then gave no word on who had decided what, though the
  records around them did. Decisions that were the controller's own calls,
  stated to the operator and not answered, stood under "Accepted" and read
  as the operator's. The implementer reported the missing input as a
  concern; the task's reviewer, given the record by the controller, raised
  a MAJOR, and one fix wave closed it.
- The failure is quiet: with no reviewer who has the record, a wrong
  attribution looks like any other sentence.

## Follow-up

Weigh one mechanical line in `skills/writing-plans/SKILL.md`
§ Self-review: each task whose Files row holds a decision record names the
brainstorm record. The pre-pass lens text in
`skills/redteaming/references/panels.md` could check the same. One
instance so far.
