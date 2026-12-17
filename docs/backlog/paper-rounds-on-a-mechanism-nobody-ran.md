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
  filed. The brainstorm judged that only a paid run could show it;
  round 1's fix deferred the probe to "before
  the plan".
- Rounds 1 and 2 each found the search unsound, round 2 in the shape
  round 1's fix gave it. The half was then cut from the spec, to be
  designed as a feature of its own starting from running code; round 3
  reviewed the other half only.
- After the campaign, a free probe (three agents given a search) and a
  toy on a throwaway model answered questions the rounds had argued:
  what such an agent writes, and which of the existing code paths carry
  its result correctly. The probe the brainstorm judged impossible was
  possible, on a stand-in.
- The other half, which rested on counts a single offline run could
  take, was reshaped too: round 1's fix moved one of its mechanisms,
  and round 3 found the new place conflicting with an older decision
  record (`brainstorm-missed-an-open-backlog-item.md`).
- On another feature of the same project (2026-12-14), the spec
  campaign's round 2 raised the third consecutive major finding on a
  process-kill mechanism's text, each against the previous round's fix.
  A fresh look built a toy in about twenty minutes and ran it: the
  existing mechanism left 30 to 42 survivors, two of three drafted
  designs did far worse, the held-handle design none. The spec took the
  measured design. The fresh look's trigger (a second patch to one
  passage) reached the toy only through the controller's judgment. The
  same mechanism's time bound later took three branch-review waves and a
  spec amendment (`invariant-halves-not-checked-together.md`).
- A third feature's campaign (2026-12-14, three numbered rounds)
  repeated the pattern on a deterministic mechanism nobody had run: a
  new reading of a text, built from existing functions. Each round found
  a major in the text the round before had written for it (round 1 one
  of its input cases, round 2 the change round 1's fix called for, round
  3 that change again). The fresh-look trigger (a second patch to one
  passage) fired at round 2's merge and was acted on only after round 3:
  the fix list's repeat-hits rule
  (`skills/redteaming/references/fix-application.md`) runs only where
  the controller notices the repeat. A fresh look then built the reading
  as a prototype and ran it on the project's real and generated inputs,
  and the campaign closed without a fourth round. No mechanism was
  overturned after code.

## Follow-up

Weigh a clause in the brainstorm's premise step: probe a mechanism's
first link that no run has shown (an agent's behaviour, a new reading of
a text) as the premise is probed, on a stand-in where the real one costs.
The 2026-12-13 case says the stand-in part carries the weight: the
brainstorm there had judged the probe impossible, so a clause asking only
for a free probe would not have fired. A clause of that shape was
drafted on 2026-12-17 beside the premise's route clause and not written:
it rode in that wording test's variant runs, but no case was built to
score it. A wording test can rebuild the 2026-12-13 brainstorm from its
original design. All three instances are from one project.
