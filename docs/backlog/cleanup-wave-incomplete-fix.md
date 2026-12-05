# What a cleanup wave left incomplete only the operator can reopen

## Observation

- A branch gets one cleanup wave; minors it or a later pass raises open no
  other wave (`skills/requesting-code-review/SKILL.md` § The branch-review
  loop; why: `docs/decisions/branch-review.md` § An iterative loop with a
  floor and a cap). A record correction does not reach a text that
  instructs agents.
- On one code project's branch review (2026-12-05), the full-scope pass
  after the cleanup wave found, at MINOR, that the wave's own fix was
  incomplete: two prompts still described the behaviour the wave had
  changed (`fix-leaves-texts-describing-old-behaviour.md`).
- By the rule it became a deferred minor. The controller put it to the
  operator in the close readout, recommending the fix before landing; the
  operator's answer opened a second wave, with its re-review and a third
  full-scope pass.
- The project's own instructions call a behaviour change incomplete until
  the prompts describing it follow, so landing as the rule left it would
  have carried a contradiction the project's rules forbid. The route the
  skill gave cost one exchange with the operator for a change of two
  sentences.
- The first pass's finding was that a text and the code disagreed. After
  the wave a text and the code still disagreed, at other sites. The pass
  after the wave staked that as a new minor, not as the earlier finding
  left open.

## Follow-up

Weigh whether what a full-scope pass finds a wave's fix to have left
undone, as against a new remark on its quality, reopens that wave's
finding. The decision record's ground for one cleanup wave, that cleanup
waves multiplied the later passes, stands against widening the rule. One
instance so far.
