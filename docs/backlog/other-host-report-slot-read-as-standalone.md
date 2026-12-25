# An other-host branch-review seat took itself for a standalone review

## Observation

- `skills/using-crucible/references/claude-code-dispatch.md`, Seat on
  another host, has the seat's opening line say that it writes no report
  file, its final message being the report.
- The branch reviewer's card
  (`skills/requesting-code-review/code-reviewer.slots.md`) and
  `skills/requesting-code-review/extra-seats.md` give the report slot a
  path for such a seat too, and "none" in standalone mode only. The
  template (`code-reviewer.md`) reads "none" as standalone mode and then
  bars every `sdd/` path.
- In one code project's branch review (2026-12-25), the controller had
  just written "you write no report file" and filled the slot of both
  other-host seats with "none". The Codex seat obeyed the standalone
  rule: it left unread a task report that its card told it to read, asked
  for evidence that report holds, and named the clash itself. Its read of
  the branch was partial. The Antigravity seat read the report all the
  same.
- The rules do not contradict each other; the controller filled the slot
  wrongly. Nothing beside the opening line's rule says that the slot
  keeps its path, and the seat's report still arrives, so the slip shows
  only to a controller who reads the seat's closing lines.

## Follow-up

Weigh one clause in Seat on another host, where the opening line is
described: the report slot keeps its path, and the controller saves the
file there. The other way is to give standalone mode a selector of its
own, so that it is no longer inferred from the report slot. One instance.
