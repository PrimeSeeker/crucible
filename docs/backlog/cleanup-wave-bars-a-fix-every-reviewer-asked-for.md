# The cleanup wave's rule kept out a fix every reviewer ruled FIX-IN-WAVE

## Observation

- The seat rules say nothing the work ships carries build history, spec
  section numbers and decision ids among it
  (`skills/subagent-driven-development/references/seat-rules.md`). The
  branch reviewer triages each deferred item, FIX-IN-WAVE among its
  rulings (`skills/requesting-code-review/code-reviewer.md`).
- The cleanup wave "takes no minor, lead or improvement, a trivial or
  FIX-IN-WAVE one included, whose fix only rewords or reformats one of
  the project's own working documents (decision records, backlog items,
  specs, plans, comments) and leaves what it states unchanged"
  (`skills/requesting-code-review/SKILL.md` § The branch-review loop).
- On one code project's branch review (2026-12-13, two full-scope
  passes, the first with an extra seat on another host) two deferred
  minors named spec acceptance ids in shipped tests: section headers in
  one test file, docstrings in another. Both seats of the first pass
  ruled them FIX-IN-WAVE. The review had no BLOCKER or MAJOR, so its one
  wave was the cleanup wave, and the controller read the two fixes as
  rewording comments and kept them out. The second pass raised them
  again as a MINOR and ruled them FIX-IN-WAVE again, with no wave left
  to take them.
- They went to the close readout as open items, for a fix of about a
  dozen comment lines.

## Follow-up

Say which rule governs. Either a test's docstring or header is not one
of "the project's own working documents", or removing build history is
not a rewording that "leaves what it states unchanged", or the cleanup
wave's bar excepts what a reviewer ruled FIX-IN-WAVE in shipped code and
tests. The controller's reading may have been stricter than the rule
meant; the text allows it.
