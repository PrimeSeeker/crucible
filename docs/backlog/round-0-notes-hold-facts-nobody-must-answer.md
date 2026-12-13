# Round 0's notes can hold facts that change the design's reading, and nothing answers them

## Observation

- Round 0's pre-pass produces a claim table, checks liveness and stakes
  a severity on each finding, which decides what its fix list takes
  (`skills/redteaming/SKILL.md` § Round 0 — mechanical pre-pass). What
  it writes outside findings binds nobody.
- On one code project's spec campaign (2026-12-13) the pre-pass's notes
  held three facts the spec did not state and a reader needed: a
  measurement on the motivating input, a frozen arm of a scope rule, and
  a rule that held at one entry point only. None was a finding, so no
  rule made the controller act on them, and the panel rounds met them
  again as seams.

## Follow-up

A hunch, from one run: round 0's report could carry "facts the spec does
not state and a reader would need" as a section its fix list must
answer, each written into the spec or declined with a reason. Weigh it
when a second campaign shows a pre-pass note that a later round had to
rediscover.
