# A written spec dropped part of the design the operator had approved

## Observation

- The brainstorm presents the design in sections, each approved in turn,
  then writes the spec and self-reviews it: placeholders, internal
  consistency, scope, ambiguity, evidence (`skills/brainstorming/SKILL.md`
  § Spec self-review). None of the five compares the written spec with the
  sections as approved. The campaign gate does: it says what changed in
  the spec since the design as the operator approved it (§ Campaign gate).
- On one code project's feature (2026-12-14) the approved design named
  several readers of a text that would all move to one shared reading.
  The written spec moved one of them to its non-goals, unannounced. The
  self-review passed it; the controller's comparison for the gate message
  caught it, and the spec was amended before the campaign.

## Follow-up

The gate caught it as designed, so the cost was a later amendment and a
gate message carrying it. Weigh moving the comparison earlier, as a sixth
self-review item (each item of each approved section, found in the spec or
named as a change), so the gate reports a deliberate change rather than
finding an accidental one. One occurrence is thin ground for words in an
always-read skill.
