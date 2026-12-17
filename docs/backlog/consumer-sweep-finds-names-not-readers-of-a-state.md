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
  one unit's output lost. Neither the author's sweep nor two spec rounds
  followed the raise to its handlers, and no record of the feature's own
  reviews names the stage-wide effect. A seat of a separate review the
  maintainer ran, reading only the spec before execution began, found
  it: the miss was catchable before any code. The operator accepted the
  stage-wide stop and the records were corrected.
- A third feature (2026-12-14) showed a neighbouring gap. Its design
  changed the characters a stored text may hold. The sweep searched the
  readers of that text and missed a second stored record that copies
  some of its lines and is compared with it byte for byte at a later
  step, which would have refused every changed input. The round-0
  pre-pass caught it as a BLOCKER, before any panel.

## Follow-up

Two features now show the gap, in one family: the consumers of a new
member of a family (an entry, a state, a record kind) are every reader
of that family's states, and the consumers of a raise that now fires on
more paths are its handlers up the call chain.

A clause of that shape in item 5 was tested on 2026-12-17 and not
written: "for a new member of a family, every reader of the family's
states; for a raise on more paths, every handler up its callers". On a
self-review rebuilt from the second instance's draft (five fresh agents
per variant, each given the whole skill), the existing text found the
stage-wide stop in 1 of 5 runs and the clause in none. The runs returned
nine to thirteen findings each; none of the clause's runs treated the
widened raise as a raise on more paths, and the trace to its handlers
was one cross-file trace among many. The variant also carried other new
clauses beside this one, so the clause was not tested alone. A form not
yet tried, which might move which trace gets done, to test the same way:
a required output of the self-review, such as each raise the design
widens listed with the handlers found for it.

The same trace could sit in the branch reviewer's mandate: each new or
widened raise followed to the code that catches it. The second instance
was catchable from the spec before any code, which favours the
self-review, but the feature's own reviews did not catch it either.
