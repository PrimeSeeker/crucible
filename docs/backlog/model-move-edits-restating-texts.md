# A model move edits every text that restates the host map's models

## Observation

- Each host map's Model roles entry names its roles' models, and the
  roles exist for ease of updates at each model release
  (`docs/decisions/model-roles-and-effort.md` § Strong models, named by
  role).
- A move still edits texts outside the host map and the decision record,
  because they restate which models the roles name. Moving the Codex
  alternate role (2026-12-12) changed one line of the host map and
  edited `docs/codex.md` § Status and
  `docs/backlog/codex-host-unmaintained.md` to follow. The move of
  2026-12-10 edited those two, `README.md` § Codex and
  `docs/decisions/runtime-adapters.md`.
- The decision record's own paragraph and its `## Changes` line are not
  restatement: a move changes the decision.

## Follow-up

Reword the texts outside the host map and the decision record to point at
the host map's Model roles entry and to state only what does not move
with a model, such as what the design-gate check measured, by date and
model. A later move then edits the host map and the decision record
alone. The maintainer agreed to the direction and deferred it
(2026-12-12): "Agreed on the optimization, backlog it for later, please".
