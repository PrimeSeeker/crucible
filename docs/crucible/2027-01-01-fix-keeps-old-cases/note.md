Lane: very-small (operator-confirmed 2027-01-01)

## Intent

A fix made for a review finding sometimes loses a case the code it changes
had handled. Today's fix template asks for the covering tests, the sibling
instances and the repository sites that depend on the changed behaviour. It
does not ask what the old code got right that the new code may not. The
change is to have a fixed answer account for that, if a test shows that
asking for it reduces the losses, and otherwise to record that it does not
and write no rule.

The proposed requirement, in substance: where a fix changes what existing
code accepts, refuses or reports, the answer shows the code before and after
it run on the same inputs, cases the finding does not name among them, and
gives each difference with why it is right.

Three other open items on fix waves are weighed in the same pass and closed
without a rule, each with the reason recorded.

Premise, measured on 2027-01-01 over the archived runs of one code project
(39 features) and of crucible (6), 207 scoped re-reviews in all:

- 31 new defects graded MAJOR or BLOCKER, in 19 re-reviews of 6 features. In
  25 of the 31, by one reader's classification, the re-reviewer's own text
  says the code before the wave had that case right. A second reader repeats
  the count before it enters a record.
- Of 593 stretches of implementer work on fixes or resumptions, the median
  took 17 minutes and 19 took over two hours. Of the six longest, one was
  dominated by validation runs, and it is the case already on file.
- The re-reviews hold no clear second case of a fix whose reach ended at an
  outside system. The later full-scope passes were not read for one.
- No search was made for a second case of a seat sent to a failed commit.

Not measured: whether asking for the comparison changes what an implementer
does. The test below settles that first. The scoped re-reviews caught all 31
defects, so the gain to expect is fewer repeat waves, not a better end
product.

No break.

### The test that decides

Three real fix waves are rebuilt from their fix base, and a fresh implementer
with the template in its system prompt gets the findings of that wave. A run
fails when its result loses a case the fix base handled, outside what the
findings ask to change.

1. Today's template, three runs a case. Fewer than 3 failures in 9: no rule
   is written, and the record calls the question unsettled, since the setup
   may hide the failure.
2. Otherwise three runs a case of the template with the requirement, against
   the first stage's nine. The requirement goes in only if its failures are
   at most half of today's and at least 4 fewer, and it handles the findings
   in no more than one run fewer. (Until the first stage's cost was known
   this stage was five runs a case in both arms. The maintainer approved the
   smaller one; its two arms are not interleaved.)

Cost is reported beside the result. The scorer is fresh, and is told neither
the arms nor the purpose.

## Change list

- `skills/subagent-driven-development/implementer-prompt.source.md` § After
  Review Findings, the **fixed** bullet, and the rendered files; the matching
  words in `skills/subagent-driven-development/references/task-loop.md`'s
  check of a fixed answer. Only if the test passes its bar.
- `tests/prose-budget.txt`: the directory's count, if the text changes.
- `docs/decisions/task-loop.md`: the test and its outcome, what was decided
  on each of the four items and why, and a `## Changes` line.
- `docs/backlog/`: `fix-reach-stops-at-the-repository.md`,
  `fix-wave-validation-is-unbounded.md` and
  `dispatch-in-the-same-turn-as-its-commit.md` deleted;
  `fix-that-removes-a-check-loses-what-it-caught.md` deleted once the test
  settles it, or cut to what stays open; links to any deleted item mended.

## Acceptance

- `python -m pytest tests/` passes; any skip is named with its reason.
- `test ! -e docs/backlog/fix-reach-stops-at-the-repository.md`,
  `test ! -e docs/backlog/fix-wave-validation-is-unbounded.md` and
  `test ! -e docs/backlog/dispatch-in-the-same-turn-as-its-commit.md` succeed.
- `git grep -l` for the name of each deleted item under `docs/backlog/`,
  `docs/decisions/` and `skills/` finds nothing.

## Out of scope

- `skills/subagent-driven-development/references/seat-rules.md` and
  `review-terms.md`, and the re-review template.
- What a reviewer who proposes a fix tries it against.
- Who writes a fix, and redesigning code where findings gather.
- The micro-test method.
