# Section references in backlog items go unchecked

## Observation

- `tests/test_references.py` resolves file and section references in
  `skills/`, `hooks/`, `docs/decisions/` and `docs/upstream.md`
  (`iter_scan_files`); `docs/backlog/` is not among them.
- Backlog items cite skill sections (`crucible:<skill> § <heading>`) and
  decision-record sections, and those headings move. A reference that goes
  stale in an item is caught only by a reader. In one branch review of
  2026-12-08, a reviewer checked an item's references by hand.

## Follow-up

Add `docs/backlog/*.md` to the scanned surfaces, and fix whatever stale
references the first run finds in the same change.
