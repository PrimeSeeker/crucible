# A cross-file invariant dies with the spec that stated it, and class investigations have no home

## Observation

- A spec's Constraints & invariants section binds the feature that wrote it,
  and the spec is frozen once the feature ships. Later features never read
  it. An invariant that spans files, so that a later change to one of them
  can break it, has no carrier after that: a code comment lives in one file,
  and nothing asks for a test that states it
  (`crucible:writing-plans` § Acceptance maps to checks maps the
  feature's own acceptance, not its invariants).
- On one code project (traced 2026-12-06), an agent tool's `replace` was a
  full overwrite from the day it was built, while the agent using it was
  shown a lossy projection of the record, rendered for another consumer.
  The invariant "a full-overwrite writer sees the whole record" was never
  written down.
  - Over about nine months, later features added fields to the record or
    instructions that leaned on `replace`. Each checked its own write path,
    not what the writer sees.
  - Three fixes patched one field at a time (a prompt warning, then two
    field-specific inherits). Each made the next look normal.
  - The defect, once filed, was triaged by its observed damage (two records
    on one run) as minor, and bundled with an unrelated nit.
  - Two features later told the agent to refine, through `replace`, text it
    could not see. An audit reproduced the defect and appended to the item;
    nothing re-rated it.
  - The project's backlog held at least one sibling of the same class: an
    agent told to reopen items it is never shown.
- `systematic-debugging`'s root-cause phase stops at the defect's cause; it
  does not ask which invariant the defect breaks, or where else that
  invariant is touched.
- Investigations of the class's shape (sweeps for every breach of one
  invariant, such as an audit of implicit state machines or of one
  lifecycle) have run on that project several times, each improvised: no
  skill owns them. The maintainer's view (2026-12-06): "investigations of
  this shape don't have a natural home, and always-wide is probably too
  sharp a personal preference to deploy as an opinionated rule". The
  project took an always-wide generalization rule into its own instruction
  file instead.
- The review-time cousin, a fix closing the site a finding named and not
  the invariant, is answered by a fix report's reach, which the scoped
  re-review re-checks (`docs/decisions/task-loop.md` § A fix's reach).

## Follow-up

Weigh three changes, each separately:

1. **Specs and plans:** an invariant in a spec's Constraints & invariants
   that spans files maps, through the plan, to a standing test whose
   docstring states it, so the invariant outlives the frozen spec.
2. **Debugging:** the root-cause phase names the invariant the defect
   breaks and checks its other touch sites in proportion to its reach; not
   always wide.
3. **Class investigations:** a home for a sweep of one invariant's breaches
   (a skill, a reference, or a section of an existing one). One project's
   few improvised sweeps are thin ground; recheck once more have run.
