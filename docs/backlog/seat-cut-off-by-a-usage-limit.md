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
- On a third feature (2026-12-14 to 2026-12-16, same host) a seat on the
  other host stopped at once on the account's usage limit three times: a
  third-round panel seat, an extra review seat and a branch-review seat.
  Each run exited 1 with an empty saved report, and its end fired the
  controller's completion notice as a finished seat's would. The dispatch
  reference has the controller add the controller-saved mark to the file
  `-o` saved (`skills/using-crucible/references/claude-code-dispatch.md`,
  **Seat on another host**) and says nothing a run must show first. The
  controller checked the exit code and the report's size before the mark,
  and retried each seat after the reset.

## Follow-up

Candidates, from two features:

- The task loop names the order for a cut-off implementer: resume the same
  seat where the host can; otherwise the tree check before the next
  dispatch attributes the leftover edits, and a replacement starts from
  them or from a clean tree, the controller's call recorded in the ledger.
- The dispatch reference names a safe check for a host-side failure
  (exit code plus a fixed marker) beside any rule that keeps a seat's
  output unread.
