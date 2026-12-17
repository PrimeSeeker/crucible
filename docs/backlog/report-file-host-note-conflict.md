# Seats still remark on the report file where the host tells subagents to write none

## Observation

- Every seat template carries, by splice, the sentences that where the
  host tells subagents to write no report files the dispatch is the
  exception, and that where the host asks for the full report in the
  reply the seat writes the file first all the same
  (`skills/subagent-driven-development/references/seat-rules.md`
  § Report file; `docs/decisions/instruments.md` § Report files). The
  second sentence was added on 2026-12-07, after one seat dropped its
  file, and this item was then deleted as resolved.
- On one code project's feature (2026-12-13, Claude Code host, about
  forty seats from the spec campaign to the branch review), two seats
  again named the conflict in the line the templates give for what was
  off: a panel seat ("the host's general note 'Do NOT Write report .md
  files' conflicts with the seat template, which I followed by writing
  the file") and an implementer ("one host note told me not to write
  report .md files, which conflicts with the template's required report
  file. The template explicitly overrides that note, so I wrote the
  file").
- In the feature's build and branch review (about twenty seats) no
  report file was missing on return. The controller's notes for the
  campaign half record no dropped file either; that half was not
  re-checked.
- On a second feature of a code project (2026-12-14 to 2026-12-16, Claude
  Code host), a panel seat and a task reviewer named the conflict again
  in the same line ("the host's generic 'do not write report .md files'
  note conflicts with the seat template; I followed the template and
  wrote the file"). No report file was missing on return.
- On a third feature (2026-12-14 to 2026-12-16, same host), two panel seats in consecutive rounds named it again, one in
  these words: "The dispatch's harness note said not to write report .md
  files, while the seat template requires one. I followed the template."
  No report file was missing on return across that feature's campaign,
  build and branch review.

## Follow-up

The sentences now hold the file: no drop is on record since they were
completed. What remains is the remark, which costs a line of each
affected seat's reply and the controller's read of it. Weigh telling
the seat the conflict is known and needs no report, against leaving it:
the line for what was off is also where a new conflict would first
show.
