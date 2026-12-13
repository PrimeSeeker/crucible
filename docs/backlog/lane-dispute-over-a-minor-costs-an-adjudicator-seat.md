# On the lane, contesting a MINOR costs an adjudicator seat

## Observation

- On the very-small lane every diff counts as the controller's own, "so
  a finding you contest, at any wave, goes to the adjudicator; you never
  dismiss or park one yourself"
  (`skills/subagent-driven-development/references/very-small-lane.md`).
- "a lead the reviewer CONFIRMED as an intent or scope gap counts as one,
  whatever its staked severity" (`skills/requesting-code-review/SKILL.md`
  § The branch-review loop, what opens a wave), "one" being a BLOCKER or
  MAJOR.
- On one code project's lane review (2026-12-13, first pass with an extra
  seat on another host) the extra seat staked a MINOR saying a backlog
  item was owed for two neighbouring mechanisms the note had put out of
  scope, and ruled the matching lead CONFIRMED as an intent gap. The
  default-role reviewer had ruled the same lead LEFT. The controller
  judged the item not owed.
- The two rules together left two ways out: file an item the controller
  believed false, or dispatch an adjudicator. It dispatched one, a
  default-role seat of about 115k tokens and three minutes, which
  dismissed the finding after probing one of the two mechanisms.
- The same review's first adjudication batch (two findings staked MAJOR)
  cost about 144k tokens. So the question whose worst outcome was one
  backlog item cost nearly as much as the two that could have changed
  the code.

## Follow-up

A hunch, from one run: weigh a floor on what the lane sends to an
adjudicator. For instance, a contested finding staked MINOR, or a lead
ruled CONFIRMED whose fix is a record and no change to what ships, joins
the next full-scope pass as a lead with the controller's evidence,
instead of taking a seat of its own. The cost of that shape: the next
pass's reviewer rules on the controller's own diff with the controller's
argument in hand, which is what the lane's rule exists to prevent.
