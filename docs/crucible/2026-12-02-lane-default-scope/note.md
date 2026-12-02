Lane: very-small (operator-confirmed 2026-12-02)

# The very-small lane: which of SDD's rules apply by default

## Intent

`crucible:subagent-driven-development` states the lane's default three
ways. `SKILL.md`'s opening says the rest of the skill applies to the lane
"only where that section says so": nothing applies unless included.
`SKILL.md` § The very-small lane says its reference "supersedes this
skill's rules for the lane" where it says so, and the reference
(`references/very-small-lane.md`) says "everything else runs as
elsewhere": everything applies unless excluded.

The reference is written as a list of differences ("for this lane only
superseding the rule that you never fix findings"; the ledger "keeps
SDD's structure but for these rules"), so under the narrow default every
rule it does not list (the narration and no-check-in line, the
rationalizations, dispatch composition) would stop binding on the lane.
The ruling: everything in SDD applies to the lane unless the lane
reference says otherwise. The opening's clause, the one text implying
the narrow default, goes, and the two other statements stay as they are.

Premise: the three statements, found by a search of the skills, tests
and decision records for the terms stating the default; no other site
states it. Whether a controller has acted on the narrow reading was not
measured. No break: the text comes to say what the reference already
assumes.

Non-goals: rewording the lane reference or § The very-small lane; any
other compaction.

## Change list

- `skills/subagent-driven-development/SKILL.md`, opening paragraph: drop
  ", and the rest of this skill applies to it only where that section
  says so".
- `tests/prose-budget.txt`: lower `subagent-driven-development` by the
  words cut.
- `docs/decisions/routes.md` § The very-small lane: one sentence stating
  the default and why, and a `## Changes` line.
- Delete `docs/backlog/lane-default-scope.md`.

## Acceptance

- `python -m pytest tests/` passes, with no skip beyond the suite's
  usual bash skips, if any.
- `docs/backlog/lane-default-scope.md` no longer exists.

## Out of scope

- Any change to `references/very-small-lane.md` or to `SKILL.md`
  § The very-small lane.
- Checking past transcripts for a controller acting on the narrow
  reading.
- The other retirement candidates (`docs/backlog/retirement-candidates.md`).
