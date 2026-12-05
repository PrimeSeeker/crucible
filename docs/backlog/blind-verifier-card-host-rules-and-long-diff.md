# The blind verifier's card has no place for a project's seat rules or a long diff

## Observation

- The blind verifier's card takes the fix list verbatim and the artifact's
  diff as slots, and says "add no input beyond these slots"
  (`skills/redteaming/verifier-prompt.slots.md`).
- On one code project's spec campaign (2026-12-04), two things did not
  fit:
  - the project's rules for every seat (which checkout to stay in, what
    data never to open, what never to run) had no slot. The controller
    added them after the card, which the card's dispatch line forbids as
    written;
  - a round's diff was too long to paste into a dispatch. The controller
    gave the fix list and the diff as files under the workspace and named
    their paths in the slots.
- In the plan phase the verifier could not check a delta claim whose
  subject was named only in the spec, which it does not read; that was the
  controller's claim leaning on the spec, and is noted here only as the
  other side of the same blindness.

## Follow-up

Weigh a slot for a pointer to the host's seat rules, which carries no
rationale and so leaves the seat blind, and a line that the fix list and
the diff may be given as files. Other instruments take the same pointer in
their requirements slot. One feature, two rounds.
