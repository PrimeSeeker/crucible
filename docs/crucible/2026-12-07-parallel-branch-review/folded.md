# Parallel branch-review seats

Spec: this document. What binds: § Constraints & invariants, and the
decisions recorded as the operator's firm preference (none are);
`skills/subagent-driven-development/references/review-terms.md` § What
binds in a spec.

## Intent

**Problem.** A full-scope pass of the branch review is one
`branch-reviewer` seat (`skills/requesting-code-review/SKILL.md` § The
branch-review loop). Where the operator's instructions add a seat on
another host to the passes, nothing in the skill says how: on two features
of one code project, controllers improvised the card, a report path for a
seat that writes no file, the merge of two reports, the ledger lines and
the wait, and one review ended on a pass run without the extra seat, before
it had converged (`docs/backlog/branch-review-second-host-seat.md`).

**Goal.** A full-scope pass may have several seats: the branch reviewer
and the extra seats the operator's instructions or request ask for. Each
pass runs the same seats, their reports stay independent, the controller
merges them into one findings list per pass, and what ends the review is
that merged list.

**Non-goals.**
- Crucible never proposes an extra seat; the operator's instructions or
  request are its only source, as for a spec campaign's seat on another
  host (`skills/redteaming/references/panels.md`).
- Separate frames (lenses) for a pass's seats: the mechanism leaves room
  for them, nothing adds them now.
- Extra seats on the scoped re-review of a fix wave.
- Standalone mode (`crucible:requesting-code-review` § Standalone mode):
  unchanged.
- Codex as the controlling host: unchanged and unmaintained
  (`docs/backlog/codex-host-unmaintained.md`); its dispatch reference's
  **Seat on another host** entry stays as it is.
- Host mechanics: starting a seat on another host, its 30-minute wait and
  its controller-saved report are already in
  `skills/using-crucible/references/claude-code-dispatch.md`; this feature
  adds none.

**Premise.** Recorded, not re-measured: the backlog item's observations of
two features (passes in which the extra seat raised the MAJORs the branch
reviewer did not, and a review ended by a pass run without it). The two
features' workspaces went with their worktrees; their session transcripts
exist outside this repository, and rereading them was judged not worth its
cost for figures the item already records.

**Break.** None: a branch review whose operator asks for no extra seat runs
as today, and its report names do not change.

## Decisions

All lightly held unless marked; none is firm.

- **D1. The pass's seats.** A full-scope pass's seats are the branch
  reviewer and each extra seat the operator's instructions or request ask
  for, on either host. The set is fixed at the review's first full-scope
  pass, and every later full-scope pass dispatches the whole set; only the
  operator's word changes it, the change named in the next pass's ledger
  line (D7). Rationale: the item's failure was a review ended by a pass
  that lacked a seat the earlier passes had; the controller proposed a
  mechanism for any number of seats on any host, generalizing the
  operator's wish for fully parallel review, and the operator accepted it,
  one extra seat on the other host being what is expected in practice.
- **D2. A lost extra seat.** An extra seat whose run has no report (§
  Interfaces & boundaries) is not replaced; the pass is merged from the
  reports it has and may end the review. The loss is recorded in the
  pass's ledger line (D7), and the close readout names each pass that
  ended the review without one of its seats, so the operator may ask for
  it again before landing. Such an answer runs that seat alone on the
  ending pass's range, its report merged into that pass, as loop activity
  after the close readout. A lost branch-reviewer seat is replaced as
  today. Rationale: the operator's ruling, choosing this over a pass that
  cannot end the review until the seat returns; a usage limit on the other
  host is an expected trade-off, and one lasting days could stall a
  landing. The loss is visible rather than silent; rerunning the one seat
  costs less than a full pass of every seat.
- **D3. One card, a report per seat.** The controller fills the branch
  reviewer's card once; every seat of the pass takes it, differing only in
  its report path and scratch directory. The branch reviewer's report keeps
  its name, `sdd/branch-review/pass-<k>.md`; extra seat `<n>` (numbered from
  2) reports to `sdd/branch-review/pass-<k>-s<n>.md`. Rationale: the
  dispatch composition already fills a card per seat; an unchanged name for
  the branch reviewer's report leaves every reader of it as it is.
- **D4. Independent reads.** No seat of a pass reads another seat's report
  of that pass; the branch reviewer's template says other seats' reports
  may appear beside its own and are not its to read. Rationale: one
  controller's branch reviewer twice flagged the other seat's in-progress
  report as unexplained; and a seat that reads another's findings is no
  longer a second opinion.
