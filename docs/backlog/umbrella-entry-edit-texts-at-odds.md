# Two texts read at odds on a child's fix changing its own umbrella entry

## Observation

- `skills/redteaming/references/fix-application.md` says "A child's fix
  list never changes umbrella content."
  `skills/brainstorming/references/umbrella-children.md` § Edits lists,
  among the lightly held edits that ride a child's branch, "a child's
  clarification of its own entry, stated in its spec, that changes nothing
  another entry waits on".
- On one code project's child feature (2026-12-04), three fix waves of its
  spec campaign each changed a sentence of the child's own entry in its
  umbrella. One corrected a statement a later operator decision had made
  false (the entry said the child lands without a break; the operator had
  since accepted one).
- The controller took the route of the child's clarification, and noted
  that correcting a false statement stretches the word. The other route
  the texts offer, a binding change landed on a branch of its own with the
  operator's approval of its diff, is heavy for one sentence that the
  operator's own decision had already settled.

## Follow-up

Make the two texts agree: `fix-application.md` names the exception
§ Edits allows, or points to it. Weigh whether a child's correction of its
own entry, following an operator decision recorded in the child's decision
record, is among the lightly held edits by name. One feature, three waves.
