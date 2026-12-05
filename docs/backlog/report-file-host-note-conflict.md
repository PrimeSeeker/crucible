# Seats still drop or question the report file where the host tells subagents to write none

## Observation

- Every seat template carries, by splice, the sentence that where the host
  tells subagents to write no report files the dispatch is the exception,
  the file being the deliverable
  (`skills/subagent-driven-development/references/seat-rules.md` § Report
  file).
- On one code project's feature (2026-12-04 and 05, Claude Code host), the
  host's note to subagents against writing report files met that sentence
  in every seat. Of the feature's several dozen seats, by the controller's
  notes:
  - two remarked on the conflict in the line the templates give for what
    was off, and wrote the file;
  - one wrote no file and returned the whole report in its reply. It said
    it had read a conflict between the template's short-status reply and
    the host's hand-back instruction, which asked for the full report in
    the message, and resolved it by dropping the file;
  - one other seat's file was also missing on its return, the reason not
    noted. Both wrote the file when resumed once.
- So the sentence works for most seats and not all, and the seat that
  explained itself did not trip on "write no report files": it tripped on
  the reply. The host's hand-back asks for the full report as the message;
  the template asks for a short verdict and a path.

## Follow-up

Weigh a second sentence beside the first: where the host asks for the
full report in the reply, the reply is still the verdict and the path,
after the file is written. Weigh also the order in the template, the file
before the reply, stated as steps. The controller's check that the file
exists, with one resume, caught both cases.
