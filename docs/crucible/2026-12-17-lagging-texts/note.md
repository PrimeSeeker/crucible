Lane: very-small (operator-confirmed 2026-12-17)

# Three texts that lag: one-case exceptions, reading the diff, model moves

## Intent

Three backlog items, each a text that no longer says what crucible means
or that a reader cannot follow.

1. **A one-case exception.** `crucible:writing-skills § Reader cost` says
   a rule that blocks the sensible move is cut or widened, "never add an
   exception"; `docs/decisions/authoring-crucible.md` § Decision, on what
   earns a sentence its place, says the same. What it means to bar is a
   patch for the one case, not a condition stating a rule's scope, such as
   the adjudicator's "save for a MINOR on the very-small lane"
   (`skills/subagent-driven-development/references/disputes-and-adjudication.md`).
   Both say so after the change. A rewording of what the rule meant, not a
   change of the decision: no `## Changes` line.
2. **A Decision restating a retired test.** `docs/decisions/branch-review.md`
   § Decision, Rulings in execution, says work the operator's close-readout
   answer asks for opens a wave "where the spec and plan already require it
   or the readout listed it". Since 2026-12-17 the skill's test is whether
   the work is within the work's scope
   (`skills/requesting-code-review/SKILL.md` § The branch-review loop, What
   a wave is for), and that record's `## Changes` line of 2026-12-17
   already records the change. After the change the Decision points at the
   skill's test and restates none: a sentence the earlier edit missed, no
   new `## Changes` line.
3. **Reading the diff "each once".** A review seat reads `commits.txt`,
   then `range.diff`, "each once"
   (`skills/subagent-driven-development/references/seat-rules.md`
   § Building the diff, spliced into three templates). A branch reviewer
   reported it could not follow that: the host's file-read tool caps a call
   (on Claude Code, 25,000 tokens a call by its tool description, read
   2026-12-17), so a large diff is read in parts. The word came from 0.2.0,
   where "read each once" meant the diff is the seat's view of the change
   and a changed file is read separately only where a hunk is cut off
   (`git show 263020f:skills/subagent-driven-development/task-reviewer-prompt.md`);
   that meaning went when the line was condensed, and the word now blocks
   the sensible move. After the change the seat reads both files in full,
   in as many reads as its host needs.
4. **Texts restating the host map's models.** A model move edited texts
   outside the host map because they restate which model each role names:
   `docs/codex.md` § Status, "The models", and the bullet of
   `docs/backlog/codex-host-unmaintained.md` that names the roles' models.
   After the change both point at the Codex host map's Model roles entry
   and keep only what does not move with a model: the design gate held only
   on `gpt-6.1-sol` (2026-11-27), which Codex labels previous generation.
   `README.md` § Codex and `docs/decisions/runtime-adapters.md` name models
   only as they stood at a dated measurement, and stay.
5. **Which model moves take a record.** `docs/dual-runtime.md` § Model
   floor and effort policy says a release that keeps the roles is an edit
   to one host's Model roles entry and sends nothing to the decision
   records; the moves of 2026-12-10 and 2026-12-12 each added a paragraph
   and a `## Changes` line to `docs/decisions/model-roles-and-effort.md`.
   The maintainer's rulings settle it: at a model release each role moves
   to its line's newest qualifying model by default, unless the maintainer
   finds a reason not to, and a move that departs from that default takes
   a `## Changes` line in that record with its basis, and no paragraph. A
   default move is an edit to the host map alone. The record's Decision
   states the default; `docs/dual-runtime.md` and
   `docs/decisions/decision-records.md` § Why, which gives a model release
   as an example of a change that edits no record, point at it.

The trivial-edit waiver (`skills/using-crucible/SKILL.md`) is not widened
to name a model move, as the model-move item asked to weigh: the
SessionStart envelope is 9,991 characters against its limit of 10,000
(measured 2026-12-17 with `tests/hook_runner.py`'s `envelope()`), so a
clause there costs a cut elsewhere in the router, and the case rests on
one move.

Premise: the texts quoted above stand as quoted on the base (read
2026-12-17); the read-limit report is one seat's, and the cap it meets is
measured from the tool description only.

No break.

## Change list

- `skills/writing-skills/SKILL.md` § Reader cost: "never add an
  exception" becomes "never add a one-case exception".
- `docs/decisions/authoring-crucible.md` § Decision, What earns a sentence
  its place: the same wording.
- `docs/decisions/branch-review.md` § Decision, Rulings in execution: the
  close-readout clause points at the skill's What a wave is for in place
  of its test.
- `skills/subagent-driven-development/references/seat-rules.md` § Building
  the diff: "each once" becomes "in full"; then
  `python tools/instrument_agents.py write`.
- `docs/codex.md` § Status, "The models", and
  `docs/backlog/codex-host-unmaintained.md`: point at the host map.
- `docs/decisions/model-roles-and-effort.md`: the Decision states the
  default move and that a departure is a `## Changes` line with its basis;
  § Why quotes the ruling; a `## Changes` line for this decision.
- `docs/dual-runtime.md` § Model floor and effort policy: the model-release
  paragraph points at the record for which moves it takes;
  `docs/decisions/decision-records.md` § Why, its model-release example,
  likewise.
- `tests/prose-budget.txt`: the two skills' counts follow.
- `docs/backlog/`: delete `two-sentences-lag-the-purpose-over-letter-change.md`,
  `diff-read-once-against-a-read-limit.md` and
  `model-move-edits-restating-texts.md`.

## Acceptance

1. `python -m pytest tests/` passes: among it the generated templates
   match their sources, the prose budget and its total cap hold, the
   claude-ism scanner passes and the SessionStart envelope stays under its
   limit.

The outcomes in the Intent are wording, for the reviewer to judge.

## Out of scope

- Any other sentence of the rules quoted, and the router.
- The design-gate record (`docs/codex.md` § Status's measurement,
  `docs/decisions/runtime-adapters.md`) and the past moves' paragraphs in
  `docs/decisions/model-roles-and-effort.md`, which stay as written.
- The Codex host map's models, and whether Codex stays a host.
- The version and the installs (`AGENTS.md` § Git).
