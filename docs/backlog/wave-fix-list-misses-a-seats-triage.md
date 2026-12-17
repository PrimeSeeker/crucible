# A branch-review wave's fix list missed items a seat's triage sent to it

## Observation

- `crucible:requesting-code-review` § The branch-review loop lets
  whatever the controller judges worth fixing ride the open wave, each
  minor left out owing a reason in the close readout. Until 2026-12-17
  it sent a pass's FIX-IN-WAVE items and trivial minors into that wave,
  and counted a lead a reviewer CONFIRMED as an intent or scope gap as a
  BLOCKER or MAJOR. These live in each seat's
  Ledger Triage section, after its Issues and Questions. Nothing
  checks the fix dispatch's list against those lines.
- On a code project's feature (2026-12-16, two seats in the first
  full-scope pass, one on another host), the controller read the second
  seat's report by line ranges and missed its Ledger Triage section. The
  wave's dispatch lacked four FIX-IN-WAVE items and one lead the seat had
  CONFIRMED as an intent gap. The miss came to light only because the
  implementer's report asked about one of the four. The controller resumed
  the implementer within the same wave, so it cost no extra wave, only a
  second implementer pass and a later re-review.
- Related: `diff-read-once-against-a-read-limit.md` (reading past a read
  limit).

## Follow-up

Weigh one step in § The branch-review loop, step 2, before the fix
dispatch: list each seat's FIX-IN-WAVE, CONFIRMED and RECOMMENDED lines
and give each a disposition (rides the wave, opens it, or a ledger line),
so a section skipped in reading shows as lines without one. One instance
so far.
