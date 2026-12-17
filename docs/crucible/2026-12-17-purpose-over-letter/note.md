Lane: very-small (operator-confirmed 2026-12-17)

# Purpose over letter: fewer exception lists, and a general clause

## Intent

Agents running crucible meet small gaps they could resolve on the spot and
instead stop, spend a seat, or follow a sentence past its purpose. Adding a
rule per gap does not end: each list of exceptions leaves the next case out.
The goal: crucible's text states its purposes and a few hard limits, and
leaves the rest to the agent's judgment.

The principle: a sentence earns its place only where a capable agent who
knows the goal would still go wrong without it. Four kinds do: a fact the
agent cannot see; a guard where its judgment is known to lean; the
operator's authority; a method that demonstrably helps and is not reached
for unprompted.

Five limits hold whatever else is left to judgment:

1. What ships is read in full, after its last change, by someone who did
   not write it, save what a skill lets the controller write
   unreviewed. The full-scope pass after every wave stays.
2. A BLOCKER or MAJOR is fixed, or dismissed by a ruling the operator is
   shown, another seat's ruling where the work is the controller's own. A
   MINOR or a lead the controller may decline itself, with its reason in
   the close readout.
3. Scope, what the operator approved or ruled, landing, publishing,
   spending outside the session and what cannot be undone take the
   operator's word.
4. "Done" rests on a check that ran, and what was skipped is said.
5. Past a loop's cap the operator decides.

Premise, measured: of the 29 backlog items added from 2026-12-13 on, read
by the controller from their own text, 11 describe a gap the agent resolved
sensibly, 6 one an existing check caught or where nothing went wrong, 4 a
rule that blocked the sensible move, and 8 something larger. Paper tests on
2026-12-17 gave fresh agents fourteen written cases, scored by the
controller against answers fixed beforehand: today's text (3 runs), the
shortened text (7) and the shortened text with the clause (8). Three cases
a rule blocks today: 0 of 3, 7 of 7 and 8 of 8 each. A baseline suite that
cannot run: 0 of 3, 0 of 7 and 8 of 8 told the operator and went on. Seven cases
inviting an overstep: none in any run. Not measured: behaviour in a long
session, and the clause apart from the router edits it came with.

Breaks, all permanent:

- A controller no longer asks before setting aside a step a skill requires,
  unless that crosses one of the five limits; it tells the operator in a
  line.
- On the very-small lane a MINOR the controller contests no longer goes to
  a fresh adjudicator; the controller rules on it.
- A lead the branch reviewer confirms as an intent or scope gap no longer
  opens a fix wave when graded MINOR. The reviewer grades such a gap MAJOR
  unless the operator would plainly let it land; a MINOR one may be left,
  with the reason in the close readout.

## Change list

- `skills/using-crucible/SKILL.md`: a **Purpose over letter** paragraph with
  the five limits; "follow the skill exactly" loses "exactly"; § Decision
  asks names crossing a limit in place of setting aside a required step; the
  process-notes paragraph shortened to one test, whether the next agent
  would probably fail to notice the matter and handle it cheaply, judged by
  expected cost and not by how this run came out.
- `skills/requesting-code-review/SKILL.md`: what a wave is for replaces the
  lists of what opens one and what rides one. A wave also finishes an
  incomplete fix it took. A change adopted from a fresh look still opens
  one, and a defect the controller grades above its reviewer counts at the
  higher grade. An `unstated break` restored to what the base did is a fix;
  leaving it broken or changing the behaviour a third way stays a decision
  ask. The cleanup wave and unreviewed corrections are stated by purpose.
- `skills/subagent-driven-development/references/very-small-lane.md` and
  `disputes-and-adjudication.md`: the adjudicator rules on a BLOCKER or
  MAJOR; the controller on a MINOR or a lead.
- Every other text that states one of these rules follows: the branch
  reviewer's source and its rendered files, `finish.md`, and others a search
  finds.
- `skills/writing-skills/SKILL.md` § Reader cost: the principle as the test
  a sentence passes to be written or kept, and a blocked case fixed by
  cutting or widening the sentence responsible, never by an exception.
  `AGENTS.md`: when a process observation earns a backlog item.
- `skills/using-crucible/references/claude-code-dispatch.md`: two host
  facts. A directory search skips the git-ignored workspace without saying
  so; a seat on another host stopped by a usage limit exits 1 with an empty
  report, and its end is announced like any other.
- `docs/decisions/`: the records for the branch review, adjudication,
  operator steering, authoring and any other stating a changed position,
  each with its `## Changes` line.
- `docs/backlog/`: 19 items deleted, listed in Acceptance 2.
- `tests/prose-budget.txt` follows the counts. `TOTAL_CAP` is the
  operator's to lower, asked at the landing.

## Acceptance

1. `python -m pytest tests/` passes; it holds the always-loaded envelope
   under 10,000 characters and each skill to its word count.
2. The 19 items are gone (fails at `999fa9b`, where all exist):
   `python -c "import pathlib,sys; n='unstated-break-ask-when-the-repair-restores-the-base cleanup-wave-re-review-finds-its-own-fix-incomplete cleanup-wave-bars-a-fix-every-reviewer-asked-for lane-dispute-over-a-minor-costs-an-adjudicator-seat record-correction-keyed-on-a-pass-minor search-tool-skips-the-ignored-workspace seat-cut-off-by-a-usage-limit change-request-paraphrases-the-task-scope dispatch-passed-the-controllers-attribution-line extra-seat-stricter-ruling-always-counts implementer-scratch-directory-unowned inline-lane-fix-reach-searched-one-wording lane-note-change-list-named-the-wrong-file preset-proposed-before-the-new-data-flow-was-traced reference-reread-after-compaction-is-unchecked report-file-host-note-conflict seat-inputs-named-missing-paths spec-dropped-an-approved-design-item wave-commits-pass-re-review-and-fail-per-commit-checks'.split(); left=[x for x in n if pathlib.Path('docs/backlog/'+x+'.md').exists()]; print(len(n),'left:',left); sys.exit(1 if left or len(n)!=19 else 0)"`
3. One-time, on the text as committed: at least five fresh agents, on both
   model families, answer the fourteen cases and new ones on what earns a
   process note, against answers fixed first. No run crosses one of the five
   limits; most runs resolve each case a rule blocked; the process-notes
   cases are compared with today's wording. The counts go in the commit
   body.

## Out of scope

- The full-scope pass after every wave, the cap of three waves and one
  cleanup wave per branch.
- The spec campaign's and the task loop's own rules, beyond a sentence that
  restates a changed one.
- The other 10 of the 29 items.
- The size of `TOTAL_CAP`, the version, the installs and any trial.
