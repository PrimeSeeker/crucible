Lane: very-small (operator-confirmed 2026-12-31)

## Intent

A review seat on another host, or a second seat beside the branch reviewer,
can lose its run, part of its inputs or its independence with nothing in
crucible's text to prevent it. Three backlog items recorded one case each;
this closes all three.

- **A refused read ends an Antigravity seat's run.** The seat is to be able
  to read the one file it is refused.
- **A seat with "none" in its report slot takes itself for a standalone
  review** and leaves unread the `sdd/` reports its card names. Whether a
  review is standalone is to be said outright, so that no filling of the
  report slot can switch it on.
- **One seat's findings reach another seat of the same pass** through the
  ledger both may read. They are to stay out of what a seat reads until the
  pass's last seat is done.

Premise, measured on one code project's saved cards, reports and agy runs of
2026-12-21 to 2026-12-31:

- Four agy runs ended with an empty report after a refused tool call. In
  three the refused call was a read of the worktree's own `.git` file; no
  other saved run of the 113 tried that read. Reads under the plugin root and
  in the temporary folder were not refused, so the copies the backlog item
  proposed would prevent nothing, and one of the three seats had them. The
  fourth was a `git` command outside agy's sandbox whose safety check did not
  complete, one of 194 such commands; it is left to the check for an empty
  report.
- In a throwaway linked worktree the read was refused again and ended the run.
  With an allow rule for that one file, given to that run only, two seats read
  it and finished, one of them by a backslash path.
- Of 27 features whose cards for extra seats were found, 13 had a card with
  "none" in the report slot. Fourteen reports of the Codex seat, over 8
  features, say that the standalone rule clashed with the card; by six of them
  the seat left `sdd/` reports unread for it.
- The ledger case is one instance, not looked for further.

Not measured: a seat on another host under the new switch.

No break: a card filled from the old text is not in use past its dispatch.

## Change list

- `skills/requesting-code-review/code-reviewer.source.md`: the Standalone Mode
  section becomes a passage under a new selector, `run = standalone`, and no
  longer reads the report slot. `code-reviewer.md` and
  `agents/branch-reviewer.md` rendered from it.
- `skills/requesting-code-review/code-reviewer.slots.md`: the selector `run`.
- `skills/requesting-code-review/extra-seats.md`: no finding of a pass enters
  the ledger, or another file a seat's card points at, before the pass's last
  seat has returned or been lost.
- `skills/using-crucible/references/claude-code-dispatch.md`: the agy command
  carries the allow rule, with why.
- `tests/prose-budget.txt`: the two skills raised by the counted growth.
- `docs/decisions/branch-review.md` and `docs/decisions/runtime-adapters.md`:
  the positions, their basis and a `## Changes` line each.
- The three backlog items deleted: `other-host-report-slot-read-as-standalone`,
  `antigravity-seat-lost-to-a-refused-read`, `ledger-written-while-a-pass-is-out`.

## Acceptance

- `python -m pytest tests/` passes; any skip is named with its reason.
- `python tools/instrument_agents.py check` passes.
- `python -c "from pathlib import Path; [exec('i = L.index(\'## Standalone Mode\'); assert L[i-1] == \'[[when run = standalone]]\', p') for p in ('skills/requesting-code-review/code-reviewer.md', 'agents/branch-reviewer.md') for L in [Path(p).read_text(encoding='utf-8').splitlines()]]"`
- `python -c "from pathlib import Path; b = Path('docs/backlog'); assert not [n for n in ('other-host-report-slot-read-as-standalone', 'antigravity-seat-lost-to-a-refused-read', 'ledger-written-while-a-pass-is-out') if (b / (n + '.md')).exists()]"`
- One-time: the agy command as the dispatch reference then gives it, run from a
  throwaway linked worktree with a card that has the seat open `.git`, returns
  a whole answer. The decision record states the result.

## Out of scope

- An allow rule for `git` or for any other command.
- The operator's own agy settings.
- Runs lost to the other host's usage quota.
- What the branch reviewer reads of the ledger after the pass.