- **D5. The merge.** Where a pass has more than one returned report, the
  controller merges them into `sdd/branch-review/pass-<k>-merged.md`, one
  entry per defect, each naming the reports and each issue's place in them
  (§ Interfaces & boundaries); a defect several seats report is one entry.
  Where seats stake different severities for one defect, the higher
  stands, and the controller may contest it as Disputes allow any finding.
  A label any seat attaches to a defect (`premise`, `unstated break`,
  DRIFT, literal-reading, intent or scope gap) carries to its entry and
  routes it as the loop routes that label. Each finding of a seat on
  another host is checked against the files before it is merged, as the
  spec campaign checks one
  (`skills/redteaming/references/merge-and-finding-hygiene.md`); a BLOCKER
  or MAJOR that does not hold is disputed, never dropped on the
  controller's word, and a MINOR that does not hold is listed with the
  check's outcome. A wave's findings list is drawn from the merged file.
  Rationale: one list per pass, traceable after compaction; the severity
  and label rules keep a seat's BLOCKER, MAJOR or ask from being lowered
  by another's silence or lower stake, and the dispute path keeps the rule
  that the controller never drops a BLOCKER or MAJOR by itself, while a
  MINOR, which opens no wave, costs no dispute.
- **D6. Verdicts across seats.** Where seats differ, the strongest verdict
  any seat gives stands: for a lead, CONFIRMED, then RECOMMENDED, then
  LEFT; for another deferred item, PROMOTE, then FIX-IN-WAVE, then
  LEAVE-PARKED; a ruling any seat finds CONTRADICTED is a finding. Goal
  checks on the very-small lane that differ go to the close readout as a
  question. A missing verdict in the branch reviewer's report is handled
  as today; one in an extra seat's report is asked of that seat once where
  its host can resume it, and is otherwise absent, as a lost seat's
  verdicts are, named in the pass's ledger line. Rationale: in the item's
  first feature a lead the branch reviewer had ruled LEFT was confirmed by
  the other seat, so a pass's verdict is as strong as its strongest
  seat's; and an extra seat that cannot be resumed or replaced must not
  hold the review open, the stall D2 rules out.
- **D7. The pass's ledger line.** A full-scope pass with more than one seat
  gets a line once its seats have returned or been lost, under `## Progress`, on the very-small
  lane under `## Lane`, naming its seats, each lost one with what
  happened, each extra seat's absent verdicts (D6) and any change to the
  set (D1). A pass of one seat gets none, as today. Rationale: the close
  readout (D2) and a resumed controller read seat losses from the ledger,
  not from memory.
- **D8. What ends the review.** A pass ends the review when its merged
  list (its one report, for a pass of one seat) leaves no BLOCKER or
  MAJOR open, read as the loop reads one report today; the branch
  review's terminal pass is the pass that does, its seats including the
  branch-reviewer dispatch. Rationale: the ending rule stays the one the
  loop has; only its input becomes the pass's merged list.
- **D9. Records.** `docs/decisions/branch-review.md` records the decision
  and its evidence, leaving out the item's two passages that describe the
  maintainer's private setup and stance (the other host's quota, and how
  its proposed fixes are treated); `README.md`'s passage on a reviewer
  from the other model family says such a seat can also be asked for in
  the branch review's passes, attributing no recommendation to the
  maintainer; the backlog item is deleted, as resolved.

## Constraints & invariants

1. **Never proposed.** No text this feature ships has crucible propose, offer
   or add an extra seat; only the operator's instructions or request do.
2. **One pass, one seat set.** Every full-scope pass of a review dispatches
   every seat of the review's set, the first pass's unless the operator's
   word changed it; a seat missing from a pass is a recorded loss, never a
   choice the controller makes.
3. **A review with no extra seat runs as on the base.** Where the operator
   asks for none, the seats dispatched, their report names, the ledger
   lines, the readout items and what ends the review are what they are on
   the base; the branch reviewer's template may carry the D4 line.
4. **No BLOCKER or MAJOR is lowered or dropped by the merge.** A merged
   entry's severity is the highest any seat staked for it, until a ruling
   through Disputes says otherwise.
5. **Runtime-neutral skills.** Skill text names no host; host mechanics stay
   in the adapter pair (`AGENTS.md` § Authoring rules).

## Interfaces & boundaries

