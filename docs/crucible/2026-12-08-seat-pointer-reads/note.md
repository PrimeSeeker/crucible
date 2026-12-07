Lane: very-small (operator-confirmed 2026-12-08)

# Seat pointer reads: the read recorded

## Intent

The seat text census of 2026-12-07 left open whether a seat that skipped a
read its template leaves to it needed the file, and whether the
implementer's premise-findings section, which no implementer filled, should
stay (`docs/backlog/seat-text-census.md`). Both are now answered as far as
the evidence goes, and nothing in the skills changes: this lane records the
answers so that the next read starts from them.

Premise, measured on 2026-12-08: a blind read compared seats that made
each of four reads with seats that skipped it, by Opus judges who were not
told which seats had read the file, with a second scorer on one batch per
read. No comparison settled a pointer: one difference was suggestive only,
two were inconclusive for reasons found after the read (a floor effect, and
a sample picked by words in the outcome text), and one read's case never
arose. The maintainer ruled to keep the implementer's premise-findings
section as it is and to recheck it at a later re-audit.

Outcomes, for the reviewer to judge:

1. `docs/decisions/instruments.md` § How often seat text is used records
   the read beside the census paragraphs: for each of the four reads (the
   implementer's `writing-good-tests.md`, writing-skills and
   systematic-debugging, the very-small-lane branch reviewer's
   review-terms), the population, the sample, the result and why it does
   not settle the pointer; the method and its cost; the two lessons for a
   later read (count chances to breach, not only seats; draw a population
   from events, never from words in the outcome); and the maintainer's
   ruling on the premise-findings section. Each figure is stated once,
   with its basis. The record's positions do not change, and its
   `## Changes` gains one line saying what was recorded and that no
   position changes.
2. `docs/backlog/seat-text-census.md` keeps only what stays open: the
   premise-findings section's recheck at a later re-audit; the skipped
   reads, with the population each would need to settle it; and the cost
   of seats' concerns and questions, untouched by this lane.
3. Committed text carries no local context: one code project is named only
   as such, and its figures are aggregates.

No break: nothing a session reads changes.

## Change list

- `docs/decisions/instruments.md`: a paragraph in § How often seat text is
  used, after the paragraph on the reads a template leaves to its seat,
  and a `## Changes` line dated 2026-12-08.
- `docs/backlog/seat-text-census.md`: rewritten to what stays open.

## Acceptance

1. `python -m pytest tests/` passes, its summary line quoted.
2. `git diff --name-only master...HEAD` lists exactly
   `docs/backlog/seat-text-census.md`,
   `docs/crucible/2026-12-08-seat-pointer-reads/note.md` and
   `docs/decisions/instruments.md`.

## Out of scope

- Any change to a template, a skill or a shared reference, the four
  pointers and the premise-findings section included.
- Measuring what seats' concerns and questions cost (the backlog item's
  third follow-up).
- A corrected sample for any pointer.
