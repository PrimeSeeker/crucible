# A fix loop ran on a measure that came from a seat's own test generator

## Observation

- On one code project's task (2026-12-25), which built a checker that lists
  the defects of its input, the implementer wrote generators that seed
  defects, and judged the checker by whether it gave as many findings as
  there were defects.
- The first re-review staked a MAJOR because one defect was listed twice,
  and the second fix wave was spent on that alone. With its report the
  implementer named a worse fault still in the code: two false findings on
  sound input. The third wave mended that.
- A fresh look then read the binding text again. It found that the spec bars
  reporting again what another check has already reported, and the plan says
  that a defect answering two questions is given once; neither asks for as
  many findings as defects in every generated shape. The re-review had cited
  both, so it was a wide reading of binding text, and nobody raised it as
  one. On the project's real input no result had changed through these
  waves, by the controller's notes.
- What ended it was ranking the errors: flagging sound input is worst, then
  a defect not said, then a defect said twice.

## Follow-up

A hunch: where a finding rests on a count or a rate, the seat names the
binding words that ask for that measure, and where the words allow a
narrower reading, the finding carries the `literal-reading` label, so that
it is ruled on before a wave is spent
(`skills/subagent-driven-development/references/disputes-and-adjudication.md`).
Related: `fix-that-removes-a-check-loses-what-it-caught.md`. One instance.
