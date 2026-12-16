# A census filed for later work draws a completeness MAJOR at every pass

## Observation

- On the very-small lane, one feature added a standing rule and filed an open item for later work. The item held a census: the existing sites that break the rule, each with its cause sorted.
- Every full-scope pass of the branch review then raised at least one BLOCKER or MAJOR against that census, never against the rule:
  - Pass 1: two sites missing.
  - Pass 2: three more sites, plus a gap in the mechanism the later work would use.
  - Pass 3: the census allowed a weaker fix than the rule.
  - Pass 4: one row contradicted an operator ruling the previous wave had applied.
- Each pass ran two seats, one per host. The same-host seat said Yes at pass 4. The other-host seat staked a MAJOR at every pass, each one traced from code beyond the diff.
- The run took 5 waves. Waves 4 and 5 went past the cap on the operator's answers, and the operator ended the review after wave 5's scoped re-review, with no further full pass.
- Nothing in the branch-review contract says how complete a census filed for later work must be (`skills/requesting-code-review/SKILL.md` § The branch-review loop). Each seat can therefore trace further, and a missing site reads as an intent gap, which opens a wave whatever severity the seat staked.
- The later work the item hands to re-checks every site anyway. So completeness found during review buys little and costs a wave each time; the wave cap is the only bound, and this run hit it twice (see `passes-past-the-wave-cap-are-unbounded.md`).

## Follow-up

- In the review terms, say what binds in a filed census: its invariant, its stated method and the correctness of each row it lists. A site it does not list is a minor (a lead for the later work), not a gap in the feature's intent, unless the lane note or spec promises a complete census.
- Or let the lane note's Acceptance state the census's required reach, so the reviewer judges against that.
- A row the controller's own fix makes inconsistent with a ruling (pass 4 here) is still a real defect; whichever direction is taken keeps it reviewable.
