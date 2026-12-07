# A change adopted from a fresh look spent the last wave before the last pass

## Observation

- A change a controller adopts from a fresh look opens a branch-review
  wave, counted against the cap of three, and after every wave a
  full-scope pass runs (`skills/requesting-code-review/SKILL.md` § The
  branch-review loop). A BLOCKER or MAJOR that would need a fourth wave is
  a decision ask.
- On one code project's branch review (2026-12-05), one passage had been
  patched in waves 1 and 2, each patch fixing a case the one before broke.
  The fresh look recommended another shape, and the controller adopted it
  as wave 3, the last under the cap, at a point where no BLOCKER or MAJOR
  was open and the matter itself stood at MINOR.
- The full-scope pass after wave 3 then raised a MAJOR on other code
  (`docs/decisions/task-loop.md` § A fix's reach). No wave was left; the
  operator's answer opened a fourth, with its re-review and a fourth pass.
- The fresh look was dispatched late as well: the second patch to the
  passage, a regression of the first, was already the sign the router
  names; the controller waited for the third.

## Follow-up

Weigh whether a fresh-look change adopted while no BLOCKER or MAJOR is open
should count as the cleanup wave where that is unspent, or wait for the
pass that can still raise one, so that the cap's last wave is not spent on
a matter no finding forced. Weigh against it that the adopted change does
change code, and every wave that changes code owes a full-scope pass
anyway. One instance so far.
