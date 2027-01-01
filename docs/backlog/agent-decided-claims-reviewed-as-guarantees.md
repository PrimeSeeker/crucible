# Claims an agent decides are reviewed as if code guaranteed them

## Observation

- A spec's binding claims are read as holding on every input. Where a
  feature's deciders are agents (one repairs, others judge the repair), a
  claim such as "no known defect leaves the list" is only as good as an
  agent's answer. Nothing in the spec contract
  (`skills/brainstorming/SKILL.md` § Spec contract) asks which claims code
  guarantees, and to which side the others are to err.
- On one code project's feature of this kind (2026-12-23 to 2026-12-28, 18
  tasks, 269 commits), a fresh look counted 36 review rounds. By its
  reading, what the feature gives had not been in doubt since the third day.
  The later rounds went to making secondary claims exact in every
  combination, and "a review that hunts for a combination will always find
  one more".
- The branch review had graded a sound result held for a person as MAJOR.
  The fix, ruled by the controller, told the judging agents what to leave out
  of account, and by it a real defect could end on no list, the worse error.
  That was found at the spent cap; the fix was then taken out.
- No agent had read the last days' briefs. A trial with real agents had found
  eight things that no review had, by the same look, and in the three days
  after it all four briefs changed and none was run.
- What ended it, on the operator's word: errors ranked by their side (an
  unchecked change let through, a known defect dropped, paid work lost are
  serious; a needless hold is filed), the rule given to every later seat, and
  one capped repeat of the cheapest trial before the last pass. That pass
  staked one MAJOR, a real loss of paid work. Its fix's re-review was clean
  and the branch landed, with no further full pass, on the controller's call.

## Follow-up

Two candidates, each from one feature. A third, that the spec says which
error is the safe one for each claim an agent decides, was dropped:
reviewers graded such a finding rightly without it
(`docs/decisions/the-spec.md` § Promises that cannot both hold).

- Where a spec does rank a feature's errors, review seats grade by it: a
  breach to the safe side is MINOR. For it: in the same test, with a
  ranking written in the spec, MAJOR grades of a lesser breach fell from 5
  of 17 to none over two hosts' seats together, too few on either to tell
  the hosts apart, and a real loss kept its grade. Against it: a severity definition keyed on reach did not move the
  other host's seat when tested (`docs/decisions/branch-review.md` § A
  severity definition, tested and not written), and a ranking the author
  writes can point the wrong way.
- Where a run with real agents is cheap, one follows every few tasks and any
  change to the briefs, before the next review round. Against it: it spends
  outside the session, so each run needs the operator's word.

Related: `passes-past-the-wave-cap-are-unbounded.md` (its stop rule names the
finding that still earns a wave, at the cap; this would name it in the spec),
`review-loop-on-a-measure-of-the-seats-own.md` (ended by ranking the errors
too).
