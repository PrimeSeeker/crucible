# How a tension gets closed

## Observation

- On a proposed fix-list clause asking whether a removing or merging
  resolution exists, the maintainer said (2026-10-29): "Looks weak indeed,
  we'll need to restructure this somehow, probably later"
  (`docs/crucible/2026-10-29-audit-corrections/design.md`).
- Three rules bear on it. A campaign's fix list takes fix-by-deletion as a
  first-class resolution, and its Repeat hits rule turns a second hit on a
  passage into a rewrite or removal of it
  (`skills/redteaming/references/fix-application.md`); a scoped amendment
  after the campaign's close follows the same rule
  (`skills/redteaming/references/flip-paths.md`).
  `crucible:writing-skills`' fix sentence allows restating a rule over its
  whole class, at any hit, for any fix to agent-read text. None reaches a
  branch-review fix wave on anything but agent-read text.
- Fixes mostly add. In the re-audit of 2026-11-23, over one code project's
  runs, a sample of 69 items from 37 spec-round fix lists held 32 that
  added a distinction, condition or special case, 12 rewrites, 5 deletions
  or merges and 20 others, mostly bookkeeping; a sample of 75 finding fixes
  from 20 branch-review fix files held 29 that added a condition, special
  case or guard, 5 restructures, 4 deletions and 37 other corrections. The
  classification is one reader's.
- Inside campaigns a fix that adds a distinction to a rule is not shown to
  be what costs. A read of 2026-12-03 traced the later-round findings a fix
  wave had introduced to the fixes behind them: a patch seldom left the next
  case uncovered, and the fixes that most often drew a later BLOCKER or
  MAJOR were those adding a mechanism. A bound on what a fix adds, written
  where the controller authors the fix, was then tested and not written: on
  two of three cases today's reference did not reproduce the additions it
  was to prevent, and on the third the bound changed nothing
  (`docs/decisions/fix-verification-and-merge.md` § What a fix adds).
- In branch-review fix waves each fix closes the case in front of it, and
  the next read meets a further one:
  - In the two classes of finding that recurred across branch-review
    passes in that re-audit, each wave's special case met a further case at
    the next read, and the one restructure in either came from a fresh
    look. Implementer-written fix reports named a cause for about 28% of
    their items and sibling instances for about 70%, by keyword, so lower
    bounds; the controller's own fix reports on the very-small lane, 32
    items, named no cause and siblings for 5, though the lane holds them to
    the same contract.
  - A very-small lane of 2026-12-03 showed the pattern on one sentence:
    three wordings of when a rule fires, each met a further case at the
    next review; a fresh look then replaced the classification with a fact
    already on disk. That shape stood, and two further waves corrected its
    reach.
- A rule against it there was tested and not written (2026-12-03). The
  Repeat hits rewrite, carried to a wave's findings list by a repeat mark,
  ran against today's fix dispatch on two cases rebuilt from one of those
  recurring classes, whose real fixes the lane's controller had written. A
  fresh implementer on today's dispatch reproduced neither failure, in ten
  samples of ten, and the rule moved no fix toward a rewrite; on one case
  three of five samples with the rule left open a sibling site that all
  five without it had fixed
  (`docs/decisions/fix-verification-and-merge.md` § Repeat hits).

## Follow-up

- In branch-review fix waves, when a test reproduces a failure or a read
  gives a rate: what lowers the recurrence. One unmeasured candidate is who
  writes the fix. On the very-small lane the controller fixes inline,
  mid-run, and the recurring class the test rebuilt was fixed that way; the
  test's fresh implementers, given the same findings, avoided both of its
  failures. Whether a lane's fix waves, or only its repeat findings, should
  go to a fresh implementer is untested.
- Inside campaigns, when a read gives a rate for one of them: what, if
  anything, lowers the defects of fixes that add a mechanism. Unmeasured
  candidates are whether adopted seat questions and improvements should
  ride a fix wave, what seats suggest as remedies, and the load under which
  a controller writes a whole fix list, which the wording test's
  one-finding samples did not carry.
