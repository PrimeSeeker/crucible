# An implementer's scratch directory has no owner

## Observation

- The dispatch composition gives a read-only seat a scratch directory, its
  card's scratch slot, at a fixed place in the workspace
  (`skills/subagent-driven-development/references/dispatch-composition.md`),
  and the seat rules have the seat create its own scratch subdirectory
  before building its diff. The implementer's card has no scratch slot.
- One code project's instruction file requires every dispatch to name a
  scratch directory outside tracked paths. On a very-small lane
  (2026-12-14) the controller named one in the implementer's dispatch
  without creating it. The implementer's first background test run wrote
  its output there and failed on the missing directory; the seat created
  it and went on. Its remark: "the scratch directory named in the dispatch
  did not exist, so my first background test run failed on a missing
  directory; I created it."
- On a code project's folded-lane feature (2026-12-16), the same
  happened to a task's implementer: the dispatch named a scratch
  directory the controller had not created, the first redirected test
  run exited 1 on it, and the seat created it. A branch-review seat on
  that feature also found that a probe script run from its scratch
  directory could not import the project's package, which resolves only
  from the repository root, and ran it from the root instead.

## Follow-up

Say who creates a scratch directory a dispatch names: the controller
before dispatch, or the seat as its first step, as the seat rules already
have review seats do. Where a project asks for one on every dispatch,
weigh giving the implementer's card the same slot the review seats have,
so the place is fixed rather than improvised per dispatch.
