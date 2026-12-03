Lane: very-small (operator-confirmed 2026-12-03)

# Repeat hits outside campaigns

## Intent

A campaign's Repeat hits rule turns a second finding on a passage into a
rewrite or removal of it (`skills/redteaming/references/fix-application.md`).
It reaches no correction made after the campaign's close and no branch-review
fix wave, and a restructure a controller adopts from a fresh look during a
branch review can only ride a wave something else opened
(`docs/backlog/tension-closing.md`). This lane takes up that item's first
follow-up.

The premise, and what of it was measured:

- After a campaign's close, four of six corrections marked borderline in one
  read re-patched a rule, one at its fifth edit
  (`docs/decisions/spec-campaign.md` § Stop rule and cap). Measured, on one
  project, by one reader.
- In a branch review, one lane waited a full-scope pass for a lead to be
  confirmed before a fresh look's restructure could open a wave. One incident,
  not a measurement.
- In branch-review fix waves, two features of one re-audit and one lane on
  crucible itself showed each wave's special case meeting a further case at
  the next read. A wording test run for this lane (2026-12-03, 20 samples on
  the default role, two cases rebuilt from one of those features) did not
  support writing the rule there: with today's fix dispatch every sample
  avoided the failure the real fix had made, in both cases, and with the rule
  added three of five samples on one case left open the sibling site that
  every sample without it had fixed.

So the lane writes two rules and records a third as tested and not written:

1. A scoped amendment to a passage that an earlier amendment or a round's fix
   list already changed rewrites the passage from what it is for, or removes
   it, as a campaign's repeat hit does. The containment test still decides
   whether the change is the controller's to confirm.
2. A change the controller adopts from a fresh look opens a branch-review
   wave, counted against the cap.
3. The Repeat hits rule is not carried to branch-review fix waves. The test,
   its figures and its limits go in the decision record, and what it suggests
   instead (that who writes the fix may matter more than a rule) goes to the
   backlog as unmeasured.

The backlog item's sentence that a fresh look's restructure "held" is
corrected: that lane's two later waves corrected the restructure's reach.

The maintainer ruled the total word cap raised by the words these rules add.

Non-goals: the campaign's own Repeat hits rule; a task's fix waves, where no
task of 146 reached a second wave; when a fresh look fires.

No break: nothing the base does stops working.

## Change list

- `skills/redteaming/references/flip-paths.md`, the scoped amendment's step 1:
  a passage that already carries an amendment marker, or that a round's fix
  list changed, is rewritten from what it is for, or removed, not given
  another clause; the result still does what those changes required, unless
  the correction overturns them, and adds no capability beyond what the
  correction requires.
- `skills/requesting-code-review/SKILL.md`, the list of what opens a wave: a
  change the controller adopts from a fresh look.
- `docs/decisions/fix-verification-and-merge.md`: the amendment rule in the
  Decision's Repeat hits paragraph; under `### Repeat hits`, the rule's basis
  and the wording test with its figures and limits; a Rejected entry for the
  branch-wave rule; a Changes line.
- `docs/decisions/branch-review.md`: the fresh-look opener in the Decision's
  loop paragraph, its reason under Why, a Changes line.
- `docs/decisions/authoring-crucible.md`: the cap's new value where the record
  states it, and a Changes line.
- `docs/backlog/tension-closing.md`: rewritten to what stays open.
- `tests/prose-budget.txt` (`redteaming`, `requesting-code-review`) and
  `TOTAL_CAP` in `tests/test_prose_budget.py`: raised by the words added, the
  commit quoting the maintainer's ruling.

## Acceptance

- `python -m pytest tests/` passes.
- `git diff --name-only master...HEAD -- skills` prints exactly
  `skills/redteaming/references/flip-paths.md` and
  `skills/requesting-code-review/SKILL.md`.
- `python tools/instrument_agents.py check` exits 0.

That an amendment to an already-changed passage is now a rewrite under the
containment test, that an adopted fresh-look change now opens a wave under
the cap, and that the record states the test as its tables give it, are for
the reviewer to judge against this Intent.

## Out of scope

- A repeat mark in a branch-review wave's findings list, the implementer
  template and the very-small lane's fix rules: tested and not written.
- `skills/redteaming/references/fix-application.md`.
- Who fixes on the very-small lane: a backlog candidate, unmeasured.
- The cleanup wave's rules and the full-scope pass after a wave.
- Committing the test's prompts and replies, which hold a private project's
  code.
- Cutting words elsewhere to pay for these: the maintainer chose to raise the
  cap.
