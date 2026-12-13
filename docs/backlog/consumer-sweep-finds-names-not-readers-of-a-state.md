# The consumer sweep finds readers of a name, not readers of a state

## Observation

- The spec self-review's consumer sweep has the author find, by search,
  the existing consumers of each symbol, file or interface the design
  changes, deletes or constrains (`skills/brainstorming/SKILL.md` § Spec
  self-review, item 5). It is worded on names.
- On one code project's feature (2026-12-13) the design added a new kind
  of entry to an existing ledger. The author's sweep searched who reads
  the new name and who calls the function it joined. It did not search
  who reads an entry while it is open: what runs before a merge inside a
  round, what holds a page's corrections while an entry stands, what a
  stall guard counts.
- The first panel round's five seats then found one such seam each, as
  separate findings.

## Follow-up

Where a second feature shows the same gap, weigh one clause in item 5:
for a new member of an existing family (an entry, a state, a record
kind), the consumers are every reader of that family's states, found by
searching the state checks, not only the readers of the new name. One
feature is thin ground for words in an always-read skill.
