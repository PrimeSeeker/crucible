# A fix item that contradicted its finding passed blind verification

## Observation

- The blind verifier checks that every fix-list item landed, that nothing
  outside the list moved, and each delta claim; by design it reads neither
  the findings nor the fix rationale (`skills/redteaming/verifier-prompt.md`;
  `docs/decisions/fix-verification-and-merge.md` § Blind verification).
- On one code project's spec campaign (2026-12-04), the controller wrote a
  fix item that stated the opposite of the finding it answered: two seats
  and the controller's own check had shown that no call of one kind can
  undo a certain state, and the item wrote into the spec that one can.
  - The verifier marked the item landed, as its mandate asks.
  - The next round's three seats did not catch the sentence.
  - The round readout repeated it to the operator in softened form.
  - The terminal pass caught it.
- In the same campaign a fix wave added a sentence written from reasoning
  and not from a run. The verifier marked its claim TRUE with a caveat; of
  the next round's three seats, the one on the other host found it false,
  with a reproducer.
- The cause of both is the controller's slip in writing the fix. What the
  runs show is that nothing between the fix list's authoring and the next
  full read compares an item with the evidence of its finding.

## Follow-up

Where another run shows a fix item contradicting its finding, weigh a
check on the controller's side as it writes the list (each item read
against its finding's evidence line before it is applied). Widening the
verifier's read is not the candidate: its blindness forbids it. The
terminal pass caught this instance, which may be the backstop intended.
