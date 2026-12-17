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
- On another feature of the same project (2026-12-14 to 2026-12-17) the
  design widened which exits of a call raise an existing error type, from
  one case to every exit whose end the provider did not confirm. The
  caller already treated that type as fatal to the whole parallel stage,
  not to one unit; the design and its decision record stated the cost as
  one unit's output lost. Neither the author's sweep, nor two spec rounds,
  seven task reviews or twelve branch-review reports followed the raise to
  its handlers: each read the new check where it raises. A seat outside
  the review, reading the spec and the diff cold after the review ended,
  found it. The operator accepted the stage-wide stop and the records were
  corrected.
- A third feature (2026-12-14) showed a neighbouring gap. Its design
  changed the characters a stored text may hold. The sweep searched the
  readers of that text and missed a second stored record that copies
  some of its lines and is compared with it byte for byte at a later
  step, which would have refused every changed input. The round-0
  pre-pass caught it as a BLOCKER, before any panel.

## Follow-up

Where a second feature shows the same gap, weigh one clause in item 5:
for a new member of an existing family (an entry, a state, a record
kind), the consumers are every reader of that family's states, found by
searching the state checks, not only the readers of the new name. One
feature is thin ground for words in an always-read skill.

The second instance is of the same family: the consumers of a raise that
now fires on more paths are its handlers up the call chain. It also passed
every branch-review pass, so the clause may belong in the branch
reviewer's mandate as well as in item 5: each new or widened raise is
followed to the code that catches it.
