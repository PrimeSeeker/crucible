# Panel rounds argued on paper over a mechanism whose first link nobody had run

## Observation

- The brainstorm now measures a step no run has shown, in the premise or
  in a mechanism the design proposes, on a stand-in where the real run
  costs (`crucible:brainstorming` § The dialogue, Presenting the design;
  the wording test that rebuilt the three cases below:
  `docs/decisions/the-spec.md` § Why, The premise). Nothing asks the same
  during a campaign, of a mechanism a round's fix adds or re-shapes,
  which the brainstorm never saw.
- On one code project's spec campaign (2026-12-13, three numbered
  rounds) the design had two halves. One rested on an agent doing a
  thing no run had shown: attaching a usable search to a defect it
  filed. Round 1's fix deferred the probe to "before the plan". Rounds 1
  and 2 each found the search unsound, round 2 in the shape round 1's
  fix gave it. The half was then cut from the spec, to be designed as a
  feature of its own starting from running code. After the campaign, a
  free probe (three agents given a search) and a toy on a throwaway
  model answered questions the rounds had argued. The other half was
  reshaped too: round 1's fix moved one of its mechanisms, and round 3
  found the new place conflicting with an older decision record
  (`brainstorm-missed-an-open-backlog-item.md`).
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
  3 that change again). The fresh-look trigger fired at round 2's merge
  and was acted on only after round 3: the fix list's repeat-hits rule
  (`skills/redteaming/references/fix-application.md`) runs only where
  the controller notices the repeat. A fresh look then built the reading
  as a prototype and ran it on the project's real and generated inputs,
  and the campaign closed without a fourth round. No mechanism was
  overturned after code.
- The maintainer kept this side open, B being this campaign side
  (2026-12-19): "I'd keep B (there might be post-brainstorm mechanisms
  built reactively, no?)".

## Follow-up

The next feature in order: weigh a campaign-side trigger, at a round's
merge, where a fix adds or re-shapes a mechanism whose first link no run
has shown, or where a passage takes its second patch: the mechanism is
probed on a stand-in (a toy, a prototype, fresh agents given the prompt)
before the next round, as a check that runs without the controller
having to notice the repeat. Start from the second and third cases,
rebuilt at their round-2 merge, against today's text; the earlier rules
on fixes that add (`docs/decisions/fix-verification-and-merge.md`
§ What a fix adds, § Repeat hits) were tested and not written, so a
control comes first. All three instances are from one project.
