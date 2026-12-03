# How a tension gets closed

## Observation

- On a proposed fix-list clause asking whether a removing or merging
  resolution exists, the maintainer said (2026-10-29): "Looks weak indeed,
  we'll need to restructure this somehow, probably later"
  (`docs/crucible/2026-10-29-audit-corrections/design.md`).
- Three rules bear on it. A campaign's fix list takes fix-by-deletion as a
  first-class resolution, and its Repeat hits rule turns a second hit on a
  passage into a rewrite or removal of it
  (`skills/redteaming/references/fix-application.md`).
  `crucible:writing-skills`' fix sentence allows restating a rule over its
  whole class, at any hit, for any fix to agent-read text. None reaches a
  branch-review fix wave on anything but agent-read text, nor a correction
  after a campaign's close.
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
- Outside campaigns each fix closes the case in front of it, and the next
  read meets a further one:
  - In the two classes of finding that recurred across branch-review
    passes in that re-audit, each wave's special case met a further case at
    the next read, and the one restructure in either came from a fresh
    look. Implementer-written fix reports named a cause for about 28% of
    their items and sibling instances for about 70%, by keyword, so lower
    bounds; the controller's own fix reports on the very-small lane, 32
    items, named no cause and siblings for 5, though the lane holds them to
    the same contract.
  - In a read of 2026-12-03 over the same project's earlier runs, four of
    the six corrections after a campaign's close that were marked
    borderline patched a rule again, one at its fifth edit, where the close
    had flagged it as patched four times and offered to simplify it; mostly
    a fact of the code or a run, not the spec, set the patch off
    (`docs/decisions/spec-campaign.md` § Stop rule and cap).
  - A very-small lane of 2026-12-03 showed the pattern on one sentence:
    three wordings of when a rule fires, each met a further case at the
    next review; a fresh look then replaced the classification with a fact
    already on disk, which held.
- The review loop delays such a restructure by one full pass: the cleanup
  wave cannot take a regression it introduces, and a change adopted from a
  fresh look opens no wave, so in that lane it waited for a pass to confirm
  a lead.
- The maintainer agreed (2026-12-03) to take the two sides apart, the
  campaign side first and the rest as a feature of its own: "OK".

## Follow-up

- Outside campaigns, a feature of its own: weigh carrying the Repeat hits
  rewrite to branch-review fix waves and to corrections after a campaign's
  close, and letting a restructure adopted from a fresh look land without
  waiting a full pass.
- Inside campaigns, when a read gives a rate for one of them: what, if
  anything, lowers the defects of fixes that add a mechanism. Unmeasured
  candidates are whether adopted seat questions and improvements should
  ride a fix wave, what seats suggest as remedies, and the load under which
  a controller writes a whole fix list, which the wording test's
  one-finding samples did not carry.
