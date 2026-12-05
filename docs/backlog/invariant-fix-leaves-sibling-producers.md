# A fix for a finding about an invariant left other producers of the same breach

## Observation

- A fix report answering `fixed` names the sibling instances of the defect
  pattern in the diff the findings are against, or none
  (`skills/subagent-driven-development/implementer-prompt.md`), and the
  scoped re-review judges each fix against its finding, reading the fix
  diff and what its dispatch lists.
- On one code project's branch review (2026-12-05), a second-host seat's
  MAJOR in the first full-scope pass said one kind of output could pass a
  size bound the spec states as absolute ("never exceeds"). Wave 1's
  implementer bounded the two producers the finding named; the re-review
  found it addressed; the second pass, one seat, ended the review.
  - The third pass's second-host seat found two more producers of the same
    breach, at MAJOR, with the cap's three waves spent
    (`fresh-look-change-spends-the-last-wave.md`).
  - The same pass found two leftovers of another wave-1 fix: a later step
    still assumed what the fix had made untrue, and a generated-input test
    still asserted it, so the suite could fail at random.
  - The controller's fix brief for the first finding had left the
    mechanism to the implementer and asked for no sweep. The brief for the
    fourth wave asked for a site-by-site sweep and a test stating the
    invariant over generated input; the pass after it found no breach.
- So a finding that one site breaks an invariant was closed at that site,
  and neither the report's sibling line, which looks in the diff, nor the
  scoped re-review was placed to see the other producers. The same shape,
  for texts, is in `fix-leaves-texts-describing-old-behaviour.md`.

## Follow-up

Weigh whether a finding stated against an invariant (a bound, an ordering,
"every X is Y") owes, in its fix report, a sweep of every producer of the
thing the invariant is about, found by search and listed site by site, and
a test that states the invariant rather than the site. Weigh also who asks
for it: the implementer's template, or the controller's fix brief. Two
instances in one feature.
