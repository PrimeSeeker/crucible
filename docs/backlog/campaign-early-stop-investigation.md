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
  one borderline overturn after code began: a decision the close had left
  open to the operator, which the seats' forecasts, judging the spec as
  written, do not price; a run settled it, and in the reader's judgment a
  further round was unlikely to catch it. Two cases stayed
  undetermined, a rule left to the first real run and the umbrella case
  below (`docs/decisions/spec-campaign.md` § Stop rule and cap). So
  stopping earlier is not shown to cost; whether stopping later pays is
  still untested.
- A read of 2026-12-10 found the first rounds on record run past a called
  stop: in three of that project's campaigns the record states that one
  more round ran, at the operator's request, after the controller had
  judged the campaign stopped. Those rounds merged 3, 1 and 4 major
  findings and 4, 9 and 5 minor ones, by the controllers' grades, and each
  record states that the round's fixes re-shaped no mechanism. In the
  third, three of the four majors came from a seat on another host, by
  its controller's count. None was scored against what the work met after
  code, so the follow-up's question is still open.
- Whether a child's change to its umbrella's decision counts against the
  umbrella's stop is unsettled: an umbrella lets its children flip its
  decisions, and the one such case in the read of 2026-12-03 stayed
  undetermined.

## Follow-up

On a sample of coming campaigns on real code, run one extra fresh-panel
round past a valid stop, about 1.5 to 3 million input-equivalent tokens per
campaign at recorded round costs, and score what it finds against what the
work meets after code. The maintainer chose this over replaying past
campaigns (2026-12-03): "looks too expensive to build and run for a pure test
with no effects, context bleedthrough is likely".
