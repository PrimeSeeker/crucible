Lane: very-small (operator-confirmed 2026-12-17)

## Intent

A brainstorm measures the premise where a context-gathering probe can,
but nothing asks on which production routes the measurement holds. On a
code project's very-small lane the probe drove the one validation layer
the incoming backlog item named; on two production routes other layers
sat in front of it, and the fix reached one route only.
`crucible:brainstorming` § The dialogue, Presenting the design, gains one
clause: the premise is measured on each production route that reaches
the behaviour, and any route not measured is named.

Premise, measured: a wording test rebuilt that case from the project's
history, five fresh default-role agents per variant, each given the
whole skill, all of one host. With today's text, no run measured or
found the layer in front (one named a host-side check that might sit in
front as not measured). With the clause alone, all five measured each
route from its real entry and found it. A first variant carried the
clause beside the other new clauses; it also tried two consumer-sweep
clauses (the handlers of a raise that fires on more paths; decision
records and open items searched by where a mechanism sits), on cases
rebuilt from two other misses, and neither did better than today's text.
They do not ship; the three backlog items they answered stay open, with
the results and with corrections the check of their observations found.
No break: the change is text an agent reads at a brainstorm.

## Change list

- `skills/brainstorming/SKILL.md`, Presenting the design: "Measure the
  premise first where a context-gathering probe can," gains "on each
  production route that reaches the behaviour, naming any not measured",
  the wording the test ran.
- `tests/prose-budget.txt`: brainstorming raised by the counted growth
  (12 words). `tests/test_prose_budget.py`: `TOTAL_CAP` raised by the
  same, on the operator's ruling of 2026-12-17, which the commit body
  quotes from the request file.
- `docs/decisions/the-spec.md`: the Decision "The premise is stated"
  names the routes; § Why, The premise, gains the incident and the
  wording test's result; a `## Changes` line.
- `docs/backlog/premise-measured-at-one-seam.md`: keeps the open parts
  (a decision ask stating a change's reach; round 0's route claim),
  corrected to one project.
- `docs/backlog/paper-rounds-on-a-mechanism-nobody-ran.md`: corrected
  (the search half cut after round 2; the other half reshaped at round
  1; the brainstorm judged the probe impossible, not merely deferred it;
  three agents, not one; the third feature's dates); notes the first-link
  clause was drafted and not tested.
- `docs/backlog/consumer-sweep-finds-names-not-readers-of-a-state.md`:
  the stage-wide stop's finder corrected (a seat reading the spec before
  code); the null result added.
- `docs/backlog/brainstorm-missed-an-open-backlog-item.md`: case 2 placed
  at the step it happened (a round-1 fix moved the mechanism; the
  brainstorm never saw that shape); the null result added.

## Acceptance

- `python -m pytest tests/` passes; any skip is named with its reason.
- `python -c "import sys; sys.path.insert(0, 'tests'); from pathlib import Path; from test_prose_budget import count_words, TOTAL_CAP; n = count_words(Path('skills/brainstorming')); assert n > 5508 and TOTAL_CAP > 48304, (n, TOTAL_CAP)"`
  exits 0 (it fails on the pre-change tree).

## Out of scope

- Any change to the consumer sweep, the fix list's trace, round 0's claim
  table, a decision ask's reach, the branch reviewer's mandate, or a
  first-link probe clause.
