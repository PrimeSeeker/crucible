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

## Follow-up

Once a later read finds another brainstorm missing an open item touching
its area, weigh whether brainstorming should find backlog items
differently (a search by the files or operations the design touches,
say); a read made before that feature's finish could tell a skipped
search from a missed one. One case of unknown cause is no ground for a
change.
