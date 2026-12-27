# A seat's findings reach another seat of the same pass through the ledger

## Observation

- In a full-scope pass with extra seats, each report is to be taken by
  itself (`skills/requesting-code-review/extra-seats.md`), and the
  reviewer's template says that other seats' reports are not the seat's
  to read. The same template lets it read the ledger
  (`skills/requesting-code-review/code-reviewer.source.md` § Read
  Scoping).
- Nothing says when the controller may enter a pass's findings in the
  ledger. The rule on commits while a seat works does not cover it: the
  ledger is not tracked, so the status check sees no change either.
- In one code project's branch review (2026-12-27, a branch reviewer and
  two seats on other hosts), the controller entered the findings of the
  seat that came back first while the branch reviewer was still reading.
  The branch reviewer read the ledger, and its report says of two of the
  points in one finding that the ledger has another seat raising them.
  Whether it would have found them alone cannot be told. The pass still
  counted as separate reads.
- `docs/decisions/branch-review.md` § Extra seats in a full-scope pass
  rejects handing an extra seat's findings to the branch reviewer as
  leads; this does the same by accident, and nothing shows it but a
  reviewer who says so.

## Follow-up

Weigh one clause in `extra-seats.md`: nothing of a pass's reports enters
the ledger, or any other file a seat's card points at, until the pass's
last seat has returned or been lost. A controller who must note something
sooner has `process-notes.md`. One instance.
