Lane: very-small (operator-confirmed 2026-12-03)

# Closing the re-audit item

## Intent

`docs/backlog/skill-rewrite-reaudit.md` keeps three threads the reads of
real runs did not reach, and a method for reading later runs for them.
The maintainer has ruled (2026-12-03) on each:

- The routes on text-only branches (what the folded feature's spec
  campaign found that a branch review would have missed; whether the
  overturn question should weigh what an overturn costs where the branch
  is text) stay unsettled: settling them would take a controlled
  comparison of the routes on like changes, judged too costly. The
  overturn question stays as it is. The thread's figures and this ruling
  go into the decision record of the routes.
- Whether a reviewer raises a lane note's exclusion of something asked
  for as a premise finding is dropped, with no text change: the lane
  review text already calls such an exclusion a mismatch, and the goal
  check makes a mismatch it can stand behind a premise finding.
- A plan phase meeting a ruling between its readout and its terminal pass
  gets a stated path. The late-ruling path in
  `skills/redteaming/references/round-readout.md` covers the spec
  campaign only; in the plan phase such a ruling waits for the phase's
  close, which names it, and is made before the handoff as the path for a
  change after the close has it. The plan phase gains no second fix wave
  and no wait. The premise: the spec campaign's same gap made three
  controllers improvise three procedures, recorded in
  `docs/decisions/fix-verification-and-merge.md` (2026-11-20); the plan
  phase's case has not occurred (the window opened in 1 of 6 plan phases
  read).

The item then holds nothing open and is deleted, its reading method going
with it. No break: no path anyone reaches today stops working.

## Change list

- `skills/redteaming/references/round-readout.md`: the late-ruling path
  names the plan phase as above, and the close readout's item naming
  rulings that wait for the close covers the plan phase's close.
- Words cut elsewhere in `skills/redteaming/` so the skills' total stays
  at or under the cap; `tests/prose-budget.txt` updated.
- `docs/decisions/fix-verification-and-merge.md`: the position and a
  `## Changes` line.
- `docs/decisions/routes.md`: the thread's figures, the ruling that it
  stays unsettled, and a `## Changes` line.
- `docs/backlog/skill-rewrite-reaudit.md`: deleted.

## Acceptance

1. `python -m pytest tests/` passes, the prose budget and its total cap
   included.
2. `git diff master -- tests/test_prose_budget.py` prints nothing.
3. `docs/backlog/skill-rewrite-reaudit.md` does not exist on the branch.
4. `git diff master -- docs/decisions/fix-verification-and-merge.md` and
   `git diff master -- docs/decisions/routes.md` each add a line opening
   `- 2026-12-03:`.

## Out of scope

- The premise-finding definition's wording for a lane note's Out of scope.
- Moving the prose cap.
- A second fix wave or a wait in the plan phase.
- A trial or install update.
