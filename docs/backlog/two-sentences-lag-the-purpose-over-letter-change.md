# Two sentences lag the purpose-over-letter change

## Observation

- `skills/writing-skills/SKILL.md` § Reader cost says that where a rule
  blocks the sensible move, the sentence is cut or widened, "never add an
  exception". The change that added it gave the adjudicator's sentence one
  (`skills/subagent-driven-development/references/disputes-and-adjudication.md`,
  "save for a MINOR on the very-small lane"), which paper runs showed to
  work. What the rule means to bar is a patch for the one case, not a
  condition that states a rule's scope.
  `docs/decisions/authoring-crucible.md`, its Decision on what earns a
  sentence its place, says the same.
- `docs/decisions/branch-review.md`, its Decision on rulings in execution,
  says that work the operator's close-readout answer asks for opens a wave
  "where the spec and plan already require it or the readout listed it".
  The skill now asks whether the work is within the work's scope
  (`skills/requesting-code-review/SKILL.md` § The branch-review loop).
- Both were found by the last review pass of 2026-12-17, with the cap of
  three waves spent.

## Follow-up

Reword the first in both places to bar patching a single case, and have the
second point at the skill rather than restate a test. Either rides the next
change that touches its file.
