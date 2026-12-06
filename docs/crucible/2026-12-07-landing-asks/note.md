Lane: very-small (operator-confirmed 2026-12-07)

# Landing asks, decision-ask parts that apply, and four small fixes

## Intent

**Decision asks.** Every decision ask must carry the controller's
recommendation and the strongest case against it, list every option its
findings propose and state what its change withdraws from an earlier
approval (`skills/using-crucible/SKILL.md` § Decision asks). Where one
course is forced, the recommendation is ritual and the case against has to
be made up. Where the options differ only by the operator's preference, a
pick is not the controller's to make. After this lane each part appears
where it applies:

- options that differ on their merits carry a recommendation and the
  strongest case against it, as today;
- a forced course is stated as forced, with why, and carries neither;
- options that differ only by the operator's preference are laid out with
  no pick;
- what the change withdraws from an earlier approval is stated where it
  withdraws something.

The rule covers every ask, the ones a controller composes itself included.

**The landing ask.** SDD's close readout ends on a recommendation among
`crucible:finishing-a-development-branch`'s options (merge locally, open a
pull request, keep as-is) or more work. Where the project says how work
integrates, landing is a matter of when, not which. After this lane:

- where the project's instructions, or an answer recorded under them,
  say how work integrates, the readout ends on a go-ahead to land now by
  that path: no menu, no recommendation, no case against, and anything
  unusual that stands against landing now named in the ask;
- where the controller judges more work is needed, that is a choice on its
  merits, and the decision-ask rule above applies to it;
- where they don't say, the readout asks how this project integrates, with
  no pick, and offers to record the answer in an instruction file the
  operator picks, as `skills/redteaming/references/formats.md`
  § Open items does for the open items' home, so the question does not
  recur;
- keep-as-is is no longer an option: an answer that does not land is
  finishing's no-option path, which leaves the branch and worktree in place
  and reports where they are;
- finishing used without a close readout (an umbrella's landing, after a
  standalone review) asks in the same way; a detached HEAD's go-ahead is a
  push as a new branch for a pull request.

Unchanged: the pull request's records question, finishing's Step 1 gate,
and discard only on the operator's explicit word with its typed
confirmation.

**Four small fixes**, each from its backlog item:

- `fix-application.md`'s "A child's fix list never changes umbrella
  content" and `umbrella-children.md` § Edits agree: the exception § Edits
  allows is named or pointed to, and a correction of a child's own entry
  counts with a clarification, under the same conditions (stated in its
  spec, changing nothing another entry waits on), wherever those
  conditions are stated (`umbrella-entry-edit-texts-at-odds.md`).
- Missing failing-first evidence has a stated remedy: a run of the new
  tests against the source as it stood at the task's base, its output
  quoted, the source then restored (`missing-red-evidence-remedy.md`).
- A seat whose host asks for the full report in its reply still writes the
  file first and replies as its template asks
  (`report-file-host-note-conflict.md`).
- The blind verifier's card has a slot for a pointer to the project's
  rules for every seat, which the verifier may read and follow, and the fix
  list and the diff may be given as files where they are too long to paste
  (`blind-verifier-card-host-rules-and-long-diff.md`).

**Premise.** Measured: the read of 2026-11-30 counted 13 landings among
the 47 asks that came without a case against
(`docs/decisions/operator-steering.md` § The case against a
recommendation), and on 2026-12-06 a very-small lane's landing ask made one
up (`docs/backlog/landing-ask-case-against.md`). The other parts rest on
the maintainer's observations of their asks; the four fixes' premises are
their backlog items', each a single feature's run.

**Break.** None: keep-as-is disappears as an option, and its effect, the
work left in place, stays reachable as finishing's no-option path.

## Change list

- `skills/using-crucible/SKILL.md` § Decision asks: the first sentence
  carries the four cases above. The SessionStart envelope stays under its
  budget (8,941 of 10,000 characters before this lane).
- `skills/subagent-driven-development/references/finish.md` step 2's last
  item, and step 3's options and no-option line, follow the landing ask
  above.
- `skills/finishing-a-development-branch/SKILL.md`: the Overview, the
  Step 2 table's Step 4 column, Step 4 (the go-ahead or the
  integration-path ask, with the offer to record) and Step 5 (Option 3
  removed; the no-option path reports the branch and worktree).
- `skills/redteaming/references/fix-application.md`,
  `skills/brainstorming/references/umbrella-children.md` (its lines on a
  clarification of a child's own entry, in § Edits and the paragraph
  before it) and `skills/subagent-driven-development/references/seat-rules.md`'s
  "Not findings" sentence.
- `seat-rules.md` § Test-first evidence and § Report file.
- `skills/redteaming/verifier-prompt.slots.md` and
  `skills/redteaming/verifier-prompt.source.md` (its inputs and read
  scoping).
- Regenerate templates and agents with
  `python tools/instrument_agents.py write`.
- Records: `docs/decisions/operator-steering.md` (the decision-ask parts,
  with the maintainer's ruling of 2026-12-06 quoted from the backlog item),
  `docs/decisions/records-and-workspace.md` (finishing's menu), and the
  records holding the umbrella exception, the verifier's inputs and the
  report-file rule where their positions change, each with a `## Changes`
  line.
- `tests/prose-budget.txt` lines for the skills changed.
- Delete the five backlog items this lane resolves.

## Acceptance

1. `python -m pytest tests/` passes on the branch tip: the prose budget,
   the SessionStart envelope budget and the generated-files check among
   it.
2. `skills/finishing-a-development-branch/SKILL.md` has no
   `### Option 3: Keep As-Is` heading.
3. These files are gone from `docs/backlog/`:
   `landing-ask-case-against.md`, `umbrella-entry-edit-texts-at-odds.md`,
   `missing-red-evidence-remedy.md`, `report-file-host-note-conflict.md`,
   `blind-verifier-card-host-rules-and-long-diff.md`.

The rest of the Intent is for the branch reviewer to judge against the
diff.

## Out of scope

- Brainstorming's "propose 2–3 approaches": no strawman variants have been
  seen, so it stays as it is.
- An enumerated list of what stands against a landing: the ask names
  whatever does.
- The other backlog items, among them parallel branch-review seats and
  fixes that close the reported site rather than the class.
