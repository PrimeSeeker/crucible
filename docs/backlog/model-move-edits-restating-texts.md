# A model move edits every text that restates the host map's models

## Observation

- Each host map's Model roles entry names its roles' models, and the
  roles exist for ease of updates at each model release
  (`docs/decisions/model-roles-and-effort.md` § Strong models, named by
  role).
- A move still edits texts outside the host map and the decision record,
  because they restate which models the roles name. Moving the Codex
  alternate role (2026-12-12) changed the host map's Model roles entry
  and edited `docs/codex.md` § Status and
  `docs/backlog/codex-host-unmaintained.md` to follow. The move of
  2026-12-10 edited those two, `README.md` § Codex and
  `docs/decisions/runtime-adapters.md`.
- Both moves also added a paragraph and a `## Changes` line to the
  decision record, each resting on a ruling and a measurement.
  `docs/dual-runtime.md` § Model floor and effort policy says a model
  release that keeps the roles is an edit to one host's Model roles
  entry, and sends to the decision records only a change to the roles,
  the seats' assignments or the alternate's triggers.
- The move of 2026-12-12 ran as a very-small lane: a lane note, a branch
  review and a record paragraph for three changed lines of the host map.
  Its controller did not find that rule of `docs/dual-runtime.md` while
  gathering context, and the router's trivial-edit waiver
  (`skills/using-crucible/SKILL.md`, **Trivial-edit waiver**) names a
  typo, a comment and wording the operator dictated, which does not
  plainly cover a model the operator names.

## Follow-up

Reword the texts outside the host map and the decision record to point at
the host map's Model roles entry and to state only what does not move
with a model, such as what the design-gate check measured, by date and
model. The maintainer agreed to that direction and deferred it
(2026-12-12): "Agreed on the optimization, backlog it for later, please".
Open with it: whether a model move takes a decision-record paragraph,
settled either by bringing `docs/dual-runtime.md` § Model floor and
effort policy into line with the two moves' practice or by saying when a
move takes one.

Weigh with it whether the waiver should name a model release that keeps
the roles, so that such a move is offered as a one-entry edit. This is
that controller's hunch from one move, thin ground for words in
always-loaded text; asked whether it belongs in this item, the maintainer
answered "Yes, probably" (2026-12-12).
