# An invariant whose halves cannot both hold reaches code unchecked

## Observation

- A spec's constraints and invariants bind every task
  (`skills/brainstorming/SKILL.md` § Spec contract). Nothing in the spec
  self-review, the panel rounds or the terminal pass asks whether the
  promises one invariant makes can be kept together on every input.
- On one code project's feature (2026-12-14 to 2026-12-17) an invariant
  promised that a process-kill routine kills every process it holds, and
  that it returns within a fixed time bound whatever the process tree
  does. Each held process costs a few native calls to kill, and the input
  sets how many it holds, so the two halves hold together only on small
  trees. Two spec rounds and the terminal pass passed it.
- In the branch review the other-host seat found an overrun of the bound
  in passes 2, 3 and 4, each time with a fake clock and a new mix of call
  costs. Waves 1 to 3 re-priced the reserve each time (a finisher thread,
  then a fixed reserve, then a reserve scaled to the observed call cost).
  At the spent cap the controller, under the operator's delegation,
  amended the invariant: the bound covers the routine's looks and waits,
  and the kill of the processes it holds always runs to its end, its time
  logged where it passes the bound. Pass 6 then found one more native
  call starting just past the deadline, accepted under the amended text.
- A seat outside the review, reading the spec cold, also flagged the
  original invariant's wording as contradicting itself.

## Follow-up

A hunch from one feature: a check in the spec self-review or the
terminal pass's mandate that each invariant bounding a resource (time,
memory, calls) while requiring work whose size the input sets says which
half gives way on a large input. Against it: one instance, and the
terminal pass's mandate list grows. Related:
`docs/decisions/model-roles-and-effort.md` § A fresh look (a toy
settled the same mechanism's design, not its bound) and
`passes-past-the-wave-cap-are-unbounded.md` (the passes this bound took).
