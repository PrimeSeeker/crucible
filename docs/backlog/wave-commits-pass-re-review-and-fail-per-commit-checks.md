# A fix wave's commits passed their re-review and failed the project's per-commit check

## Observation

- A fix wave's scoped re-review rules on each listed finding and on new
  breakage in the fix diff, FIX_BASE to HEAD
  (`skills/subagent-driven-development/re-review-prompt.md`). It reads
  the diff as a whole, not each commit.
- On one code project's branch review (2026-12-13) the cleanup wave's
  implementer made four commits. Two files sat in commits whose messages
  did not describe them, and a generated index was regenerated only in
  the last, so the project's check of that index failed at three of the
  four commits. The project's landing tool runs that check at every
  replayed commit.
- The re-review ruled every finding addressed and no new breakage, which
  was true of the diff. The next full-scope pass found it, as a MINOR,
  by checking one commit on a throwaway worktree.
- The wave was spent, so the controller rebuilt the four commits itself
  with the same messages and an unchanged tree.

## Follow-up

Where a project declares checks that run per commit (a generated file,
a landing tool's legs), weigh having the implementer's own gate, or the
re-review, run them over each of the wave's commits and not only the
tip. The same holds for a task's commits in the task loop. One run is
thin ground; the cost when it recurs is a halted landing.
