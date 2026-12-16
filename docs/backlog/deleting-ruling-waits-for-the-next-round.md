# A ruling that only deletes waits for the next round's fix list

## Observation

- An operator ruling that arrives after a round's readout rides the next
  round's fix list (`skills/redteaming/references/round-readout.md`), so
  the next round's seats read text the ruling has already removed. A round
  whose own fix wave adds, removes or re-shapes a major mechanism is never
  the stop round (`skills/redteaming/SKILL.md` § Stop rule and terminal
  pass).
- On one code project's spec campaign (2026-12-14) the operator's answer
  to round 1's readout withdrew one decision from the feature. Round 2's
  seats read the withdrawn decision's text, still in the artifact; two of
  them each staked a BLOCKER restating the carried ruling. Its removal, a
  mechanism removal in round 2's own wave, barred round 2 from being the
  stop round. The campaign stopped after round 2 only because the
  operator's delegation let the controller set that clause aside.

## Follow-up

A hunch from one campaign: a ruling that only deletes (a decision
withdrawn, its text cut with nothing added) lands before the next round
is dispatched, checked by that round's full-scope read, and its removal
does not count against the stop. Against it: a deletion can strand a
consumer elsewhere in the artifact, which is what the round's read is for;
landing it first keeps that read, but the controller's edit then has no
fix list of its own to be checked against.
