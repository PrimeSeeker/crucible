# The set census finds a site's owner, not a check that would catch it

## Observation

- The plan phase's pre-pass lists, for each set the plan adds a member
  to, every place that enumerates the set, and raises a place the plan's
  file census leaves out (`skills/redteaming/references/panels.md`, Set
  census). A place whose file an owning task lists is covered.
- On one code project's plan (2026-12-11), the census listed a branch on
  the set's existing member as covered by a task. The terminal pass then
  found that the task's acceptance would pass with that branch left
  unchanged: the new member handled as the old one, an item listed twice.
  The site had an owner and no check.

## Follow-up

Weigh adding to the lens: for each listed place, name the acceptance
line of the owning task that fails if the place is left as it is, and
raise a place with none. One instance.
