Lane: very-small (operator-confirmed 2026-12-03)

# Fix size: what the fixes behind later rounds' findings were

## Intent

The backlog item on how a tension gets closed (`docs/backlog/tension-closing.md`)
records that reviews close tensions mostly by adding a distinction, and asks
that a restructuring be weighed. The reading it invited is that a fix leans
too narrow: a finding shows the design was not general enough, and a patch
leaves the next case uncovered.

A read of 2026-12-03 tested that on the campaigns of one code project and
found otherwise there. Of the later-round findings a fix wave had introduced,
few were a further case a patch had left uncovered; the fixes that most often
drew one were those adding a mechanism, and by two readers' judgement a
narrower fix would have avoided more of them than a more general one. A
wording test then tried a rule bounding what a fix adds, where the controller
writes it, and did not support writing it: on two of three cases today's text
did not reproduce the over-building, and on the third the rule changed
nothing.

This lane records the read and the test, and changes no rule. The premise is
measured: the read is the measurement. No break.

The outcomes, for the reviewer to judge:

- The decision record on fix verification states the read's method, figures
  and limits and the test's design, result and limits, each figure as the
  readers' tables and the scores give it; it says that no rule changed and
  why, and lists the bound among its rejected options with what would reopen
  it.
- The backlog item states the current state, not a progress log: what the
  read settles for campaigns, and what stays open. What other records cite it
  for stays in it.
- No skill text, test or budget line changes.

## Change list

- `docs/decisions/fix-verification-and-merge.md`: a new `###` section after
  § Repeat hits holding the read and the test; an entry under `## Rejected`;
  a `## Changes` line.
- `docs/backlog/tension-closing.md`: rewritten to what stays open: the
  rewrite-on-recurrence rule outside campaigns (branch-review waves,
  corrections after a campaign's close) with the one-pass delay before an
  adopted restructure can land, and the question of what, if anything,
  reduces the defects of fixes that add a mechanism.

## Acceptance

1. `python -m pytest tests/` passes.
2. `git diff --name-only master...HEAD` lists only paths under `docs/`.

## Out of scope

- Any change to skill text, and so to the prose budget or its cap.
- The item's second piece, a feature of its own.
- Seat templates and the rule on adopted questions.
- Committing the test's prompts and replies: they hold a private project's
  content, so the record carries the figures alone.
