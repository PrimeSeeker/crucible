# The check on an appended report cannot tell whose section it holds

## Observation

- Before taking a seat's returned text as its report, the controller
  confirms the owed report file is on disk, an appended one holding this
  seat's section
  (`skills/subagent-driven-development/references/dispatch-composition.md`,
  item 5). Nothing marks whose section is whose.
- So a seat re-dispatched to the same appended report, whose own write
  failed, passes the check on the earlier attempt's section. No run on
  record has hit it.

## Follow-up

Where a run is found taking an earlier attempt's section for a later
seat's, mark each appended section with its seat (a heading naming the
dispatch, say) and have the check look for that mark. Until then the
hazard is noted, not fixed.
