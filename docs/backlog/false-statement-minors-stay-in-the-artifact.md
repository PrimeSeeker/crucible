# A false statement outside binding text stays in the artifact

## Observation

- A fix list takes BLOCKER and MAJOR findings and MINORs against binding
  text (`skills/redteaming/references/fix-application.md`). Any other
  accepted MINOR that names no mechanism and is no design judgment is
  `deferred-minor`, left unfixed in the artifact
  (`skills/redteaming/references/merge-and-finding-hygiene.md`).
- On one code project's feature (2026-12-04), the rule sent plainly false
  statements of fact that way, and the controller applied them as its own
  departure each time:
  - round 0 of the spec campaign: ten corrections to a spec's non-binding
    sections (its premise and the wording of its acceptance);
  - round 1: more of the same kind, not counted;
  - the plan phase: three rows missing from the plan's file census, tests
    that two of its tasks would break.
- The controller's reasons, recorded at the time: each seat of the next
  panel re-finds a sentence left false; the operator's approval reads the
  premise; a census known to be wrong misleads each task's reviewer, and
  three rows cost less to fix than to carry to the branch review.
- A later round's repeat of a `deferred-minor` closes as its duplicate, so
  what the rule costs is the seats' read and the merge, not a second entry.

## Follow-up

Look for the same departure in other features' records. If it recurs,
weigh whether a MINOR whose fix corrects a false statement of fact, as
against a preference of wording, joins the fix list wherever it sits, and
whether a plan's file census and each task's Files count as text a fix
list takes. One feature is no ground for the change.
