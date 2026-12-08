Lane: very-small (operator-confirmed 2026-12-08)

## Intent

An invariant that spans files has no carrier once the spec that stated it is
frozen, and one never stated has none at all
(`docs/backlog/cross-file-invariants-outlive-their-spec.md`). This change adds
two carriers where the evidence shows the invariant was within reach:

- **Debugging.** When a defect is fixed, the root-cause phase names the
  invariant the defect breaks and checks its other touch sites as far as the
  invariant reaches (not always wide), and the fix's failing test states the
  invariant and checks it over its whole class, or says why the class cannot be
  enumerated. Review fix waves already ask this of a finding that states an
  invariant (`skills/subagent-driven-development/implementer-prompt.source.md`,
  the fix report's reach); debugging outside the review loops does not.
- **Review.** Where the work under review adds a call to, or an instruction
  to use, an existing operation that asks more of its user than its signature
  states, or accepts a residual that relies on one, the reviewing seat checks
  the use against what the operation requires of its user, including whether
  the user is given what it must supply. The task reviewer, the branch
  reviewer, the redteam seat and the terminal pass take it; the terminal
  pass's second read so reaches a residual its fix accepts.

The backlog item's first change (each spec invariant spanning files mapped to
a standing test) is rejected: the incident's invariant was never stated in any
spec, so it would not have been caught.

**Premise, measured** by a read of one code project's committed records and
history (2026-12-08). A whole-record overwrite operation was used by an agent
shown a projection of the record that lacked fields it had to restate. Four
later changes touched it:

1. a spec campaign's terminal pass raised the overwrite, kept it with a
   one-field carry-over, and accepted a residual resting on the agent
   restating full records, which it is not shown;
2. a folded feature copied the carry-over for a second field;
3. and 4. two standard-route features each added a prompt line telling the
   agent to correct a record through the overwrite; neither spec nor plan named
   the operation, and both went through task and branch review (inferred from
   the route: their workspaces are gone, so what reviewers wrote is unseen).

Throughout, the project's backlog item describing the blind spot was open; the
two features' brainstorms did not cite it.

**Break:** none. `systematic-debugging` gains a departure from upstream's text
on a new ground: a gap runs showed, which upstream's procedure leaves open.

## Change list

- `skills/systematic-debugging/SKILL.md`: Phase 1 gains a step naming the
  broken invariant and checking its other touch sites in proportion to its
  reach; Phase 4 step 1 gains the clause on the test stating the invariant
  over its class.
- `skills/subagent-driven-development/references/seat-rules.md`: a new shared
  section for the review check; spliced into
  `skills/subagent-driven-development/task-reviewer-prompt.source.md`,
  `skills/requesting-code-review/code-reviewer.source.md`,
  `skills/redteaming/seat-prompt.source.md` and
  `skills/redteaming/terminal-pass-prompt.source.md`; templates and agents regenerated
  with `python tools/instrument_agents.py write`.
- `docs/decisions/upstream-skills-kept-close.md`: the new departure and its
  ground, with a `## Changes` line.
- `docs/decisions/evidence-and-findings.md`: why reviewing seats check a new
  use against its operation's requirements, the cases above in generic terms,
  and the rejected first change, with a `## Changes` line.
- `docs/backlog/cross-file-invariants-outlive-their-spec.md`: cut to what
  stays open (a home for class investigations), plus the observation that the
  incident's own backlog item went uncited by two brainstorms touching its
  area, here or in an item of its own.
- `tests/prose-budget.txt` and `TOTAL_CAP`: raised by the measured growth, the
  cap on the operator's ruling.

## Acceptance

- `python tools/instrument_agents.py check` passes, and the rendered task
  reviewer, branch reviewer, redteam seat and terminal pass templates
  (`skills/subagent-driven-development/task-reviewer-prompt.md`,
  `skills/requesting-code-review/code-reviewer.md`,
  `skills/redteaming/seat-prompt.md`,
  `skills/redteaming/terminal-pass-prompt.md`) each hold the heading
  `## A new use of an existing operation` (run on the pre-change tree: none
  holds it).
- `python -m pytest tests/` passes in full, the prose budget and the skill size
  checks included.

## Out of scope

- The implementer, the re-reviewer and the other seats: no new text.
- A test asserting the new wording.
- A home for class investigations, and any change to how brainstorming finds
  backlog items touching its area.
- Mapping spec invariants to standing tests.
