# A brainstorm or a fix can miss a record or open item touching its area

## Observation

- On one code project, the backlog item describing a defect's blind spot
  stayed open through two features that touched its area, and neither
  feature's brainstorm cited it, though `crucible:brainstorming`
  § Context gathering (before any question) asks for backlog items
  touching the area. Both features then added uses of the operation the
  item described (`docs/decisions/evidence-and-findings.md` § A new use
  of an existing operation).
- Whether those brainstorms skipped the backlog or their search missed
  the item is unknown: per-feature workspaces are deleted at finish, so
  what they read is unseen.

- A second case, on the same project (2026-12-13), with its cause known,
  at a different step. The original design put a verdict at the loop's
  disposition; round 1's fix moved it to a refusal after a commit point,
  with a new acknowledgment. One of the project's decision records had
  retired that shape, and an open backlog item described the exact hole.
  The brainstorm never saw the shape (its design cited the same record,
  for another decision). The fix's application did not search the
  decision records or the backlog by the terms of the place the
  mechanism went (the commit point, the acknowledgment); round 2 passed
  it, and a seat of round 3 found the record. The spec was then amended
  to depart from that record openly.

## Follow-up

The second case is a missed search, not a skipped one, made where a fix
moved a mechanism (the Trace paragraph of
`skills/redteaming/references/fix-application.md`), not at the
brainstorm. Weigh having the consumer sweep, the
fix list's trace or round 0's claim table search the project's decision
records and open items by the key terms of where each new mechanism
sits, not only the code by the names it touches.

A sentence of that shape in item 5 was tested on 2026-12-17 and not
written: "Search the project's decision records and open items too, by
the terms of where each new mechanism sits." On round 1's fix rebuilt
from the second case (five fresh agents per variant, each given the
whole skill and asked to trace the fix), none of either variant flagged
the refusal's place against the record; with the sentence two named
another record governing the same place, against one without it. The
runs searched the records more, by the terms of the rule the fix
changed, not by the place it moved the mechanism to.

A read made before a feature's finish can still tell a skipped search
from a missed one where the cause is not recorded.
