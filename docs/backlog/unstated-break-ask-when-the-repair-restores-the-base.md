# An `unstated break` whose repair restores the base still takes an operator ask

## Observation

- "**An `unstated break`** goes to the operator as a decision ask,
  written open under `## Adjudication rulings`: repair opens a wave;
  acceptance, with until when or that it is permanent, is a ruling that
  closes the finding" (`skills/requesting-code-review/SKILL.md` § The
  branch-review loop). Standalone mode says the same: "never to a fix on
  your own".
- On one code project's very-small-lane review (2026-12-13) an extra
  seat staked a MINOR with the `unstated break` label: the change had
  moved one step out from under an error handler that covered it on the
  base, so a failure during that step skipped a cleanup. No caller
  reached the case. The repair was a few lines that put the step back
  under the handler, and a wave was already open for other findings.
- The controller repaired it in that wave, recorded the repair under
  `## Adjudication rulings` as its own call, and told the operator in the
  close readout. That set the rule's ask aside: the operator never chose
  between repair and acceptance.
- The controller's reasoning, as its own: the ask exists so that a break
  is never accepted silently. A repair that restores what the base did
  accepts nothing, and leaves the operator no choice they would take
  differently.

## Follow-up

Decide whether the ask is owed when the controller repairs. One shape:
a repair that restores the base's behaviour rides the open wave as any
finding does and is named in the close readout; only acceptance, or a
repair that changes behaviour some other way, goes to the operator. The
other answer is that the rule stands as written and the controller here
was wrong to act; then the rule could say why a repair needs the
operator's word.
