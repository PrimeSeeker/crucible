Lane: very-small (operator-confirmed 2026-12-18)

# The total cap moves in blocks

## Intent

`TOTAL_CAP` in `tests/test_prose_budget.py` limits the skills' total words and is moved only by the operator. Since it was set on 2026-11-05 at 47,387 it has moved 32 times, 28 raises and 4 lowerings, none refused, to 48,408. Each ask put a feature's exact need, often a few dozen words, against a compaction, which is separate work, so the ask could not be weighed; and lowering the cap to the total left no room, so the next feature to add a sentence asked again. The two compactions the cap did prompt (2026-12-02, 2026-12-04) came from its coarse signal, regrowth, not from a per-feature ask. (Premise measured: the counts come from the cap's line in git history.)

Goal: the cap is a regrowth trigger reached about once per block of growth, not an ask per feature. It sits one block, 3,000 words, above the skills' total at its last move. A commit that would take the total past it stops and asks the operator one question, compact first or move it now; either way the cap moves to the total at that moment plus the block. A compaction's landing moves it by the same rule, the landing's go-ahead being the operator's word. The cap moves on the operator's word only, in a commit quoting it, and never by a feature's exact need nor down to the total. The block is about the skills' regrowth over the six weeks the cap has stood: 3,026 words from 45,382 on 2026-11-05 to 48,408, 1,340 of them since 2026-12-04, by the sums of `tests/prose-budget.txt`; so a ruling comes about every four to six weeks at that rate.

This change moves the cap to 51,408 (48,408 plus the block), on the operator's approval of this design.

Non-goals: the per-skill counts in `tests/prose-budget.txt` and their rules are unchanged; no per-route token cap; no change to how excess is reviewed.

Break: none. No skill text changes.

## Change list

- `AGENTS.md`, the prose budget bullet: the cap sentences state the block rule above.
- `tests/test_prose_budget.py`: `TOTAL_CAP = 51408`; the docstring, the comment beside the constant and the failure message state the block rule's ask instead of "compact or raise".
- `docs/decisions/authoring-crucible.md`: the Decision paragraph's cap sentence; § The prose budget under Why records the change and its reason, the list of individual raises condensed to their count; Rejected gains per-feature raises and dropping the total cap, each with its reason; a `## Changes` line.

## Acceptance

- `python -m pytest tests/` passes.
- `python -c "import re,sys;sys.exit(re.search(r'TOTAL_CAP = (\d+)',open('tests/test_prose_budget.py',encoding='utf-8').read()).group(1)!='51408')"` exits 0.
- `git diff --quiet d73d35a..HEAD -- skills/ agents/` exits 0: no skill text or generated agent changes.

## Out of scope

- The per-skill ratchet, `SLACK`, and the count's method.
- Any compaction, and any change to `skills/writing-skills/compacting.md`.
- Feature folders, which are frozen records.
