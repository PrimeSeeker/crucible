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
  four of five samples with the rule left open a sibling site that all
  five without it had fixed
  (`docs/decisions/fix-verification-and-merge.md` § Repeat hits).
- Special cases gather on a few mechanisms, across phases. Of the 461 items
  that 20 features of one code project held beyond their intent
  (`docs/decisions/branch-review.md` § What the extra seats leave in the
  built work), two agents, each coding half from the items' text alone,
  coded 200 as special cases; a second reading of 120 of the items agreed
  on 108. The controller of the tests below then grouped the 200 by hand:
  140 sat on 29 mechanisms holding three or more each, and in 28 of the 29
  they had entered in more than one phase, by a keyword search of the
  items' traces.
- Few of them are recorded as answering a situation seen to occur. By the
  same coding, 18 of the 200 were for a situation the item's text says or
  shows occurs, 142 for one that can arise though the text does not say it
  has, and 40 for one that nothing produces, or that only a defect, a hand
  edit or damaged data does. Where the second reading also coded an item a
  special case, 49 items, it gave the same answer for 44. The coders had
  the items' text alone, and nobody asked its writers whether the
  situation occurs.
- Whether they repeat from one feature to the next, so that a rule for the
  whole project could reach them, is not settled. Two fresh readers
  grouped the 200 by the one rule that would decide them: for one, 60
  cases fell in groups spanning three or more features, for the other 7,
  and 28 and 3 of those came after the second feature to meet the group,
  the most such a rule made then could have spared.
- Files that earlier branch reviews had found much in were not shown to
  draw more findings a changed line afterwards (2027-01-01, the project's
  28 features with archived reviews, ten days). Among files older than the
  feature, in the later 14: 10.8 citations per 1,000 changed lines where no
  earlier review had cited the file, 10.9 with one to four earlier
  citations, 7.2 with five or more. Two figures lean the other way: within
  a feature the files with earlier citations had the higher rate in 7 of
  9, and the share of files cited at all rose with earlier citations, 36,
  42 and 54%. A file is not a mechanism, piles older than the ten days are
  unseen, and one finding named by three seats counts three times. Nor can
  a rate per changed line show a change that costs more: the cost enlarges
  its divisor.
- Redesigning a mechanism once its cases gather was tested on that project
  and not written: six tests, each missing the bar set before it ran, and
  a run of the project's own tests
  (`docs/decisions/fix-verification-and-merge.md` § Redesigning where
  special cases gather). The redesigns ended with fewer rules on most
  mechanisms, and no gain that should follow from that was shown. Against
  a fix given the same check they handled as large a share of the later
  reviews' findings in one test and a larger one in another, by less than
  the bar; a later change was no cheaper on them; and most lost a
  protection the old code gave. None of the tests made the cost of
  gathered cases itself visible: given a later finding, an implementer
  fixed it rightly in minutes on each of the four versions tried.
- A fix's search for the same flaw through a whole mechanism, wider than
  the sibling instances a fix report owes today, was then tested by
  itself on four findings, each fixed from two starting points (the same
  section). Fixes told to fix the flaw wherever it sits added 45
  conditions by the scorers' count, against 15 for fixes told to change
  only what the finding needs, nearly all of the difference on one of the
  two mechanisms, and broke about as much, 4 minor losses against 3. The
  26 further places they changed for the flaw were flaws by the scorers'
  reading, and almost none was something the project's later reviews had
  raised; they changed 23 more that were no flaw, mostly text and
  supporting code. Fixes told to search and only list the places listed
  at least as many flaws and added 16 conditions.

## Follow-up

- In branch-review fix waves, when a test reproduces a failure or a read
  gives a rate: what lowers the recurrence. One unmeasured candidate is who
  writes the fix. On the very-small lane the controller fixes inline,
  mid-run, and the recurring class the test rebuilt was fixed that way; the
  test's fresh implementers, given the same findings, avoided both of its
  failures. Whether a lane's fix waves, or only its repeat findings, should
  go to a fresh implementer is untested.
- What the cases that gather cost. No test or count here showed it, and a
  remedy cannot be shown to work against a cost no measurement makes
  visible. A change in a project's own history that went badly because of
  gathered cases would be a better case to rebuild than mechanisms picked
  for their later findings. Redesigning where cases gather waits for that,
  by the judgment of the agent that ran the tests, which the maintainer has
  not ruled on. One candidate was rebuilt (2027-01-01) and was not shown to
  be such a case: a feature whose two shapes each drew MAJOR findings in a spec
  campaign, on a mechanism of about 15,000 lines and 200 commits, and which
  its controller then took out of that spec. Three implementers given its
  outcomes each built it on the mechanism as it stood in 33 to 36 minutes,
  adding 644 to 764 lines and, by the scorers' count, 43 to 67 conditions,
  with no new failing test of the mechanism's. Two scorers reading the code
  found one of round 1's eight MAJOR-or-above flaws at MAJOR in each
  of two builds and none in the third. Nothing was run on real input. A
  small model the original run's controller ran against the mechanism's
  code, the night of the campaign, had pointed the same way: several of
  the campaign's flaws came from one device of the two shapes, and some
  stood. It was one run, and no review checked its results.
- Whether a case should be added for a situation nothing produces. One
  in five of the coded special cases was for one by its own text, and on
  one mechanism of the search test every fix, narrow or wide, added cases
  for stored data that only damage leaves, the wide ones six times as
  many. Unmeasured: what is lost when a finding of that kind is filed and
  not fixed, and whether places a search finds are better listed for one
  ruling (a change each, one rule for all, or none) than changed as they
  are found. A list costs someone a ruling on every place.
- Inside campaigns, when a read gives a rate for one of them: what, if
  anything, lowers the defects of fixes that add a mechanism. Unmeasured
  candidates are whether adopted seat questions and improvements should
  ride a fix wave, what seats suggest as remedies, and the load under which
  a controller writes a whole fix list, which the wording test's
  one-finding samples did not carry.
