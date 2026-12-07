# What the seat text census left open

## Observation

- The census of 2026-12-07 counted, by script, how often each event-keyed section of the seat templates shows in a seat's output, and the reads a template leaves to its seat (`docs/decisions/instruments.md` § How often seat text is used). A blind read of 2026-12-08 settled none of four such reads (same section):
  - the implementer's `skills/subagent-driven-development/writing-good-tests.md`: skippers breached its rules more often than readers, on samples too small to show it;
  - the implementer's `skills/writing-skills/SKILL.md`: the sampled edits were too small to breach it, and on crucible's own repository no task implementer skipped it;
  - the implementer's `skills/systematic-debugging/SKILL.md`: the sample was picked by words in the reports, which select the behaviour judged;
  - the very-small-lane branch reviewer's review-terms section: no case it serves arose.
- No implementer of 404 raised a premise finding. The maintainer kept the implementer's § Premise findings as it is, to be rechecked at a later re-audit (2026-12-08).
- Seats' output is large where their templates expect little: 323 of 404 implementers raised a concern and 346 a question, and 304 of 305 redteam seats raised a question. A reviewer rules on each concern and the controller routes each question; what that costs was not measured.
- The census's counts come from one script over transcripts, 87% of the seats on one code project; no read has checked its matches for concerns and questions.

## Follow-up

- At a later re-audit, recount implementers' premise findings and the cases where one was due; then keep the section or cut it.
- Settle a pointer only on a population that gives its rule chances to be broken, drawn from events: for writing-good-tests, larger samples of test-writing seats; for writing-skills, edits large enough to breach it, drawn where some seats skip it; for systematic-debugging, seats whose test runs failed after a pass; for review-terms, lane runs where an overturn was due. Where the seat needed the file, the rule moves into its template or its report gains an item that shows the read; where it did not, the pointer goes.
- Measure what seats' concerns and questions cost the controller and the reviewers before acting on their volume.
