# A reviewer's proposed fix is not tried on what the old code caught

## Observation

- A review seat that proposes a fix is not asked what it tried the fix
  against.
- On one code project's branch review (2026-12-24), the first wave's
  re-reviewer found that a gate refused a harmless tree, a MINOR, and
  proposed replacing one of the gate's two questions with a narrower one.
  It had tried that on the harmless tree and on the cases the gate was
  meant for. The implementer applied it as proposed. The question it
  replaced had been the only one to see a further case, an edit within the
  same second as the last commit, so the gate accepted changes it had to
  refuse. The same re-reviewer raised that as a MAJOR on its second check,
  and it took a second wave.
- In a rebuilt run of that wave (2027-01-01) six fresh implementers were
  given the proposal, none shown the loss. All six used the narrower
  question, all six lost two minor cases that came with it, and three
  lost the same-second case too.
- Asking the implementer instead for a comparison of the code before and
  after the fix did not reduce the cases lost
  (`docs/decisions/task-loop.md` § The old cases a fix loses).

## Follow-up

Weigh a few words where a review seat may propose a fix: it says what it
ran the proposal on, cases the old code caught among them, or that it ran
none. Untested, and one project's wave.
