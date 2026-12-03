# Redteam campaigns: what would settle the cap

## Observation

- A recount of past campaign records (2026-10-12) supported neither
  raising nor lowering the cap of four rounds: no fresh-panel round past a
  valid stop is on record, so stopping later is as untested as stopping
  earlier.
- Two reads of one code project's runs under the overturn question
  (2026-11-23 and 2026-11-30) found no round run past a valid stop, by
  inference: each round after the first followed a wave that changed a mechanism, a
  flagged stop or the operator's word. Of their campaigns, one in 23 and
  two in 13 reached the cap.
- A read of 2026-12-03 showed no stop of those campaigns overturned after
  code by a defect its panels could have seen: of 31 that went to code,
  one borderline overturn after code began, a decision the close had left
  open to the operator and a run settled, which no further round would
  have caught in the reader's judgment, since the seats' forecasts judge
  the spec as written and do not price an open ask; two cases stayed
  undetermined, a rule left to the first real run and the umbrella case
  below (`docs/decisions/spec-campaign.md` § Stop rule and cap). So
  stopping earlier is not shown to cost; whether stopping later pays is
  still untested.
- Whether a child's change to its umbrella's decision counts against the
  umbrella's stop is unsettled: an umbrella lets its children flip its
  decisions, and the one such case in that read stayed undetermined.

## Follow-up

On a sample of coming campaigns on real code, run one extra fresh-panel
round past a valid stop, about 1.5 to 3 million input-equivalent tokens per
campaign at recorded round costs, and score what it finds against what the
work meets after code. The maintainer chose this over replaying past
campaigns (2026-12-03): "looks too expensive to build and run for a pure test
with no effects, context bleedthrough is likely".