- **Report names** (read by the controller, finishing's record check and a
  resumed controller): `sdd/branch-review/pass-<k>.md` (the branch
  reviewer's, unchanged), `pass-<k>-s<n>.md` (extra seat `<n>`, numbered
  from 2), `pass-<k>-merged.md` (the controller's merge, written only for a
  pass with more than one returned report, carrying no controller-saved
  mark, being the controller's own file). A replaced seat takes `-r<R>`
  before `.md`, as the dispatch composition's § Shared-tree rules state.
  Stated in `skills/redteaming/references/formats.md` (its layout, and its
  list of the controller's own `sdd/` files that carry no mark) and
  `skills/subagent-driven-development/references/finish.md` (step 1).
- **A run with no report**: a seat's report path holds no file, or one
  with no `### Assessment` section, or the controller stopped the run at
  its dispatch reference's time limit.
- **A merged entry's origins** name each report and the issue's place in
  it, by its severity heading and its ordinal under that heading
  (`pass-3-s2.md MAJOR 2`): the branch reviewer's issues carry no id.
- **The pass's ledger line** (written by the loop, read by the close
  readout and a resumed controller): one line per pass of several seats,
  naming the pass number, its seats and each lost seat with what happened.
  Deferred to implementation: the line's exact form.
- **The status check**: a pass's seats are out at the same time and so are
  one window of `skills/subagent-driven-development/references/dispatch-composition.md`
  § Shared-tree rules; that section does not change.
- **The branch reviewer's template**: gains the D4 line; its card's
  `[REPORT_FILE]` slot names the per-seat report paths. The template and
  `agents/branch-reviewer.md` are generated from the template's source and
  the shared references it splices; the card is edited by hand (`AGENTS.md`
  § Authoring rules).

## Acceptance

1. A branch review whose operator asks for an extra seat has, in the
   skill's text, a dispatch of every seat at every full-scope pass, a
   report path per seat, the merge into one list, and an ending rule read
   from that list (D1, D3, D5, D8). Judged by review: prose fidelity.
2. A lost extra seat neither blocks the review's end nor goes unnoticed:
   the ledger line and the close readout carry it (D2, D7). Judged by
   review: prose fidelity.
3. The branch reviewer's template tells it other seats' reports are not
   its to read (D4), and the generated template and agent match their
   source. Standing test: `tests/` run of `tools/instrument_agents.py
   check`.
4. A branch review with no extra seat runs as on the base, the D4 line
   aside (invariant 3). Judged by review against the base: prose fidelity.
5. No shipped skill text names a host. Standing test: the claude-ism
   scanner.
6. The prose budget is raised by the words the feature adds and the total
   stays under `TOTAL_CAP`, or the operator has ruled. Standing test:
   `tests/test_prose_budget.py`.
7. `docs/backlog/branch-review-second-host-seat.md` is gone, and the
   decision record carries the decision with a `## Changes` line. One-time
   check: the file's absence, and the record's line, quoted in the task
   report.
8. The full suite passes. One-time check, quoted.

## Mechanism sketches

Advisory.

- The loop's text for several seats may live in a reference beside
  `SKILL.md` (say `skills/requesting-code-review/several-seats.md`), read
  only where a pass has more than one seat, with one sentence in § The
  branch-review loop pointing at it, so a review without an extra seat
  pays one sentence.
- The pass's ledger line might read `Branch review pass <k>: seats <ids>;
  lost: <id> — <what happened>` or `none`.
- The questions an extra seat raises join the ledger's `## Questions` as a
  pass's do, carrying the seat's id.

## Plan

### Goal

The branch-review loop supports a full-scope pass of several seats, as the
spec half states, and the records say why.

### Task dependency order

Task 1, then Task 2.

### File ownership + overlap census

| File | Task |
|---|---|
| `skills/requesting-code-review/SKILL.md` | 1 |
| any new reference beside it (mechanism sketch) | 1 |
| `skills/requesting-code-review/code-reviewer.source.md` | 1 |
| `skills/requesting-code-review/code-reviewer.slots.md` | 1 |
| `skills/requesting-code-review/code-reviewer.md` (generated) | 1 |
| `agents/branch-reviewer.md` (generated) | 1 |
| `skills/redteaming/references/formats.md` | 1 |
| `skills/subagent-driven-development/references/finish.md` | 1 |
| `skills/subagent-driven-development/references/very-small-lane.md` | 1 |
| `skills/subagent-driven-development/SKILL.md` (if the D6 marker places text there) | 1 |
| `tests/prose-budget.txt` | 1 |
| `docs/decisions/branch-review.md` | 2 |
| `README.md` | 2 |
| `docs/backlog/branch-review-second-host-seat.md` (deleted) | 2 |

No overlaps.

### Inter-task contracts

- Task 1 produces the report names, the merge file and the pass's ledger
  line as § Interfaces & boundaries states; Task 2's decision record cites
  the skill sections Task 1 writes them in, by their final headings.

### Acceptance mapping

| Criterion | Task | Check |
|---|---|---|
| 1, 2, 4 | 1 | review (prose fidelity) |
| 3 | 1 | standing: generator check |
| 5 | 1, 2 | standing: claude-ism scanner |
| 6 | 1 | standing: prose budget |
| 7 | 2 | one-time: file absence, record line |
| 8 | 1, 2 | one-time: suite run, quoted |

### Task 1: The loop for a pass of several seats

**Why.** Enacts D1 to D8 in the text agents read: the loop, the card and
template, the workspace layout, finishing's record check and close
readout, and the lane ledger.

**Files.** As the census rows for Task 1. Consumers found by search
(`git grep` for `pass-<k>`, `full-scope pass`, `terminal pass`):
`skills/requesting-code-review/SKILL.md` §§ The branch-review loop and
Dispatch the branch reviewer; `skills/requesting-code-review/code-reviewer.slots.md`
`[REPORT_FILE]`; `skills/redteaming/references/formats.md` layout;
`skills/subagent-driven-development/references/finish.md` step 1, step 2
(its list of the ledger sources the close readout is assembled from gains
the pass lines, D7), step 3 (a lost seat's rerun is loop activity, D2) and
step 5, whose full-scope pass after a conflict resolved by hand is a pass
like any other (invariant 2); `skills/redteaming/references/formats.md`'s
list of the controller's own unmarked `sdd/` files;
`skills/subagent-driven-development/SKILL.md` § Rules every route shares,
whose missing-verdict rule D6 makes an exception to;
`skills/subagent-driven-development/references/very-small-lane.md` § The
lane ledger. `skills/brainstorming/references/umbrella-children.md` and
`skills/subagent-driven-development/references/drift.md` name a full-scope
pass without its seats and need no edit.

**Contract.** Enacts D1 to D8; keeps invariants 1 to 5; produces the names
and line of § Interfaces & boundaries. Owns the spec marker "Deferred to
implementation: the line's exact form" (§ Interfaces & boundaries).
Deferred to implementation: whether the several-seat text lives in
`SKILL.md` or a reference beside it.
Deferred to implementation: whether D6's exception to the missing-verdict
rule is stated in the several-seat text alone or also beside that rule in
`skills/subagent-driven-development/SKILL.md`.

**Acceptance.**
- Happy: an operator instruction asking for a seat on another host yields,
  by the skill's text, both seats at every pass, two reports, one merged
  list, and the ending rule on that list.
- Edge: the extra seat lost at pass 1 and returned at pass 2; a pass whose
  only extra seat is lost, leaving one report (no merge file); a defect
  staked MAJOR by one seat and MINOR by the other; one seat labelling a
  defect `premise` that the other stakes MAJOR; an extra seat leaving a
  lead unruled; the operator asking at the close readout for a lost seat
  again; the operator adding a seat after pass 1.
- Error: a MAJOR of the seat on another host that does not hold against
  the files goes to Disputes; a MINOR that does not hold is listed with
  the check's outcome.
- Integration: generator check, claude-ism scanner and prose budget green;
  a review with no extra seat reads as on the base.

### Task 2: Records

**Why.** Records why the loop changed, tells the reader of `README.md` the
seat can be asked for in the branch review, and retires the backlog item
(D9).

**Files.** As the census rows for Task 2; inputs:
`.crucible/parallel-branch-review/brainstorm-decisions.md`,
`docs/backlog/branch-review-second-host-seat.md` (read before deleting).

**Contract.** Enacts D9. The decision record's Decision states the position
and points at Task 1's sections; its Why carries the evidence with the
item's two private passages left out; its `## Changes` gains a dated line.

**Acceptance.**
- Happy: the record states D1, D2, D5 and D8 and points at their skill
  sections; the backlog file is gone.
- Edge: the record carries no description of the maintainer's private
  setup or stance (`AGENTS.md` § No local context).
- Integration: full suite green.
