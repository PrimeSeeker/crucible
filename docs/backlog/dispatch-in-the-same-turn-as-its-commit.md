# A seat was sent to a commit that had failed

## Observation

- On one code project (2026-12-25) a controller ruled on an implementer's
  question, amended the spec and the plan, and resumed the implementer with
  a message naming the amendment. The commit and the message went out as
  two tool calls of one turn. The commit's script failed, and the message,
  which did not depend on it for the host, was delivered all the same: the
  seat was told to read text that did not exist.
- The controller saw the failure in that turn's results, committed the
  amendment and sent a correction, all within half a minute. No other cost
  was seen. A controller that did not read the results closely would have
  had an implementer build on the old contract.
- The repair broke a rule: the amendment was committed while the seat was
  at work, which `skills/subagent-driven-development/references/dispatch-composition.md`
  § Shared-tree rules forbids.
- That section says to dispatch a window's seats with no tracked or staged
  change, and has the controller write `git status` to a file before the
  window's first seat. In execution the windows are the review seats
  (`skills/subagent-driven-development/SKILL.md`), so no such check stands
  before an implementer is dispatched or resumed. Nothing says that a
  dispatch waits for the output of the commit it names, and a host that
  runs several tool calls of one turn invites sending both together.

## Follow-up

One clause in § Shared-tree rules, for every seat, a resumed one
included: a dispatch or message that names a commit goes out in a later
turn than the commit, after its output is read. One instance so far, so
weigh it against the words it adds for every controller.
