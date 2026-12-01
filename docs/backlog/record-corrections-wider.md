# Record corrections: wider than the rule's letter

## Observation

- Since 2026-11-23, once a review has ended, the controller may itself
  correct a statement a pass's MINOR found false or misattributed in a
  decision record or an open item that binds no work
  (`docs/decisions/branch-review.md` § Record corrections).
- In the read of 2026-11-30 (its scope and limits in
  `docs/decisions/fix-verification-and-merge.md` § Blind verification),
  controllers on one code project made 10 such corrections in 8 of 14
  features. 5 went beyond the rule's letter: they reached reference
  documents, added what a document omitted or corrected a feature's own
  readout. At three closes the controller told the operator it had gone
  beyond the rule, at one of them that the rule may be narrower than it
  should be; that controller's notes say a false clause in a reference
  document otherwise costs a whole wave or a backlog item for two words.
- One correction reached a document that binds work: an open item that a
  later feature took as its incoming document, whose brainstorm found the
  corrected item contradicting the umbrella and asked the operator. Two
  others corrected an item a reviewer had called a follow-up's only brief,
  and one more added a measuring method to an open item, which the reader
  judged to instruct later work.
  No later pass read the corrections except in one feature, where it
  raised nothing on them.
- The controller's recommendation in its readout of that read: "Widen
  record corrections to one-clause false statements in reference
  documents, and exclude open items a later feature builds from." The
  maintainer: "OK with widening, I guess". That is an agreement in
  principle to take the widening up; nothing is built, and no position in
  `docs/decisions/branch-review.md` has changed.

## Follow-up

Design the widening as a change of its own: which documents and which
statements it reaches, and how an open item a later feature builds from
stays out, the recommendation's second half, which the answer did not
address on its own. Put the shape to the maintainer before building it.
