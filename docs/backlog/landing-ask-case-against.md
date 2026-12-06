# A landing ask's "case against" is manufactured

## Observation

- The router's decision-ask rule (`skills/using-crucible/SKILL.md`
  § Decision asks) asks every decision ask for the controller's
  recommendation and the strongest case against it. A landing ask is one:
  `crucible:subagent-driven-development` § Finish has the close readout end
  on a recommendation among `crucible:finishing-a-development-branch`'s
  options.
- At a landing ask the branch review has ended clean and the gates are
  green, so the recommendation is to land and nothing ordinary argues
  against it. The case against then has to be made up. On a very-small
  lane's close readout (2026-12-06) it was that other sessions would have
  to rebase over the landed work: true of any landing, and no reason to
  hold this one.
- The maintainer's ruling (2026-12-06): '"the case against" request is
  unnaturally-shaped for landing and thus shouldn't be there unless
  something weird happens'.
- The read of 2026-11-30 (`docs/decisions/operator-steering.md` § The case
  against a recommendation) already counted 13 landings among the 47 asks
  that came without a case against: controllers were leaving it out, and
  the rule as written made each of those a slip.

## Follow-up

Exempt the landing ask from the case-against clause unless something
unusual stands against landing: a red or skipped gate, a base that moved
under the branch, a dismissed BLOCKER or MAJOR, an `unstated break`
accepted, a conflict resolved by hand since the last full-scope pass,
another session's landing or run it would disturb. Where one does, the ask
names it as the case against. Record the change in
`docs/decisions/operator-steering.md` with a `## Changes` line.
