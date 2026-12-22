Lane: very-small (operator-confirmed 2026-12-22)

## Intent

Compacting a text rests on a blind check: an agent that has not seen the
original reads the rewrite against an inventory of its rules
(`skills/writing-skills/compacting.md`). Two gaps let that check report a
loss-free rewrite it did not establish (GitHub issues #2 and #3):

- **The checker may hold the text it must not see.** Where the host loads
  the text by itself, as it does an instruction file, telling an agent not
  to open it blinds nobody. The checker, and a writer who works from the
  inventory alone, are to run where no copy reaches them.
- **The inventory may miss what the branch already dropped.** Taken just
  before the compaction, it does not hold a rule an earlier commit of the
  same branch lost by accident, so the check cannot miss it. The inventory
  is to cover the whole branch, deliberate changes marked as such.

Premise, measured on Claude Code 2.1.354 and 2.1.355 from subagent
transcripts of two projects, 14 days to 2026-12-22:

- Every subagent of another type than `Explore` whose start-up record was
  read held the project's instruction file from its start, the main
  checkout's copy or the branch's, before it opened anything.
- `Explore` agents started with none, 55 of 55. The 4 that opened a file in
  a worktree gained that worktree's copy then, so the agent type alone does
  not blind a checker whose inputs sit in a checkout.
- The second gap is recorded once, in issue #3: a branch review found a
  dropped condition that the blind check had passed.

Not measured: which files an agent starts with on Codex.

No break: the change is text an author reads when it compacts a file.

The branch also carries f2fabba, this repository's worktree directory
(GitHub issue #4), which the operator approved apart from this note.

## Change list

- `skills/writing-skills/compacting.md`, step 1: the inventory is taken from
  the text at the branch's merge base, and marks each item the branch has
  already changed or retired on purpose, with its new form.
- The same file, after the steps: where the host loads the text by itself, a
  writer or checker who must not see the original takes its inputs from a
  folder outside any repository and runs as the agent the host's dispatch
  reference names for this.
- `skills/using-crucible/references/claude-code-dispatch.md`: an entry naming
  `Explore` as the agent that starts without instruction files, and what
  still gives it one. `codex-dispatch.md`: the same entry, none on record.
- `tests/prose-budget.txt`: writing-skills and using-crucible raised by the
  counted growth. The skills' total stays under `TOTAL_CAP`.
- `docs/decisions/authoring-crucible.md` § writing-skills: a paragraph with
  the measurement and the acceptance run; a `## Changes` line.

## Acceptance

- `python -m pytest tests/` passes; any skip is named with its reason.
- `python -c "import sys; sys.path.insert(0, 'tests'); from pathlib import Path; from test_prose_budget import count_words; n = [count_words(Path('skills') / d) for d in ('writing-skills', 'using-crucible')]; assert n[0] > 2302 and n[1] > 2582, n"`
- `python -c "from pathlib import Path; import re; t = Path('docs/decisions/authoring-crucible.md').read_text(encoding='utf-8').split('## Changes')[-1]; assert re.search(r'^- 2026-12-22: ', t, re.M)"`
- One-time: a blind checker dispatched as the new text says, on a rewrite of
  a real instruction file with known losses. Its transcript holds no copy of
  an instruction file, and its marks find the losses. The decision record
  states the result.

## Out of scope

- A check that enforces the blindness: a line in the procedure is enough
  until a run is found ignoring it.
- What else a host may give an agent at its start (memory files, hook text).
- Closing issues #2 to #4, after landing and on the operator's word.
