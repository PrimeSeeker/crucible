Lane: very-small (operator-confirmed 2026-12-02)

# Record corrections run the checks that read the document

## Intent

`crucible:requesting-code-review` § The branch-review loop lets the
controller, once a review has ended, correct a statement a pass's MINOR
found false or misattributed in a decision record or an open item, and
commit it "with no wave or further pass". Nothing there runs a test, so a
correction can break the suite unseen until Finish's merge gate. On
2026-12-02 one did, on crucible itself: a corrected `## Changes` line
cited a section by a bare file name the anchor-citation check could not
resolve, and the red run at Finish cost a fix wave, its re-review and a
full-scope pass.

Goal: a record correction is committed only once the tests and checks
that read the corrected document, if any, pass on it, the phrasing the
very-small lane already uses for changes to documents only. Where they
cannot be made to pass, the correction is not committed and the finding
stays a deferred minor. The decision record states the clause and the
incident behind it.

Also: `docs/backlog/seat-artifact-tools.md` records that its first
follow-up was answered on 2026-12-02 and drops it.

Premise: the incident above, a single one, read from the run's own test
output. No break: the rule gains a check, and a correction that passes
lands as before.

Non-goals: the widening of record corrections
(`docs/backlog/record-corrections-wider.md`); any change to Finish's
merge gate.

## Change list

- `skills/requesting-code-review/SKILL.md` § The branch-review loop,
  **Record corrections**: the clause above; raise
  `requesting-code-review` in `tests/prose-budget.txt` by the words added.
- `docs/decisions/branch-review.md`: the clause in § Decision's
  **Minors** exception; a sentence under § Why › Record corrections on the
  incident; a `## Changes` line.
- `docs/backlog/seat-artifact-tools.md`: the observation that the host
  honouring the list is unverified becomes what was seen on 2026-12-02
  (Claude Code 2.1.334: the generated branch-reviewer and re-reviewer
  agents launched, and the session's agent list showed each instrument's
  tools as all but the four artifact tools; whether the host refuses such
  a call was not tested); the first follow-up goes; the second stays.

## Acceptance

- `python -m pytest tests/` passes, with no skip beyond the suite's usual
  bash skips, if any.

## Out of scope

- `docs/backlog/record-corrections-wider.md` and the widening it holds.
- `skills/subagent-driven-development/references/finish.md` and its merge
  gate.
- Any other rule on when gates run.
