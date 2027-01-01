Lane: very-small (operator-confirmed 2027-01-01)

## Intent

A test can replace the very step its acceptance criterion is about, and then
it passes while the product fails. The branch reviewer's template asks that
tests "verify real behavior, not mocks", which did not bring such cases out.
It is to ask, for each acceptance criterion and constraint, which code meets it
on the real path and whether its test replaces that part, and its report is to
name the criteria that rest on such a test alone. Naming one calls nothing a
defect: some criteria can be shown no other way.

Premise, measured on one code project's feature. Two defects stood in it from
the first full-scope pass on, each hidden by a test of that kind; six reports
over three passes found neither. The first pass was then replayed three times
on the installed template with this change: two of three runs found one of the
two, and none found the other, though two named its criterion as resting on a
stand-in. The mark, set beforehand, asked that two of three find either.

Not measured: the change together with the opening of 2026-12-31; another
project; another host's model; the template as a seat's own instructions, the
replays having read it from a file. The replays could run none of the project's
tests, which the six seats could.

No break: a review in progress keeps the text it was dispatched with.

Two open items on the same review close or shrink with it, on the same records.
A triage line a wave's fix list misses stays in the ledger, where the next
full-scope pass rules on it and the close readout lists it, so a listing step
would repeat that. Reviewers of ranges too large to read whole already say what
they left unread, so a report line asking for it would buy nothing.

## Change list

- `skills/requesting-code-review/code-reviewer.source.md`: one question under
  What to Check, Testing; one clause in the report's Coverage line.
  `code-reviewer.md` and `agents/branch-reviewer.md` rendered from it.
- `tests/prose-budget.txt`: `requesting-code-review` raised by the growth.
- `docs/decisions/branch-review.md`: the position, its basis with what the
  replays missed, what was rejected, and a `## Changes` line.
- `docs/backlog/criterion-tested-by-replacing-what-fails.md` and
  `docs/backlog/wave-fix-list-misses-a-seats-triage.md`: deleted.
- `docs/backlog/range-too-large-for-one-reading.md`: cut to what stays open.

## Acceptance

- `python -m pytest tests/` passes; any skip is named with its reason.
- `python tools/instrument_agents.py check` passes.
- `git diff --exit-code master -- skills/requesting-code-review/code-reviewer.source.md`
  exits 1.

## Out of scope

- The task reviewer's template and every other instrument.
- The loop: what opens a wave, the cap, who rules.
- A split of a large range across seats, or a plan of what a seat samples.
- A further test before landing.
