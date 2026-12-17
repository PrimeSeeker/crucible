Lane: very-small (operator-confirmed 2026-12-17)

## Intent

Two kinds of waste in a long branch review, neither of which catches
anything:

- A ledger line under `## Deferred minors` whose defect a later wave
  removed is never marked. Every later full-scope pass is handed it as a
  lead or deferred item, and Finish files it as open work. The branch
  reviewer already triages every such line against the code at each pass,
  but its outcomes (PROMOTE, FIX-IN-WAVE, LEAVE-PARKED; CONFIRMED,
  RECOMMENDED, LEFT) have no word for "the tree no longer has it". The
  triage gains `GONE`, with the location that shows it. The controller
  marks such a line in the ledger, and it then reaches no later pass and
  no list of work left open.
- A site or case missing from a list in an open item the branch files
  for later work was staked MAJOR at every pass of one review, though the
  later work re-checks every site anyway. The branch reviewer's template
  gains one sentence: a site or case such a list leaves out is a MINOR,
  a lead for that work, unless the spec or lane note promises the list
  complete; what the item does state, each row included, is reviewed as
  any other text.

Premise, measured:

- Stale lines: on one code project, a check of 131 deferred-minor lines
  against the tree at one feature's Finish found 54 fixed by later waves
  and 10 partly fixed. On another feature, the close readout, assembled
  from the ledger, proposed filing three minors the branch had fixed,
  though the last pass's other-host seat had triaged those lines against
  the tree.
- The census sentence: a wording test on the nine findings of that
  review (three runs on each host's default model, each given the whole
  rendered template). On today's text the other host's model staked the
  omission-only finding MAJOR in 3 of 3 runs. With the sentence, all six
  runs graded it MINOR, and all six kept MAJOR on the two findings that
  name a wrong row or a wrong stated answer.
- `GONE` is not wording-tested. It adds one value to an output field the
  seats already fill, and the two runs above are its baseline. This
  lane's own branch review is its first use.

A severity definition for the branch review was tested and is not
written. Across 42 recorded findings, the other host's model staked
every one BLOCKER or MAJOR on today's text and moved only the
omission-only findings under the definition; the default role diverged
across runs. That result goes in the branch-review decision record and
the backlog item on passes past the cap.

No break: the change is text the branch reviewer and the controller read.

## Change list

- `skills/requesting-code-review/code-reviewer.source.md`:
  - § Execution Trail: a lead's rulings and a deferred item's triage each
    gain `GONE`, giving the file:line that shows the tree no longer has
    what the line describes.
  - § Ledger Triage (report format): the same outcome in both lists.
  - After the Findings splice: the census sentence, in the wording the
    test ran.
  - Then `python tools/instrument_agents.py write`.
- `skills/requesting-code-review/SKILL.md`, ledger lines: a line one of
  a pass's reports triages `GONE`, where no report of that pass promotes
  it, confirms it or sends it into a wave, gets ` — gone (pass <k>)`
  appended; a gone line goes to no later pass and into no list of work
  left open.
- `skills/requesting-code-review/code-reviewer.slots.md`,
  `[LEDGER_MINORS]`: lines marked gone left out.
- `skills/subagent-driven-development/references/finish.md`, step 2: the
  deferred minors and leads listed are those not marked gone.
- `docs/decisions/branch-review.md`: the Decision's leads paragraph names
  `GONE`; § Why gains the stale lines, the census sentence and the
  severity definition tested and not written; `## Changes` lines.
- `docs/backlog/deferred-minors-go-stale-before-finish.md` and
  `docs/backlog/filed-census-draws-a-major-every-pass.md`: deleted, their
  follow-ups answered (no other file cites them).
- `docs/backlog/passes-past-the-wave-cap-are-unbounded.md`: the
  severity-definition result added.
- `tests/prose-budget.txt`: requesting-code-review and
  subagent-driven-development raised by the counted growth;
  `tests/test_prose_budget.py`: `TOTAL_CAP` only on the operator's ruling,
  which the commit body quotes.

## Acceptance

- `python -m pytest tests/` passes; any skip is named with its reason.
- `python tools/instrument_agents.py check` exits 0.
- `python -c "from pathlib import Path; assert not Path('docs/backlog/deferred-minors-go-stale-before-finish.md').exists() and not Path('docs/backlog/filed-census-draws-a-major-every-pass.md').exists()"`
  exits 0 (it fails on the pre-change tree).

## Out of scope

- A severity definition, a `base` label, or any change to how findings
  are graded beyond the census sentence.
- The scoped re-reviewer's template, the wave cap, the extra-seat
  schedule, a declined change returning, and a fresh-look change spending
  the cap.
