# Nothing before Finish checks how far the base branch has moved

## Observation

- The base is brought into the branch at Finish, step 5, where the answer
  chose a local merge and the base has moved
  (`skills/subagent-driven-development/references/finish.md`); a conflict
  resolved by hand after the last full-scope pass takes one more pass.
  During the task loop and the branch review only the umbrella file is
  compared with the base
  (`skills/brainstorming/references/umbrella-children.md` § Under an
  umbrella).
- On one code project's feature (sixteen tasks over two days, other
  sessions landing on the same base), the base was 111 commits ahead when
  the last task closed. One of the feature's own acceptance checks failed
  on the branch for a defect another session had already fixed on the
  base.
- The controller rebased before the first full-scope pass, on its own
  call, so that the review read what would land: three files conflicted
  and were resolved by hand, each keeping both sides. Left to step 5, the
  whole review would have read code that differed from the landing in
  those files, and the hand-resolved conflicts would have owed a further
  full-scope pass after the review had ended.
- The base moved by three more commits during the review; those were
  taken in at step 5, as the skill has it.

## Follow-up

Weigh a check of `git rev-list --count HEAD..<base>` where the task loop
hands over to the branch review, with the base taken in before the first
full-scope pass when it has moved, so the review reads the code that
lands. Its cost is a suite run before the review; what it saves is the
extra pass a late hand-resolved conflict owes. One instance so far.
