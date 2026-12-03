Lane: very-small (operator-confirmed 2026-12-04)

# Duplicates and other superfluous text cut from the skills

## Intent

The skills hold 47,750 words against a `TOTAL_CAP` of 47,750, so the next change that adds skill text meets the cap before its own question. The line edit of 2026-12-02 showed that tightening wording no longer makes room (`docs/decisions/authoring-crucible.md` § The prose budget), and the one concrete candidate filed for retirement is about 35 words (`docs/backlog/retirement-candidates.md`).

This change removes statements that cost their reader nothing to lose: one the same reader already has, at that moment, from another site it has loaded; controller text restating what a seat's template tells the seat, where the controller does not act on it; and text about the text or text no reader acts on. It retires no rule, and rewords only the joining words a removal needs. Two rows (16 and 17) remove a sentence at odds with the shared section spliced beside it: the sentence let a seat write only its report, the section also lets it write scratch material in the directory its card names, and the section stands. Each of the 46 removals, with the site that keeps its content and why the reader has that site loaded, is a row of `docs/crucible/2026-12-04-duplicate-cuts/cuts.md`.

Outcomes, for the reviewer to judge:

- For each row naming a keeper, the keeper states what the cut passage stated, to the same reader, who has it loaded when the cut site is read; no condition, case or actor is lost.
- For each row naming none, no reader's action depended on the passage.
- What remains at each cut site still reads as a sentence, a list or a table, with no orphaned heading, pointer or referent.
- `TOTAL_CAP` is unchanged, so the words cut become room under it.

Premise: measured. Three read-only searches of the whole skill tree (2026-12-04, about 820,000 subagent tokens) proposed 137 removals; each kept row's passage and keeper were then read at their sites. The 680 words the rows come to is the searches' own count and a forecast; the prose budget test's count after the change is the figure.

No break: nothing that works today stops working.

## Change list

- The 46 removals of `cuts.md`, in 27 hand-edited files under `skills/`. A row cut during the work, because its keeper turns out not to cover it, is a ledger line, and the row stays in `cuts.md` as written.
- The seven templates and `agents/` regenerated (`python tools/instrument_agents.py write`) after the edits to three `*.source.md` files and the shared reference `seat-rules.md`.
- `tests/prose-budget.txt`: each touched skill's line moves to its new count.
- `docs/decisions/authoring-crucible.md` § The prose budget: this pass, its measured figures and its cost, with a `## Changes` line; a decision record that names a cut site as the place a statement lives is corrected to name the keeper.
- `docs/backlog/retirement-candidates.md` is deleted: its one concrete candidate is row 37, and the other waits in `docs/backlog/process-notes-unused-parts.md`, which loses its pointer to the deleted item.

## Acceptance

- `python -m pytest tests/` passes.
- From the repository root, this exits 0 (it exits 1 on the tree before the change, which holds 47,750): `python -c "import sys; sys.path.insert(0,'tests'); import test_prose_budget as t; total=sum(t.count_words(t.REPO/'skills'/n) for n in t.skill_dirs()); assert total <= 47250, total"`
- `git diff --quiet master -- tests/test_prose_budget.py` exits 0: the cap and its test are as they were.
- The Intent's outcomes, by the reviewer's reading of each row against its keeper.

## Out of scope

- Retiring a rule, and whether a mechanism is used: the process-notes parts, umbrellas, the Codex host and the like.
- Rewording a statement that stays, beyond the joining words a removal needs.
- The candidates `cuts.md` lists as left in place.
- Moving text between files.
- `TOTAL_CAP`, its test and its rule in `AGENTS.md`.
