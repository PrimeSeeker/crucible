# Panel rounds argued on paper over a mechanism whose first link nobody had run

## Observation

- The brainstorm measures the premise "where a context-gathering probe
  can", before the spec (`skills/brainstorming/SKILL.md` § The
  dialogue, Presenting the design). The premise is the observation the
  feature rests on. Nothing asks the same of a mechanism the design
  proposes, where its first link is an agent's behaviour nobody has
  seen.
- On one code project's spec campaign (2026-12-13, three numbered
  rounds) the design had two halves. One rested on an agent doing a
  thing no run had shown: attaching a usable search to a defect it
  filed. The spec deferred that probe to "before the plan".
- Rounds 2 and 3 each found majors in the previous round's own fix text
  for that half. The half was then cut from the spec, to be designed as
  a feature of its own starting from running code.
- A free probe at the campaign's close and a small running model after
  it answered, in one agent run each, questions the rounds had argued:
  what such an agent writes, and which of the existing code paths carry
  its result correctly.
- The other half, which rested on counts a single offline run could
  take, went through the same rounds with no mechanism re-shaped.
- On another feature of the same project (2026-12-14), the spec
  campaign's round 2 raised the third consecutive major finding on a
  process-kill mechanism's text, each against the previous round's fix.
  A fresh look built a toy in about twenty minutes and ran it: the
  existing mechanism left 30 to 42 survivors, two of three drafted
  designs did far worse, the held-handle design none. The spec took the
  measured design. Nothing in the campaign asked for the toy; the fresh
  look's trigger (a second patch to one passage) reached it only through
  the controller's judgment. The same mechanism's time bound later took
  three branch-review waves and a spec amendment
  (`invariant-halves-not-checked-together.md`).
- A third feature's campaign (2026-12-14 to 2026-12-15, three numbered
  rounds) repeated the pattern on a deterministic mechanism nobody had
  run: a new reading of a text, built from existing functions. Each
  round found a major in the text the round before had written for it
  (round 1 one of its input cases, round 2 the change round 1's fix
  called for, round 3 that change again). The fresh-look trigger (a second
  patch to one passage) fired at round 2's merge and was acted on only
  after round 3: the fix list's repeat-hits rule
  (`skills/redteaming/references/fix-application.md`) runs only where the
  controller notices the repeat. A fresh look then built the reading as a
  prototype and ran it on the project's real and generated inputs, and
  the campaign closed without a fourth round. No mechanism was
  overturned after code.

## Follow-up

A hunch, from one campaign: where a design's first link is an agent's
untested behaviour and a free probe can show it, the brainstorm's
premise step asks for that probe before the spec is written, as it asks
for the premise's own measurement. Weigh it against
`premise-measured-at-one-seam.md`, which asks a neighbouring clause of
the same step.
