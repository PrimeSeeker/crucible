Lane: very-small (operator-confirmed 2026-12-31)

## Intent

The branch reviewer's template opens by telling it to review the branch
against its plan or requirements. Where the code does what the spec says and
the result is bad, a reviewer so told tends to pass it. The review is to judge
first what the branch does to the people and work it serves, reading the
request, the spec and the plan as fallible, and to check the branch against
them second. This holds for every seat of the review, a seat on another host
included.

Premise, measured on one code project, one run a branch, scored blind:

- On four finished branches with five known defects that came from the spec,
  the branch reviewer on its present text reported none of the five; on the
  new opening, two.
- On three branches where it had staked four MAJORs at the first review, a
  rerun on the present text staked three of them MAJOR again, and the new
  opening two. The test asked the new opening for three, so its marks as a
  whole were missed; the rerun, by the rule set before it, settled nothing.

Not measured: the new opening on another host's model; a project other than
that one; a review where the branch reviewer reads alone. The first comparison
also differs in where the seat had its text, in its system prompt for the
present one and in a file for the new one.

No break: a review in progress keeps the text it was dispatched with.

## Change list

- `skills/requesting-code-review/code-reviewer.source.md`: the opening
  sentence, and a new section, What you judge by, in the wording tested.
  `code-reviewer.md` and `agents/branch-reviewer.md` rendered from it.
- `tests/prose-budget.txt`: `requesting-code-review` raised by the growth.
- `docs/decisions/branch-review.md`: the position, its basis with the test's
  misses, what was rejected, and a `## Changes` line.

## Acceptance

- `python -m pytest tests/` passes; any skip is named with its reason.
- `python tools/instrument_agents.py check` passes.
- `python -c "from pathlib import Path; [exec('assert \'## What you judge by\' in L, p') for p in ('skills/requesting-code-review/code-reviewer.md', 'agents/branch-reviewer.md') for L in [Path(p).read_text(encoding='utf-8').splitlines()]]"`

## Out of scope

- The other instruments: task reviewers, redteam seats, the terminal pass.
- The loop: what opens a wave, the cap, who rules.
- A definition of severity.
- An added seat or agent call.
- A further test before landing.
