# A brainstorm can miss an open backlog item touching its area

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

- A second case, on the same project (2026-12-13), with its cause known.
  A feature's design put a refusal after a commit point and gave it a
  new acknowledgment. One of the project's decision records had retired
  that shape, and an open backlog item described the exact hole. The
  brainstorm's context gathering and its consumer sweep searched the
  code by the names the design touched; neither searched the decision
  records or the backlog by the terms of the place the mechanism went
  (the commit point, the acknowledgment). Round 0 and two panel rounds
  passed it; a seat of the third round found the record. The spec was
  then amended to depart from that record openly.

## Follow-up

The second case is in: the search missed, it was not skipped. Weigh
having the context gathering, the consumer sweep or round 0's claim
table search the project's decision records and open items by the key
terms of where each new mechanism sits, not only the code by the names
it touches. A read made before a feature's finish can still tell a
skipped search from a missed one where the cause is not recorded.
