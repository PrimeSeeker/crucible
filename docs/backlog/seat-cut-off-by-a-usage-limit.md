# A seat cut off by the host's usage limit has no stated handling

## Observation

- The dispatch composition's shared-tree rules have the controller compare
  the tree before and after a review seat's window, and panels have a rule
  for a lost seat (`skills/redteaming/references/panels.md`). Nothing in
  the task loop or the branch-review loop says what to do with a seat the
  host's usage limit stops mid-work.
- On one code project's feature (2026-12-16) the weekly usage limit cut an
  implementer off mid-edit, leaving uncommitted edits in the shared tree.
  The controller waited for the reset and resumed the same agent, which
  finished its task from its own context; a fresh implementer would have
  met edits it did not make.
- On the same feature a review seat on the other host hit its usage limit
  twice: an empty output file and exit 1. The round ran one seat short.
  Telling a host-side failure from a seat's empty verdict without reading
  the captured output, which the round's rules kept unread, took counting
  a fixed error marker in its log.

## Follow-up

Candidates, from one feature:

- The task loop names the order for a cut-off implementer: resume the same
  seat where the host can; otherwise the tree check before the next
  dispatch attributes the leftover edits, and a replacement starts from
  them or from a clean tree, the controller's call recorded in the ledger.
- The dispatch reference names a safe check for a host-side failure
  (exit code plus a fixed marker) beside any rule that keeps a seat's
  output unread.
