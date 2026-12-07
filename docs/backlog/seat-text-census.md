# What the seat text census left open

## Observation

- The census of 2026-12-07 (`docs/decisions/instruments.md` § How often seat text is used) counted, by script, the reads a seat's template leaves to it. Implementers whose report shows a failing run opened `skills/subagent-driven-development/writing-good-tests.md` in 165 of 350 dispatches; those whose report names agent-read text opened `skills/writing-skills/SKILL.md` in 86 of 213; 5 of 404 opened `skills/systematic-debugging/SKILL.md` or called a skill; branch reviewers on the very-small lane opened the review-terms section their lane passage points to in 118 of 173. Whether a seat that skipped a read needed the file is not known.
- No implementer of 404 filled a premise-findings heading. The section is 141 rendered words in the implementer's template; 47 of those reports use the word "premise" somewhere, and none was read.
- Seats' output is large where their templates expect little: 323 of 404 implementers raised a concern and 346 a question, and 304 of 305 redteam seats raised a question. A reviewer rules on each concern and the controller routes each question; what that costs was not measured.
- The counts come from one script over transcripts, 87% of the seats on one code project, with no report read to check a match.

## Follow-up

- Read a sample of the skipped reads. Where the seat needed the file, the rule moves into its template or its report gains an item that shows the read; where it did not, the pointer goes.
- Rule on the implementer's premise-findings section: kept as it is, or cut to a line, as the task reviewer's template has it.
- Measure what seats' concerns and questions cost the controller and the reviewers before acting on their volume.
