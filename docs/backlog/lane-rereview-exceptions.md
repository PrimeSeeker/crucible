# The lane re-review's exceptions collide with the limits beside them

## Observation

- On the very-small lane the scoped re-review's lane passage
  (`skills/subagent-driven-development/re-review-prompt.source.md`, under
  § Tests) lets the seat past limits the template's shared sections set:
  it runs tests rather than taking the fix report's quoted runs
  (§ Review evidence), and it reads, and now searches, past the files its
  dispatch enumerates (§ Read Scoping).
- Twice an exception collided with a limit it did not name, each found
  only after it was written. The passage as written on 2026-12-02 told the
  seat to run the covering tests the report names, within § Suite bound;
  in a lane run on 2026-12-03 the report named only the full suite, which
  the bound forbids a seat to run, and the re-reviewer said its
  instructions conflicted. The fix the same day had the seat run the
  focused tests exercising or reading the changed files, which needs a
  search past § Read Scoping: a second collision, caught while drafting
  and folded into the passage's existing exception.
- Each fix closed the collision in front of it, the pattern
  `docs/backlog/tension-closing.md` records.
- The maintainer agreed with this reading (2026-12-03): "agree with the
  note".

## Follow-up

At a third collision between the lane passage and a shared section of
the template, restructure how the passage takes its exceptions (one place
stating which shared limits the lane's re-review sets aside and which
still bind, say) rather than patch it again. Until then the pattern is
noted, not acted on.
