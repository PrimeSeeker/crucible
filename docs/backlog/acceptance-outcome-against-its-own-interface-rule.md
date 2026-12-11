# An acceptance outcome contradicted the spec's own interface rule

## Observation

- On one code project's spec (2026-12-11), an acceptance outcome asked
  for a result that the spec's own interface rule ruled out in one of the
  cases the outcome's first sentence reached. The contradiction passed
  the round-0 pre-pass, two panel rounds, the terminal pass and its
  second read.
- The plan phase's seat on another host found it, by working one case
  through both texts. The repair was a contained amendment of the
  outcome, splitting it into its cases, and cost the plan phase one fix
  item.
- The round-0 pre-pass checks code claims, liveness and runnable claims
  (`skills/redteaming/SKILL.md` § Round 0 — mechanical pre-pass). Nothing
  in it traces an acceptance outcome against the interface rule it tests.

## Follow-up

Weigh a pre-pass duty: for each acceptance outcome, name the interface
or constraint text it tests and work each case the outcome's wording
reaches through both. A hunch about the place; the miss is observed
once.
