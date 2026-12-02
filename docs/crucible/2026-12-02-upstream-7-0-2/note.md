Lane: very-small (operator-confirmed 2026-12-02)

# Upstream review to v7.0.2: the purpose question first

## Intent

Record the review of superpowers v7.0.1 → v7.0.2, upstream's one release
since the last review (upstream's default branch has nothing beyond it on
2026-12-02), and adopt the one change the maintainer ruled in: when a
request leaves its purpose unstated, brainstorming asks for the purpose
first, as an open question with no options to pick from; multiple choice
where it fits stays the form for the questions after it.

Premise, measured on two sides. Upstream's v7.0.2 release notes report,
from its own blind-graded evals (not rerun here), that the reason behind
a request came out before any approach in 33 of 33 conversations, against
19 of 33 with v6.4.2's brainstorming. In crucible's own runs on 0.38 (the
transcript read of 2026-11-30, 75 brainstorm-phase asks across 12
sessions), two dialogue questions asked what drove the work, both as a
menu of options; in neither did the operator answer from the options,
answering instead with the actual driver or a rethink of the premise.

Two other v7.0.2 brainstorming changes were weighed and declined: a
filter against questions whose answer would not change what gets built
(the same read classed 72 of the 75 asks substantive, so the failure did
not show), and options carrying a recommendation (61 of the 75 carried an
explicit one, 13 an implicit one).

No break: the change alters what a brainstorm asks first, and nothing
that works today stops working.

## Change list

- `skills/brainstorming/SKILL.md` § The dialogue, the first bullet: one
  question per message; an unstated purpose is asked first, open-ended,
  with no options; multiple choice where it fits after that.
- `docs/decisions/brainstorming-first.md`: the Decision's Questions line
  states the new position; § Why § Questions gives its basis (upstream's
  evals, external; the two cases from crucible's runs, measured, as
  counts only); a `## Changes` line.
- `docs/upstream.md`: the last fully reviewed version becomes v7.0.2, with
  its dispositions file named; rows change only where a disposition does.
- `docs/crucible/2026-12-02-upstream-7-0-2/dispositions.md`: each v7.0.2
  change group with its disposition and reason, and the maintainer's
  ruling of 2026-12-02.
- `tests/prose-budget.txt`: brainstorming's count raised to the new
  count.

## Acceptance

1. `python -m pytest tests/` passes.
2. `git diff --name-only master...HEAD` lists the five files of the
   change list, this note, and the two the operator's cap ruling of
   2026-12-02 adds (`tests/test_prose_budget.py`'s `TOTAL_CAP` to
   47,399, `docs/decisions/authoring-crucible.md`), and nothing else.
3. For the reviewer: brainstorming's dialogue asks an unstated purpose
   first, open-ended and with no options, and keeps multiple choice where
   it fits for the questions after it; the decision record's Decision,
   Why and Changes agree with that text; `docs/upstream.md` names v7.0.2
   as the last fully reviewed version and points at the dispositions
   file, which gives every change group of the v7.0.1 → v7.0.2 diff a
   disposition; no committed text names or describes the project the
   0.38 runs were on.

## Out of scope

- The declined brainstorming changes above, and every other v7.0.2 change
  (their dispositions say why).
- The router, other skills, and the README (its "asks questions one at a
  time" stays true).
- A trial or release, and any install update.
