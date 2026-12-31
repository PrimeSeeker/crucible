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
  built work), one reader coded 200 as special cases. 140 of them sat on 29
  mechanisms holding three or more each, and in 28 of the 29 they had
  entered in more than one phase.
- They mostly do not repeat from one feature to the next, so a rule for the
  whole project would not reach many. Two fresh readers grouped the 200 by
  the one rule that would decide them: 60 and 7 cases fell in groups
  spanning three or more features, and 28 and 3 of those came after the
  second feature to meet the group, the most such a rule made then could
  have spared.
- Files that earlier branch reviews had found much in drew no more
  findings a changed line afterwards (2027-01-01, the project's 28 features
  with archived reviews, ten days). Among files older than the feature, in
  the later 14: 10.8 citations per 1,000 changed lines where no earlier
  review had cited the file, 10.9 with one to four earlier citations, 7.2
  with five or more; within a feature the files with earlier citations had
  the higher rate in 7 of 9. A file is not a mechanism, piles older than
  the ten days are unseen, and one finding named by three seats counts
  three times. Nor can a rate per changed line show a change that costs
  more: the cost enlarges its divisor.
- Redesigning a mechanism once its cases gather was tested on that
  project's code as it stood at that point, and scored on what its later
  reviews had really found (2026-12-31). No rule was written: each test
  missed the bar set before it ran.
  - One redesign, three mechanisms: six redesigns handled 10 of 32 later
    findings, three ordinary fixes 1 of 16. The lead was clear on one
    mechanism only. The redesigners stated a general rule and then changed
    the places the known findings pointed at.
  - A redesign that checked every place against its rule and restated the
    rule, up to three rounds, on three other mechanisms: 24 of 34, against
    10 of 17 for ordinary fixes given the same check. The first round alone
    reached 22. So most of the gain over the first test came with the
    check, not with the redesign or its repetition, though the mechanisms
    differ between the two tests.
  - A fresh checker given the purpose and the code, on the six redesigns of
    the second test: 4 of the 10 later findings they still missed, among 65
    findings whose truth was not checked, in 4 to 10 minutes each.
  - Special cases did fall. The second test's redesigns left 20 to 39%
    fewer on two mechanisms, where the ordinary fixes added to them; on the
    third every arm added.
  - Redesigns lose protections: three of the twelve dropped one their
    author did not report. Of the second test's two, the ordinary fixes
    lost the milder one as well, and the fresh checkers found the worse one
    only.
  - Fewer rules as the redesign's goal, a fifth at the least, on three
    further mechanisms, two redesigns and one ordinary fix each. A fresh
    reader compared each redesign with the old code for lost protections,
    and its author repaired once. By a blind scorer's count the redesigns
    ended 21, 14 and 3% below the start, and the ordinary fixes 15 to 17%
    above it. Both handled the same share of the later findings, 20 of 48
    and 10 of 24. Five of the six redesigns still lacked a protection the
    old code gave, all but one of these losses minor; so did two of the
    three ordinary fixes, one minor loss each.
  - The goal and the repair each did harm there. One author, by its own
    account, removed four guards only to reach the number, and the fresh
    reader found one of the removals a serious loss. The one serious loss
    left at the end came in with a repair, which nobody read afterwards.
  - The project's own tests pinned none of those losses. Run afterwards on
    that test's nine versions, some 2,400, 7,900 and 17,100 tests touching
    the three mechanisms, 451 of the last skipped on the host, newly failed
    12 times in all: six checks of code layout or lint, three for an option
    a redesign had removed, and three of behaviour that no reader had
    reported, their causes not traced. None matched the serious loss; one
    of the three is not ruled out as a minor loss a reader found. So the
    redesigns kept what tests held and lost what none did, and the readers
    missed what the three show.
  - A mechanism's rules written as tests over generated situations, by two
    authors on each of two of those mechanisms, changing no code
    (2027-01-01): missed. Run on the code as it stood, they showed 3 and 3
    of the 8 later findings on one mechanism and 1 and 0 on the other,
    where the fixes had handled 3. On the six final versions they newly
    failed once, and on none of the nine known losses. Of 31 causes of
    failure a scorer ruled 2 false alarms, and found 14 distinct flaws
    outside the later findings, two of them the finding the authors were
    given, their truth by reading only. Several tests made a later
    finding's situation and passed: the rule they asserted was weaker than
    what the review asked. A test that fails on the code as it stands
    cannot show a later loss in the same place.
  - The cost of a later change once its finding is known, on two of those
    mechanisms (2027-01-01): missed. Eight implementers each fixed one
    later finding that every version had missed, on a redesign or on the
    ordinary fix, saying first which places they expected to change; one
    pair, on a finding where both starting points held the same code,
    showed how far two implementers differ. By a blind scorer's reading
    all eight handled their finding, and none newly failed a project test.
    The change needed was one place in seven and two in the eighth, each
    named beforehand. On the three findings where the code differed, the
    redesigns' implementers changed 7, 14 and 17 functions against 4, 9
    and 6; the same-code pair differed 5 against 2, so this shows no gain
    rather than a loss. The scorer found four minor losses, three on a
    redesign, every one in a place changed beyond the one needed, where
    the implementer followed the same flaw elsewhere. Nothing here was
    hard to change on either starting point: what differed was how wide
    a fix went, not whether it was right.
  - Limits: one project, rulings by reading and not by running, few runs a
    mechanism, and mechanisms picked because their later findings were
    known. Rule counts compare only within one reader: five readers counted
    113 to 230 rules in the same code.

## Follow-up

- In branch-review fix waves, when a test reproduces a failure or a read
  gives a rate: what lowers the recurrence. One unmeasured candidate is who
  writes the fix. On the very-small lane the controller fixes inline,
  mid-run, and the recurring class the test rebuilt was fixed that way; the
  test's fresh implementers, given the same findings, avoided both of its
  failures. Whether a lane's fix waves, or only its repeat findings, should
  go to a fresh implementer is untested.
- Ordinary fixes went on adding rules in these tests, and nothing tested
  lowers that at a price worth paying. Redesigning where special cases
  gather needs new evidence before it is tried again; a rule count as its
  goal, and a longer run of checks and restatements, have been tried.
  So have a mechanism's rule written as tests over generated situations,
  and the cost of a known later change on a redesign. Unmeasured: what a
  fix's search for the same flaw elsewhere prevents against what it adds
  and breaks; in that last test every loss found sat there.
- Inside campaigns, when a read gives a rate for one of them: what, if
  anything, lowers the defects of fixes that add a mechanism. Unmeasured
  candidates are whether adopted seat questions and improvements should
  ride a fix wave, what seats suggest as remedies, and the load under which
  a controller writes a whole fix list, which the wording test's
  one-finding samples did not carry.
