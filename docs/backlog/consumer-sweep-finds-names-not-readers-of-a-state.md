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
- Another feature (2026-12-14) showed a neighbouring gap. Its design
  changed the characters a stored text may hold. The sweep searched the
  readers of that text and missed a second stored record that copies
  some of its lines and is compared with it byte for byte at a later
  step, which would have refused every changed input. The round-0
  pre-pass caught it as a BLOCKER, before any panel.
- On the draft of a later feature (2026-12-23) the design relied on an
  ordinary exception reaching the code that would stop the run, and one
  handler on the way swallows it. A review seat found it. In a test
  (2027-01-01) ten self-reviews of that draft missed it, five of them with
  the raise list, which took all five to the handler but not to what it
  swallows.

## Follow-up

The raise list answers one member of this family, an error raised on more
paths (`docs/decisions/the-spec.md` § The raise list). Four stay open:

- The consumers of a new kind of entry or state are every reader of that
  family's states, and those of a changed text are every stored record
  that copies or compares it. A sentence for the first ("for a new member
  of a family, every reader of the family's states") was in the clause
  tested on 2026-12-17, whose cases were a widened raise and a search of
  the records, so it has had no case of its own. A required list got the
  raise trace made in every run and a sentence in only some, so a list of
  that kind is the form to test.
- A handler named in the list is not read for what it swallows.
- The same trace could sit in the branch reviewer's mandate: each new or
  widened raise followed to the code that catches it.
- A campaign's fix that widens a raise after the self-review does not
  reach the list: `skills/redteaming/references/fix-application.md` sends
  its author to the consumer sweep and the trace only. Nor does a scoped
  amendment after the campaign: `skills/redteaming/references/flip-paths.md`
  asks for no self-review check.
