# Class investigations have no home

## Observation

- An invariant that spans files has no carrier once the spec that stated
  it is frozen, and one never stated has none at all. Debugging now names
  the invariant a defect breaks and checks its other touch sites, and the
  reviewing seats check a new use of an existing operation against what
  it requires (`docs/decisions/upstream-skills-kept-close.md`,
  `docs/decisions/evidence-and-findings.md`); both start from one defect
  or one change.
- Investigations of the class's shape (sweeps for every breach of one
  invariant, such as an audit of implicit state machines or of one
  lifecycle) have run on one code project several times, each improvised:
  no skill owns them. The maintainer's view (2026-12-06): "investigations
  of this shape don't have a natural home, and always-wide is probably too
  sharp a personal preference to deploy as an opinionated rule". The
  project took an always-wide generalization rule into its own
  instruction file instead.

## Follow-up

Weigh a home for a sweep of one invariant's breaches (a skill, a
reference, or a section of an existing one). One project's few
improvised sweeps are thin ground; recheck once more have run.
