Lane: very-small (operator-confirmed 2026-11-28)

# The base comes in before Finish's suite

## Intent

On a local merge, SDD's Finish runs the suite (step 5) and only then uses
finishing (step 6), whose fast-forward is what finds that the base has moved:
it refuses, the controller brings the base into the branch, and Finish's suite
runs again. Where the base had already moved before step 5, the first run
judges a tree that never lands, and costs a full suite for nothing the second
run does not show. A controller that knew its base had moved reported
setting the binding order aside for that reason: it brought the base in
first and ran the suite once.

The change: at Finish's suite step, where the operator's answer chose a local
merge and the base branch already holds commits the branch lacks, the
controller brings the base in first, the way finishing's local merge does
after a refusal, so the suite runs once, on the tree that lands. The
fast-forward's refusal stays the guard for a base that moves later, or whose
move the early look cannot see (a remote the local base has not pulled). The
rule for a conflict resolved by hand stands as it is and covers a conflict
met here.

Premise: observed once (the report above); how often a base moves under a
feature at its Finish is not measured. Measured for git 2.56.0 on 2026-11-28:
`git rev-list --count HEAD..<base-branch>` prints 0 on a branch holding all
of its base and 8 from a commit eight behind it.

No break: nothing that works today stops working. The skills' word total
rises by the words the clause takes, and `TOTAL_CAP` rises by the same number
on the operator's ruling of 2026-11-28, the compaction that would pay for
them left to separate work.

## Change list

- `skills/subagent-driven-development/references/finish.md` step 5 opens with
  the early look, near this wording: "The suite: where the answer chose a
  local merge and `git rev-list --count HEAD..<base-branch>` prints above 0,
  the base has moved: bring it in first, as
  `crucible:finishing-a-development-branch` Option 1 does after a refusal."
  The conflict sentence and the rest of the step follow unchanged.
- `tests/prose-budget.txt`: the `subagent-driven-development` line rises to
  its new count. `tests/test_prose_budget.py`: `TOTAL_CAP` rises by the same
  number of words, in a commit whose body quotes the operator's ruling.
- `docs/decisions/records-and-workspace.md`: the Finish paragraphs (Decision
  where its statement of the order needs it, § Why › Finish for the wasted
  run, the one report and what the early look does not see) and a
  `## Changes` line.
- `docs/decisions/authoring-crucible.md`: the cap's new figure beside its
  history, and a `## Changes` line.
- `docs/backlog/`: a new item for the compaction the raise leaves owed.

## Acceptance

- `python -m pytest tests/` passes.
- From the repository root, this exits 0 (it exits 1 on the tree before the
  change, where the cap is 47387):
  `python -c "import sys; sys.path.insert(0,'tests'); import test_prose_budget as t; total=sum(t.count_words(t.REPO/'skills'/n) for n in t.skill_dirs()); assert t.TOTAL_CAP > 47387 and t.TOTAL_CAP - total == 13, (t.TOTAL_CAP, total)"`
- The Intent's outcomes (the early look placed before the suite and keyed to
  a chosen local merge, the refusal kept as the guard, the conflict rule
  untouched) are for the reviewer to judge.

## Out of scope

- Finishing with no close readout (a standalone review, an umbrella's
  landing) and an answer that chose no option: there the tests run before
  the option is chosen, and the order stays.
- The pull-request option, and fetching a remote base before the look.
- The two gaps in `docs/backlog/landing-text-at-the-cap.md`, and the
  compaction itself.
