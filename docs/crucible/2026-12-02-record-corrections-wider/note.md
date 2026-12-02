Lane: very-small (operator-confirmed 2026-12-02)

# Record corrections, widened

## Intent

Since 2026-11-23, once a branch review has ended, the controller may itself
correct a statement a pass's MINOR found false or misattributed, but only in
a decision record or in an open item that binds no work
(`crucible:requesting-code-review` § The branch-review loop, **Record
corrections**). In the read of 2026-11-30 (`docs/decisions/branch-review.md`
§ Record corrections) controllers made 10 such corrections, 5 beyond that
letter: to reference documents, adding what a document omitted, or to a
feature's own readout. One corrected open item became a later feature's
incoming document. The maintainer agreed in principle to widening the rule.

Goals:

- The rule reaches any committed document of the project that instructs no
  agent and binds no work: decision records, documentation, and open items.
  Text that an instruction file or a skill points agents to as rules
  instructs agents and stays out.
- For an open item, "binds no work" is replaced by one condition the
  controller can check: no feature in flight has taken the item as its
  incoming document. Before one does, a correction is as safe as Finish's
  unreviewed writing of the item, and the feature that takes it reviews it
  as input; while one has, a change goes through that feature. Once that
  feature lands or is discarded, what remains of the item is in reach
  again.
- A correction still applies only what the finding states, adding nothing
  it does not. Readouts stay out (they are workspace records, not committed
  documents).
- Everything else about the rule stands: no wave, no further pass, the
  gate on the tests and checks that read the document, the ledger mark and
  the close readout naming each correction.

Non-goals: corrections that add missing content; any change to waves, the
cleanup wave or full-scope passes; the terminal pass's record corrections,
a different mechanism of the same name.

Premise: the 2026-11-30 read's counts, measured (a reader's classification
of each correction), as recorded in `docs/decisions/branch-review.md`.
Break: none; the change widens what a controller may do.

## Change list

- `skills/requesting-code-review/SKILL.md` § The branch-review loop,
  **Record corrections**: the sentence takes the reach and the open-item
  condition above; about +25 words, `tests/prose-budget.txt` raised to
  match (TOTAL_CAP leaves 69 words).
- `docs/decisions/branch-review.md`: the Decision's **Minors** exception
  states the new reach; § Record corrections gains why (the five
  overreaches, the incoming-document incident, the maintainer's two
  answers of 2026-12-02); a `## Changes` line.
- `docs/backlog/record-corrections-wider.md` deleted; the bullet pointing
  at it in `docs/backlog/skill-rewrite-reaudit.md` removed.

## Acceptance

- `python -m pytest tests/` passes (prose budget, claude-ism scanner,
  anchor citations included).
- `docs/backlog/record-corrections-wider.md` no longer exists
  (`test ! -e docs/backlog/record-corrections-wider.md`).
- The rule, as the branch reviewer reads it, reaches decision records,
  documentation and open items no feature in flight has taken as its incoming
  document, and keeps out text that instructs agents, documents that bind
  work, additions beyond the finding, and readouts.

## Out of scope

- The full-scope pass after a wave, the cleanup wave and the other
  reopened questions in `docs/backlog/skill-rewrite-reaudit.md`.
- The terminal pass's `## Record corrections` (`crucible:redteaming`).
