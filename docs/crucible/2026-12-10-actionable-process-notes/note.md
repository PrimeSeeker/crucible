# Process notes hold only what someone could change

Lane: very-small (operator-confirmed 2026-12-10)

## Intent

Process notes exist so that an operator learns what is off in the process
without asking. About half of what controllers wrote was their own slips, and
a report of those gives its reader nothing to act on: no instruction makes an
agent stop slipping, and a log of failures is tiring to read. The maintainer,
having read the notes of past features, found no line between the notes
worth reporting and the rest. This change draws the line where a note is
written, not where it is reported.

After it:

- A controller notes what is off in the process only where someone could
  change it: the operator in their instructions or project, crucible's
  maintainers, or the host's makers. The note says where the change would
  go. The kinds: a rule missing or at odds, a tool or host not behaving as
  told, a defect that passed the checks meant to catch it, and a hunch
  about one of these, named as a hunch. A step's cost is no kind of its
  own.
- A controller's own slip is a note only as the thing that would have
  caught it and others of its kind without relying on anyone's care: a
  check that runs, an input a seat was not given, two texts at odds. An
  instruction to take more care is not such a thing, and neither is a check
  for the one case. A slip a seat reports of itself takes the same test.
- A seat's remark on its instructions or tools still goes in, once where
  several seats say the same.
- The agent's own preferences, and remarks on the operator's steering, are
  notes only where the operator's instructions invite them, as before.
- When the work ends the operator is given every note, each in a line,
  like ones merged. For the notes crucible caused, the controller offers a
  draft issue for crucible's maintainers that leaves out the project's
  name, paths and content, and sends nothing without the operator's word.
  With no notes, a feature's close readout says so and other work says
  nothing, as before. The operator's instructions can still ask for none.
- A note made after Finish's last reread, while finishing runs, is held
  for the controller's final reply, where before it went to the
  workspace's file and was removed with the worktree (added on the
  operator's decision of 2026-12-11).
- Nothing offers "the rest" of the notes or a separate full list, and no
  shipped text describes either.

Premise, measured on 2026-12-10: two fresh agents on different models each
applied a draft of the test to the notes kept on past features, 254 notes
that both took as real. They agreed on keeping or dropping 236 (93%): 95
kept by both, 141 dropped by both, 18 split, 17 of those on rows one of
them had marked unsure. Half the splits were over a step's cost, which is
why cost is no kind of its own. Of the 12 findings an earlier reader had
picked from the same notes as the ones a maintainer would most want, 10
were kept, among them some no close had reported; one, a slip recurring
across five features, was dropped by both; one was not found in the
extract. Limits: both agents were models of one family, and judging a
written note is easier than judging in the middle of a slip.

Break, permanent: an operator whose instructions ask for the full list of
notes every time gets the same lines as any other operator, and a note the
test leaves out is never written, so it cannot be asked for later.

## Change list

- `skills/using-crucible/SKILL.md`, the Process notes paragraph: rewritten
  to the Intent above. A draft that states it all came to 228 words and
  1,300 characters, a little over both budgets below; the final text is
  the implementer's.
- `skills/using-crucible/references/process-notes.md`: deleted. Its rule on
  preferences and steering and its issue offer move into the paragraph; its
  first bullet is replaced by "where the change would go".
- `skills/subagent-driven-development/references/finish.md`, step 2's item
  on `process-notes.md` and step 6: reworded to match (no "one line", no
  "where one deserves it").
- `README.md`, the Process notes paragraph: rewritten to match.
- `docs/decisions/operator-steering.md`: the Process notes position, its
  Why (the measurement above, and that the positions of 2026-11-23 on broad
  collection and on leaving the unfixable in are withdrawn), the
  alternatives that name the full list, the sentence on what an
  operator's instruction files can ask for, and a `## Changes` line.
- `docs/backlog/process-notes-unused-parts.md`: deleted, as resolved. Its
  second observation (an offer lapsing when finishing removes the
  workspace) loses its subject with the offer: a note made after Finish's
  reread is held in mind and given when the work ends, as the rule already
  says.
- `docs/backlog/premise-measured-at-one-seam.md`: its follow-up waits for
  "a read of process notes that finds the pattern again"; the pattern is a
  slip, which notes no longer hold, so the follow-up keeps only the
  trigger that can still occur.
- `tests/prose-budget.txt`: `using-crucible` lowered to the new count.

Budgets that bound the wording: the skills' total stands one word under
`TOTAL_CAP`, so the paragraph may take at most the 73 words the deleted
reference frees plus that one; the SessionStart envelope on the Codex host
has about 420 characters of headroom. If the text cannot fit both, stop and
report: only the operator moves the cap.

## Acceptance

- `python -m pytest tests/` passes, with no skip beyond those the baseline
  run shows.
- `git diff master -- tests/test_prose_budget.py` prints nothing: the cap
  is not moved.
- `skills/using-crucible/references/process-notes.md` does not exist.
- `docs/backlog/process-notes-unused-parts.md` does not exist.
- The `using-crucible` line in `tests/prose-budget.txt` is at or below
  2459.

## Out of scope

- The seats' sentence on what was off in their instructions or tools
  (`seat-rules.md` § Report file) and the generated templates: unchanged.
- A store for notes beyond the workspace, and any rule about a host's
  memory: what a controller knows of earlier features stays its own
  memory.
- Where notes are kept and the reread before a workspace is deleted,
  apart from the note held after Finish's last reread (Intent); and the
  statement at a feature's close that there are none.
- Any version change, trial or install update.
