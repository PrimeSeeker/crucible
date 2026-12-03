Lane: very-small (operator-confirmed 2026-12-03)

# Calibration ruling

## Intent

`docs/backlog/skill-rewrite-reaudit.md` held crucible's calibrations (four
or five seats in a large new spec's first round, the cap of four rounds,
plans in the low teens of tasks) open for the maintainer's ruling, and
asked that later reads of real runs re-derive them. The maintainer has
ruled (2026-12-03): the three stay as they are, advisory and labelled one
project's, and the calibration part of the item closes. The reads of real
runs record what controllers chose, never what serves, so re-deriving the
numbers needs controlled runs, which the maintainer judges too expensive;
the cap's one approved test stays in
`docs/backlog/campaign-early-stop-investigation.md`.

This lane records the ruling in the decision records that hold each
number, and cuts the item to what stays open: the scope of the two reads,
the routes on prose-only branches, two text gaps (a lane note excluding
something asked for, and a plan phase meeting a ruling between its readout
and its terminal pass) left for their first occurrence, and the method for
reading later runs. The check on whether earlier retirements (the
`[LOAD-BEARING]` marks and the mechanisms beside them) let a failure
through goes: no harm is observed and nothing would trigger the read.

Premise: the figures are the two reads', already in the records
(measured); the ruling is the maintainer's. Break: none. No skill text
changes, so nothing shipped behaves differently.

## Change list

- `docs/decisions/spec-campaign.md`: § Panels and lenses records the
  ruling on the round-1 calibration; § Stop rule and cap records it on the
  cap, beside its pointer to the early-stop item; a Changes line.
- `docs/decisions/plans.md` § Task sizing: records the ruling on plan
  size; a Changes line.
- `docs/decisions/publication.md`: its sentence that re-deriving the
  calibrations is open in the item says instead that they stay as one
  project's, with no re-derivation scheduled; a Changes line.
- `docs/backlog/skill-rewrite-reaudit.md`: retitled to what the reads
  leave open; the calibration bullet and its two follow-ups go, and the
  retirement-check thread with its leftovers; the rest stays. The file
  keeps its name, which a Changes line in
  `docs/decisions/authoring-crucible.md` cites.

## Acceptance

- `python -m pytest tests/` passes, the prose budget included.
- Each of `docs/decisions/spec-campaign.md`, `docs/decisions/plans.md` and
  `docs/decisions/publication.md` gains a Changes line dated 2026-12-03:
  `git diff master -- <file>` shows an added line starting `- 2026-12-03:`
  for each.
- `docs/backlog/skill-rewrite-reaudit.md` exists.

## Out of scope

- Any change to a calibration's number or wording in `skills/` or
  `README.md`.
- Closing the two text gaps with skill text.
- The other backlog items, `campaign-early-stop-investigation` included.
