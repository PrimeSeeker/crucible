# A panel round's supporting inputs named paths that do not exist

## Observation

- A redteam seat's card takes `{supporting-inputs}`: verification-only
  sources, among them the referenced code paths
  (`skills/redteaming/seat-prompt.slots.md`). Nothing at fill time checks
  that a named path exists.
- On one code project's spec campaign (2026-12-14), round 1's cards named
  two source files by paths that do not exist: the controller wrote them
  from its picture of the layout. Two of the round's seats reported it;
  round 2's cards carried the right paths.
- No finding was lost to it, as far as the round's records show; the cost
  was each seat's search and a line in two reports.

## Follow-up

One occurrence. Where it recurs, weigh a line in the slot card, or in the
dispatch composition's inputs item, that a path named in a slot is one the
controller has seen exist in this checkout, at fill time.
