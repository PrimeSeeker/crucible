# A premise measured at one seam is taken for every route

## Observation

- `crucible:brainstorming` § The dialogue now has the premise measured on
  each production route that reaches the behaviour, any route not
  measured named (`docs/decisions/the-spec.md` § Why, The premise, has
  the incident and the wording test). The same slip shows at two other
  steps, which nothing asks it of.
- A decision ask stating a change's reach. On a code project's very-small
  lane (2026-12-06), once validation layers were found in front of the
  one the premise was measured at, the controller stated the
  fix's reach stage by stage from a probe of one route, without tracing
  which stages run on that route. The operator ruled on it, and a later
  pass found one more stage on the unfixed route, so the ruling was asked
  again. The commit adding that stage is on record; the ask, the ruling
  and who found it are not.
- Round 0's route claims. On a folded-route feature of the same project
  (2026-12-14), the round-0 pre-pass's fix wrote a route claim (that one
  route's handler goes through a composed component) naming no production
  caller. The controller applied it as fact; round 1 found that no
  production caller reaches the function on that route. The same round-1
  fix also added a validation layer in front on two routes, which the
  round-0 text had missed.

## Follow-up

Weigh the route clause at the two other steps: a decision ask that
states a change's reach (the router's § Decision asks), and round 0's
claim table (`crucible:redteaming` § Round 0 — mechanical pre-pass),
where a claim that a function serves a route cites the route's caller at
its call site. All three instances are from one project.
