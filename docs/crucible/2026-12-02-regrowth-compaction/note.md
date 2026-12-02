Lane: very-small (operator-confirmed 2026-12-02)

# A compaction of the regrown skills, and two fixes that waited on words

## Intent

The skills hold 47,405 words against a `TOTAL_CAP` of 47,418. The cap was raised by 31 words on 2026-11-28 with a compaction owed in return (`docs/backlog/prose-compaction-owed.md`), and two fixes found at the cap have waited for words since (`docs/backlog/landing-text-at-the-cap.md`). With 13 words of room, the next change that adds skill text meets the cap before it meets its own question.

The change has three parts.

**The compaction.** The twelve files of the change list, the ones that regrew most since the compaction of 2026-11-03 (43,079 words then; these twelve hold 14,101 now), go through `skills/writing-skills/compacting.md` in the order listed, each by line edit. It tightens wording and retires nothing: every rule, condition, format, ordering and pointer a file's inventory rates core or edge is still stated after it, in that file, and it adds no rule. An item that looks lapsed stays in the text and is listed for the operator at the close. The floor is 31 words net below today's total with both fixes in, a total of at most 47,374. The aim is 400 net, a total of at most 47,005: the work stops at the first file whose landing reaches it, or at the end of the list, and reports the measured figure either way.

**The reviewer's line kinds.** The branch reviewer's output sentence lists what each line of its report may be, and the list does not cover the sections the structure itself asks for: its assessment and, on the lane, its goal check. The sentence is reworded over the whole class, so that a line belongs to the section it sits in and preamble and process narration stay barred, with no section named as an exception.

**Notes written after the close readout.** The router has the controller reread `process-notes.md` and give the operator its line before a workspace holding notes is deleted. On a local merge or a confirmed discard the workspace goes with the worktree, inside finishing, so notes written after the close readout (from the suite, from bringing a moved base in) are deleted unread. SDD's Finish gains a clause: before it uses finishing, the controller rereads the notes written since the readout and gives the operator the router's line on them where one deserves it.

Premise: the totals and the cap are measured (the prose budget test's own count, 2026-12-02). That a line edit of text compacted a month ago yields the aim is a forecast, not measured, which is why the aim is a stopping point and the floor is the acceptance. The loss of late notes was observed in a read of real runs on 2026-11-30 (`docs/decisions/operator-steering.md` § Process notes).

No break: nothing that works today stops working.

## Change list

- The compaction's work list, in order, with today's words:
  1. `skills/using-crucible/SKILL.md` (1,185)
  2. `skills/brainstorming/SKILL.md` (2,308)
  3. `skills/redteaming/references/fix-application.md` (770)
  4. `skills/subagent-driven-development/references/very-small-lane.md` (1,044)
  5. `skills/redteaming/references/round-readout.md` (497)
  6. `skills/requesting-code-review/SKILL.md` (1,617)
  7. `skills/subagent-driven-development/SKILL.md` (1,543)
  8. `skills/redteaming/references/panels.md` (962)
  9. `skills/redteaming/references/round-record.md` (1,246)
  10. `skills/subagent-driven-development/references/review-terms.md` (740)
  11. `skills/subagent-driven-development/references/task-loop.md` (1,226)
  12. `skills/subagent-driven-development/references/finish.md` (963)
- Per file, the procedure as `compacting.md` states it: a rule inventory, a completeness critic's read of it, a line-edit writer, a blind check against the inventory, repair and a check after the last repair; a ledger of rules dropped as stated elsewhere, each checked against the file named; one read of the whole set at the end. The inventories, checks and ledger stay in the feature workspace.
- A change to `review-terms.md` regenerates the templates that splice it (`python tools/instrument_agents.py write`), and a change to a paired text changes its other side in the same commit (`docs/authoring.md` § Paired texts).
- `skills/requesting-code-review/code-reviewer.source.md`: the output sentence reworded as the Intent states, and the template regenerated.
- `skills/subagent-driven-development/references/finish.md`, the step that uses finishing: the reread clause. It lands whether or not the compaction reaches this file.
- `tests/prose-budget.txt`: each touched skill's line moves to its new count.
- `tests/test_prose_budget.py`: `TOTAL_CAP` takes the figure the operator rules once the cut is measured, in a commit whose body quotes the ruling; with no ruling it stays as it is.
- `docs/decisions/authoring-crucible.md`: the prose budget's history takes the compaction and its measured figures, and drops its citation of the backlog item; a `## Changes` line. `docs/decisions/operator-steering.md`: the reread before finishing, and a `## Changes` line.
- `docs/backlog/prose-compaction-owed.md` and `docs/backlog/landing-text-at-the-cap.md` are deleted.

## Acceptance

- `python -m pytest tests/` passes.
- From the repository root, this exits 0 (it exits 1 on the tree before the change, which holds 47,405): `python -c "import sys; sys.path.insert(0,'tests'); import test_prose_budget as t; total=sum(t.count_words(t.REPO/'skills'/n) for n in t.skill_dirs()); assert total <= 47374, total"`
- `git diff --quiet master -- skills/using-crucible/references/process-notes.md skills/finishing-a-development-branch/SKILL.md` exits 0: the two files hold text this change leaves alone.
- For each compacted file, the workspace holds its inventory and the blind check made after its last repair, and that check marks no core or edge item missing or weakened and leaves in no addition that adds or changes a rule.
- The Intent's outcomes are for the reviewer to judge: the compaction changed wording and no rule; the reviewer's sentence admits every section of its structure and still bars preamble and narration; the reread comes before finishing can remove the worktree.

## Out of scope

- Retiring any rule, and moving text between files: either changes what a reader loads, which a line edit does not.
- The process-notes text: the router's Process notes paragraph and `skills/using-crucible/references/process-notes.md`; the clause this change adds sits in SDD's Finish.
- The task reviewer's sentence of the same kind (`skills/subagent-driven-development/task-reviewer-prompt.source.md`): no record shows it at odds with its structure.
- The router's Red Flags table and the rationalization table of `crucible:finishing-a-development-branch`, kept whole by the compaction of 2026-11-03 as guards.
- Skill files outside the work list, except the two fixes' sites, a paired text's other side and regenerated templates.
- The cap's mechanism and its rule in `AGENTS.md`.
