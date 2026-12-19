# A fresh look's recommendation entered binding text unchecked against code

## Observation

- A change a controller adopts from a fresh look "takes the route its
  phase has for a change of its kind"
  (`skills/subagent-driven-development/references/fresh-look.md`). In a
  spec campaign that route is the round's fix wave, checked by the blind
  verifier for landing as written, and then the next panel's read.
- Round 0's mechanical pre-pass checks each claim the artifact makes
  about code, TRUE or FALSE with evidence, before any panel
  (`skills/redteaming/SKILL.md` § Round 0 — mechanical pre-pass). Nothing
  runs that check again on text added later.
- On one code project's spec campaign on an umbrella (2026-12-19), the
  fresh look at round 3 proposed a new shape for one major mechanism, the
  operator chose it, and the controller wrote it into the umbrella's
  binding text. The blind verifier found it landed as written.
- Round 4's panel then raised MAJOR findings against that text, each at a
  point where the new rule met code it had not been checked against: a
  failure path the code already handled another way, a second site the
  rule reached, a component that reads the output the rule was to keep
  away from it. Round 4 was the cap round; its fix wave closed them, and
  the campaign closed with one overturn forecast still open.

## Follow-up

Weigh whether a fresh-look recommendation adopted into binding text
should get a round-0-style claim check (each claim it makes or relies on
about code, TRUE or FALSE with evidence) before the next panel reads it,
so the panel's round is not spent finding what a mechanical check would.
Weigh against it that the next panel found these, at the cost of a round,
and that the check adds a dispatch per adoption. One instance.
