# A preset was proposed before the design's new data flow was traced

## Observation

- The arrangement is chosen at the close of the design presentation, by
  the overturn question
  (`skills/brainstorming/references/proposing-the-arrangement.md`). Nothing
  there asks the controller to trace a data flow the design adds, from its
  producer to its consumer, before naming a preset.
- In one code project's brainstorm (2026-12-14) the design added a channel
  carrying one stage's notes to a later stage. The controller proposed the
  very-small lane for it and only then read the hand-over between the two
  stages: a stored completion contract, and an ordering against a restore
  step that the new files would have to respect. The lane no longer fit,
  and the controller proposed splitting the channel into a feature of its
  own with a spec campaign, which the operator accepted.
- Reading the seam earlier would have cost a few file reads; the late read
  cost one approval message and a rearranged batch.

## Follow-up

Related to `premise-measured-at-one-seam.md`: both are a claim made from a
seam not yet traced. Weigh one clause in the arrangement reference: before
proposing a preset for a design that adds a data flow, trace it through
every stage boundary it crosses. One case is thin ground for words in a
step every feature reads; wait for a second.
