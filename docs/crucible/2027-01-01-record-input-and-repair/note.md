Lane: very-small (operator-confirmed 2027-01-01)

## Intent

Two rules are to hold without depending on a step that gets skipped.

**Who decided what, in a decision record.** A seat that writes or reviews a
change to a decision record needs the feature's brainstorm decision record,
which says who proposed each decision and how it was answered. Today the seat
gets it only where the plan's author named it among the task's inputs, and
nothing checks that. After the change, the implementer, the task reviewer and
the branch reviewer, where its review is the change's first, know where the
file is and read it whenever a decision record changes, on every route that
has such a seat. The plan's author has no duty left.

**A repair that fails its re-check.** Today, text a campaign's fix wave
repaired and a re-check still fails goes to the operator, whatever it says.
After the change it goes to them only where a decision, constraint or
acceptance criterion rests on it. Otherwise the controller deletes it, or cuts
it to what the evidence shows, and records that; the next full read of the
artifact covers the result.

A third open item, a claim check on text adopted from a fresh look, closes
with no change to any skill, and the reason is recorded where the idea would
next be proposed.

Premise:

- Measured, by script and search over the plans of one code project: of 14
  plan tasks since the rule of 2026-10-28 that edit a decision record and that
  the script could read, 6 do not name the brainstorm record. Recent plans
  mostly do. In one feature of 2026-12-28 the omission passed the author,
  round 0, three panel seats, the blind verifier and the terminal pass.
- Measured, by reading records: in six campaigns a repaired text failed its
  re-check, and in none did the controller raise the ask the rule requires.
  Each deleted or corrected the text, on the ground that no decision rested on
  it. Not every re-check on disk was read.
- Measured, in the one campaign behind the third item: two checks of adopted
  text already applied, the delta claims and the trace of each new rule. The
  round's fix list shows no sign of the second.
- Not measured at this writing: whether a seat finds and reads the file from
  the new wording. Five fresh agents on the new wording and five on the old,
  on a toy task, are to show it before the branch review.

Break: none in what works today. One ask to the operator is withdrawn, for
good: a repaired text still failing, on which nothing binding rests.

## Change list

- `skills/subagent-driven-development/implementer-prompt.source.md` and
  `task-reviewer-prompt.source.md`: § Requirements or § What Was Requested,
  and § Read Scoping, say when to read the brainstorm record and where it is.
- `skills/requesting-code-review/code-reviewer.source.md`,
  `code-reviewer.slots.md` and `very-small-lane-review.md`: the same for the
  tasks, and the lane, whose first review is the branch review.
- `skills/writing-plans/SKILL.md` § Per-task structure: the plan's duty goes.
- `skills/redteaming/references/fix-application.md`, **Repair, not a loop**.
- The rendered templates and `agents/`, by `tools/instrument_agents.py write`.
- `docs/decisions/decision-records.md`,
  `docs/decisions/fix-verification-and-merge.md` and
  `docs/decisions/model-roles-and-effort.md`: the positions, with `## Changes`
  lines, and the claim check as rejected.
- `tests/prose-budget.txt`: the counts of the directories changed.
- `docs/backlog/`: the three items deleted, and the link to one of them in
  `fix-that-removes-a-check-loses-what-it-caught.md`.

## Acceptance

- `python -m pytest tests/` passes; any skip is named with its reason.
- `python tools/instrument_agents.py check` passes.
- Each of these succeeds:
  - `test ! -e docs/backlog/decision-record-input-unchecked.md`
  - `test ! -e docs/backlog/repair-failing-on-a-side-detail.md`
  - `test ! -e docs/backlog/fresh-look-text-adopted-unchecked-against-code.md`

## Out of scope

- The trace of a new rule, and whether a skipped one should leave a mark.
- A FALSE claim that a decision rests on: it stays an ask without a repair.
- Which seats read the brainstorm record for anything but who decided what.
- `TOTAL_CAP`.
