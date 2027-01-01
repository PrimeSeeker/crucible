Lane: very-small (operator-confirmed 2027-01-01)

## Intent

A design that has an existing error raised on more paths states its cost
as the author remembers the error's handling, and nothing makes them
follow it: on one code project's feature the spec said one unit's output
was lost where the whole stage stopped, and neither the author's
self-review nor the feature's own reviews named it. The spec self-review
(`crucible:brainstorming` § Spec self-review) gains a required output:
each error type the design lets be raised where it was not before, its
handlers up to the run's end, and what stops there.

Premise, measured 2027-01-01 on real first drafts of one code project,
five fresh default-role agents per variant, each given the whole skill,
all of one host. On the draft the list was written from, scored blind,
today's text found the stage-wide stop in 1 of 5 runs and the list in 5
of 5; a sentence in the consumer sweep, tested beside another clause and
not scored blind, found it in 3 of 5. On a second draft, which the list
was not written from, also scored blind, a handler that misreports what
ended the run was found in 2 of 5 runs without the list and 5 of 5 with
it; a handler that swallows an ordinary exception was found in none of
either. The shipped ending, "With no such type, no list", replaces one
that pointed at the test's own notes file; that ending is not tested,
and no run tried a design that widens no error.

Two other clauses were measured and do not ship. One had the author say
which breach of a promise is the lesser where its halves cannot both
hold: all five authors ranked, and all five the opposite way from the
project's own later ruling. The other, for claims an agent decides, was
to have the spec name the safe error so that reviewers grade by it:
reviewers already graded such a finding as minor in 16 of 17 runs
without it. Their results are recorded, so that nobody tries them again
unaware.

No break: the change is text an agent reads at a brainstorm.

## Change list

- `skills/brainstorming/SKILL.md` § Spec self-review: a sixth check, the
  raise list, in the tested wording but for its last sentence.
- `tests/prose-budget.txt`: brainstorming raised by the counted growth.
  `TOTAL_CAP` does not move.
- `docs/decisions/the-spec.md`: a position for the list, its evidence,
  the two rejected clauses with theirs, a `## Changes` line.
- `docs/backlog/consumer-sweep-finds-names-not-readers-of-a-state.md`:
  keeps what stays open (the readers of a state, a second stored copy, a
  handler that swallows, the branch reviewer's side).
- `docs/backlog/invariant-halves-not-checked-together.md`: deleted, its
  result in the record; the item that links to it points there.
- `docs/backlog/agent-decided-claims-reviewed-as-guarantees.md`: loses
  the spec-side candidate, keeps the other two, and gains what the
  grading test showed for the second.

## Acceptance

- `python -m pytest tests/` passes; any skip is named with its reason.
- `python -c "import sys; sys.path.insert(0, 'tests'); from pathlib import Path; from test_prose_budget import count_words, TOTAL_CAP; n = count_words(Path('skills/brainstorming')); assert n > 5687 and TOTAL_CAP == 51408, (n, TOTAL_CAP)"`
  exits 0 (it fails on the pre-change tree).
- `python -c "from pathlib import Path; n = 'invariant-halves-not-checked-together.md'; assert not (Path('docs/backlog') / n).exists() and not [p for p in Path('docs/backlog').glob('*.md') if n in p.read_text(encoding='utf-8')]"`
  exits 0 (it fails on the pre-change tree).

## Out of scope

- Any change to the consumer sweep's or the trace's wording, the spec
  contract, the branch reviewer's mandate, the severity rules or the
  terminal pass.
- A clause for the readers of a state or of a stored record's copies:
  no wording for it has been tested alone.
