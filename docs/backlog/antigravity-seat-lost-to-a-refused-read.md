# A headless Antigravity seat refused one tool call returns no report at all

## Observation

- A seat on the Antigravity CLI is told to read its template by the
  absolute path under the plugin root, which lies outside the worktree it
  runs from (`skills/using-crucible/references/claude-code-dispatch.md`,
  Seat on another host). The template names further files there.
- That file tells the controller how to notice a refused tool call: the
  exit code does not show it, stderr does. It does not say that a refusal
  can end the whole run, nor how to avoid one.
- In one code project's branch review (2026-12-24, Windows), the seat
  ran in three passes with the same kind of card. Two returned whole
  reports. The third returned an empty one with exit 0, and stderr said
  that a tool needed the `read_file` permission, which headless mode
  cannot prompt for, so it was denied and no output was produced. It named
  no path. The session had not been saved, so it could not be resumed.
- Started again with the template and the files it points to copied into
  the feature workspace, and a card saying so, the seat returned a whole
  report. That the refused read was one outside the worktree is inferred
  from this, not shown.
- In another feature's branch review (2026-12-27, Windows), a
  seat ended the same way, exit 0 and an empty report, over the `command`
  permission. The message named no command. The same kind of card had
  given a whole report two passes earlier. For the next pass the
  controller put the range's diff in the workspace as a file and had the
  card name the few git commands to use; the seat's usage quota ran out
  before it could show whether that helps (exit 3, empty report).

## Follow-up

Weigh having the dispatch reference put what the seat must read inside
the worktree: a copy of the template and of the files it names, in the
workspace's `scratch/`, with the card naming the copies. It costs a few
copies per dispatch, which must be of the version the controller runs.
The other way, an allow rule for the plugin root in the operator's own
Antigravity settings, is theirs to make. First find what decides whether
such a read is refused, since two of three runs were not. For commands
the like would be the diff handed over as a file and the allowed commands
named in the card. Two instances, one of a read and one of a command.
