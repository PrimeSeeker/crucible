Lane: very-small (operator-confirmed 2026-12-03)

# Campaign records set aside

## Intent

A feature's spec campaigns all write to one workspace directory,
`.crucible/<feature-slug>/campaigns/spec/`, and its plan phases to
`campaigns/plan/`. A second campaign on the same workspace starts again
at `round-00/` (a plan phase at `round-01/`) and writes over the earlier
one's records. A second campaign comes from a supersede (a successor spec,
an unfold, the cap ask's supersede option: "a successor spec gets its own
spec campaign and a successor plan its own plan phase; the round counter
does not carry over", `skills/redteaming/references/flip-paths.md`), or
from a return to brainstorming before the campaign closes, an early split
included (`skills/brainstorming/references/umbrella-children.md`).

What the earlier records alone held is lost: its deferrals, its rulings'
trail and its seat reports, which SDD's Setup would have seeded into the
ledger (`skills/subagent-driven-development/references/setup.md`).
Rehydration resumes at "the highest record number" (`crucible:redteaming`
§ Inputs and state), so where the earlier campaign ran more rounds, a
resume after compaction can land on its round and state line.

This lane keeps each earlier campaign's records under a name rehydration
does not read, and has Setup seed the ledger from them too.

Premise: observed once, in a re-audit of 2026-12-03 (one feature ran
three spec campaigns on one workspace in a day; the second's round-1
record was gone, overwritten by the third's). The stale resume and the
plan phase's overwrite are read from the text, not observed. Break:
none.

## Change list

- `crucible:redteaming` § Inputs and state: when a spec campaign or a
  plan phase starts, never on a resume, and its directory already holds
  records, the controller renames that directory `campaigns/spec-<n>/` or
  `campaigns/plan-<n>/`, `<n>` the next free number from 1, before the
  first record. Every rule naming `campaigns/spec/` or `campaigns/plan/`
  keeps meaning the current campaign; no other path changes.
- `skills/redteaming/references/formats.md` § Feature workspace root and
  layout: the set-aside directories in the layout.
- `skills/redteaming/references/flip-paths.md`, the Supersede path: a
  pointer to the rule beside the round counter's sentence.
- `skills/subagent-driven-development/references/setup.md`: the ledger
  seed reads the set-aside spec and plan records as well, in the same
  forms.
- `docs/decisions/records-and-workspace.md`: the position, its reason and
  a Changes line.
- `tests/prose-budget.txt` and `TOTAL_CAP`: raised by the words added, on
  the operator's ruling of 2026-12-03; `docs/decisions/authoring-crucible.md`
  gains the raise's Changes line, and lines for the three raises of
  2026-12-02 and 2026-12-03 that went unrecorded (47,516, 47,518, 47,545).
- `docs/backlog/campaign-records-overwritten.md`: deleted.

## Acceptance

- A second spec campaign or plan phase on a workspace leaves the earlier
  one's records readable in full, and rehydration and every seat path
  address only the current campaign's (the reviewer judges from the text).
- What a set-aside campaign left open reaches the ledger at Setup (the
  reviewer judges from the text).
- `python -m pytest tests/` passes, the prose-budget and decision-record
  tests included.
- `docs/backlog/campaign-records-overwritten.md` does not exist.

## Out of scope

- Numbering every campaign from its start, or carrying the round count
  across campaigns.
- Retiring `crucible:requesting-code-review`'s rationalization row (the
  operator will look at that redundancy separately).
- How a successor ledger after a mid-execution supersede seeds against
  its predecessor's.
