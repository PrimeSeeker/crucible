# A late wave's findings file cut across a change an earlier wave applied

## Observation

- A fix wave's implementer gets the complete findings list and the
  labelled changes the controller adopts, each to be applied or declined
  (`skills/requesting-code-review/SKILL.md` § The branch-review loop;
  `skills/subagent-driven-development/implementer-prompt.slots.md`, the
  branch-review fix-wave rules). The card carries the current wave's
  list. Nothing on it names what earlier waves applied to the same code.
- On one code project's branch review (2026-12-12), the controller's
  findings file for wave 6 told the fixer to hold a constraint of the
  spec for one value. Wave 2 had applied, on the controller's own
  adoption, a change giving that value another rule. The file did not
  name the earlier change, and it listed which sentences of the decision
  record the wave could touch.
  - The fixer did as told. Two sentences of the decision record were
    left stating the earlier rule, and a property test asserting the
    earlier rule still passed, because its generator never produced the
    case where the two rules differ.
  - The scoped re-review found both. The fixer was resumed, and the wave
    took three follow-ups in all before its re-review was clean.
- The cause is the controller's findings file. What the run shows is
  that by a sixth wave the controller's memory of the first waves'
  applied changes is a summary, and the card gives the fixer no way to
  see them either.

## Follow-up

Weigh a line in the implementer card's branch-review fix-wave rules for
a wave after the first: per finding, the earlier waves' applied changes
that touch the same function or accessor, found by searching the earlier
findings files and fix reports for the names the finding gives. Weigh
against it the card's growth for a case seen once, at a wave count the
cap is meant to prevent. A second point, for the controller's own
dispatch and no template: a findings file never limits a decision record
to listed sentences where the same wave changes behaviour.
