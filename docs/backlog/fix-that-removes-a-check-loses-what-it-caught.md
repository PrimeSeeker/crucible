# A reviewer's proposed fix took away a check that caught another case

## Observation

- An implementer is told that a finding is a symptom description, not an
  edit instruction, and to report the fix's reach: the sites describing
  or depending on the changed behaviour
  (`skills/subagent-driven-development/implementer-prompt.source.md`).
  Neither asks what else a check caught before a fix removes or narrows
  it. Nor is a review seat that proposes a fix asked to say what it
  tried the fix against.
- On one code project's branch review (2026-12-24), the first wave's
  re-reviewer found that a gate refused a harmless tree, a MINOR, and
  proposed replacing one of the gate's two questions with a narrower one.
  It had tried the narrower question on the harmless tree and on the
  cases the gate was meant for, and it passed.
- The implementer applied it as proposed, completing the wave. The
  question it replaced had also been the only one to see a further case:
  an edit the other question can miss when it falls within the same
  second as the last commit. The gate then accepted changes it had to
  refuse.
- The same re-reviewer found this on its second check, partly because a
  test failed by chance, raised it as a MAJOR and wrote that its own
  proposal had opened it. It took the second of the three waves.

## Follow-up

Weigh one sentence where the implementer's prompt states a fix's reach:
where a fix removes, replaces or narrows a check, name what the old one
refused that the new one lets through, by trying both on the same inputs.
It would bind whoever thought of the fix. The dispatches of the next two
waves asked in words for the case a fix could itself break, and neither
wave opened a BLOCKER or MAJOR, which shows little. One instance.

Related: `fresh-look-text-adopted-unchecked-against-code.md`, the same
gap for a fresh look's recommendation.
