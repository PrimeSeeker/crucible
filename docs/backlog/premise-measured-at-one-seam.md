# A premise measured at one seam is taken for every route

## Observation

- `crucible:brainstorming` § The dialogue has the controller measure the
  premise "where a context-gathering probe can". Nothing there asks on
  which of the production routes that reach the behaviour the
  measurement holds.
- On a very-small lane of a code project (2026-12-06) the premise was that
  one validation layer refuses a whole request for one bad part. The
  controller's probe drove that layer directly, the seam the incoming
  backlog item named, so it could only confirm the item's own framing. The
  implementer then found two more layers in front of it on the production
  routes, a library's input check on one route, which could be switched
  off, and on another route one which could not. The fix reached one route
  only and became a premise ask.
- Later in the same feature the same slip recurred at a decision ask. The
  controller stated the fix's reach stage by stage from a probe of a
  route, without tracing which stages run on that route. The operator
  ruled on it, and the next full-scope pass found one more stage on the
  unfixed route, so the ruling was asked again.
- Both times a later seat caught it (the implementer, then the branch
  reviewer), at the cost of a premise ask and a re-asked ruling.
- On a second code project's feature (2026-12-14, folded route), the spec
  campaign's round-0 pre-pass staked a BLOCKER on a route claim (that one
  route's handler goes through a composed component) from the function's
  own docstring and a probe of the function, naming no production caller.
  The controller applied it as fact; a round-1 seat found that no
  production caller reaches the function on that route.

## Follow-up

Weigh one clause in `crucible:brainstorming` § The dialogue, where the
premise is measured: name the production routes that reach the
behaviour, and measure on each, or state the ones not measured. The same
clause would bind a decision ask that states a change's reach (the
router's § Decision asks) and the round-0 pre-pass's claim table
(`crucible:redteaming` § Round 0 — mechanical pre-pass), where a claim
that a function serves a route would cite the route's caller at its call
site. Two features now show the slip, at three different steps.
