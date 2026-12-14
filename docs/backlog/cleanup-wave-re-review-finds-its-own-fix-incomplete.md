# Nothing says what follows when the cleanup wave's re-review finds its own fix incomplete

## Observation

- The branch-review loop allows one cleanup wave per branch, and "minors it
  or a later pass raises open no other wave"
  (`skills/requesting-code-review/SKILL.md` § The branch-review loop). A
  wave's scoped re-review adds new BLOCKER or MAJOR breakage to the open
  findings; it says nothing of a listed finding it rules not addressed.
- On one code project's very-small lane (2026-12-14) the cleanup wave took
  three minors. Its re-review ruled two of them not addressed: the code
  and prompt fixes held, but four documentation and comment lines still
  stated the old behaviour. The findings were minors, the cleanup wave was
  spent, and no rule said whether the fix could be completed.
- The controller completed the fix inside the same wave with one more
  commit and had the same re-reviewer re-check it, which ruled everything
  addressed. It then ran the full-scope pass. That kept the stale lines out
  of the landing. It was the controller's reading, not the text's.

## Follow-up

Say what follows a re-review that rules a listed finding not addressed:
the same wave's fixer completes it and the same re-review re-checks it,
counting no new wave; or the finding returns to the open list, with what
that means for a cleanup wave that cannot be repeated. Related:
`cleanup-wave-bars-a-fix-every-reviewer-asked-for.md` and
`fresh-look-change-spends-the-last-wave.md`, other cases where the
cleanup wave's limits meet work a reviewer asked for.
