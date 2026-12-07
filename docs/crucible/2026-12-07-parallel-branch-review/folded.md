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
seat that writes no file, how two reports feed one wave, the ledger lines
and the wait, and one review ended on a pass run without the extra seat,
before it had converged (`docs/backlog/branch-review-second-host-seat.md`).

**Goal.** A full-scope pass may have several seats: the branch reviewer
and the extra seats the operator's instructions or request ask for. Each
pass runs the seats asked for at it, their reports stay independent, each
report feeds the loop as the branch reviewer's does, and the review ends
on a pass none of whose reports leaves a BLOCKER or MAJOR open.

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
- Host mechanics beyond one clause: starting a seat on another host, its
  30-minute wait and its controller-saved report are already in
  `skills/using-crucible/references/claude-code-dispatch.md`; this feature
  adds only that the seat is told its time limit (D8).

**Premise.** Recorded, not re-measured: the backlog item's observations of
two features (passes in which the extra seat raised the MAJORs the branch
reviewer did not, and a review ended by a pass run without it). The two
features' workspaces went with their worktrees; their session transcripts
exist outside this repository, and rereading them was judged not worth its
cost for figures the item already records.

**Break.** None: a branch review whose operator asks for no extra seat runs
as today, and its report names do not change.

## Decisions

All lightly held; none is firm.

- **D1. The pass's seats.** Each full-scope pass dispatches the branch
  reviewer and every extra seat, on either host, that the operator's
  instructions or request ask for at that pass; where they name no passes,
  at every pass. A pass lacks an asked-for seat only by its loss (D2) or by
  the operator's word, never by the controller's choice. Rationale: the
  item's failure was a review ended by a pass that lacked a seat the
  earlier passes had; the instruction itself is the seat set, read afresh
  at each pass as the spec campaign reads it each round, so crucible keeps
  no set of its own. The controller proposed a mechanism for any number of
  seats on any host, generalizing the operator's wish for fully parallel
  review, and the operator accepted it, one extra seat on the other host
  being what is expected in practice.
- **D2. A lost extra seat.** An extra seat owes the pass nothing: a
  verdict it leaves out is not a missing one, and whatever its report
  holds is taken. It is lost when its run yields no complete report (§
  Interfaces & boundaries); a lost extra seat, on either host, is not
  replaced, what it wrote is still taken, and the pass may end the review
  without it. Where the pass that ends the review lacks a seat asked for at
  it or had by an earlier pass, the close readout says so, and the
  operator's answer may ask for that seat: it then reads the branch at its
  current head, and its findings feed the loop as any pass's do. A lost
  branch-reviewer seat is replaced as today. Rationale: the operator's
  ruling, choosing this over a pass that cannot end the review until the
  seat returns; a usage limit on the other host is an expected trade-off,
  and one lasting days could stall a landing. A seat on this host is not
  replaced either, since the pass is complete without it and running it
  again is the operator's word. The completeness test keeps a fragment
  from passing for a clean report: the loss stays visible rather than
  silent.
- **D3. One card, a report per seat.** The controller fills the branch
  reviewer's card once; every seat of the pass takes it, differing only in
  its report path and scratch directory. The branch reviewer's report keeps
  its name, `sdd/branch-review/pass-<k>.md`; extra seat `<n>` reports to
  `sdd/branch-review/pass-<k>-s<n>.md`, the extra seats numbered from 2 in
  the order the operator's instructions name them, each keeping its number
  in every pass. A seat whose dispatch says its final message is its report
  (a seat on another host) gives the full report as that message, card and
  template agreeing with its dispatch. Rationale: the dispatch composition
  already fills a card per seat; an unchanged name for the branch
  reviewer's report leaves every reader of it as it is; a stable number
  lets a later pass and the ledger name the seat a pass lacks; and a card
  or template telling a seat on another host to reply with only its
  verdict and path would leave its saved report empty.
- **D4. Independent reads.** No seat of a pass reads another seat's report
  of that pass, and no two seats of a pass share a working path; the
  branch reviewer's template says other seats' reports may appear beside
  its own and are not its to read. Rationale: one controller's branch
  reviewer twice flagged the other seat's in-progress report as
  unexplained; a seat that reads another's findings is no longer a second
  opinion; and two seats adding the template's throwaway worktree for one
  revision would name the same path.
- **D5. Reports add.** The controller takes each extra seat's report as it
  takes the branch reviewer's: each finding, label, verdict and question
  by itself, at its seat's severity and from its seat's file. Nothing in
  one report lowers, closes or answers anything in another; a finding
  reaches a wave's findings list with its own report file as its source,
  and is confirmed or answered NOT CONFIRMED by the fix implementer, and
  disputed, as any finding is. Rationale: nothing the loop does with a
  report subtracts (a finding opens or rides a wave, a confirmed lead is a
  finding in its seat's report, a label routes its own finding), so taking
  each report as one is taken today gives a seat's strongest stake its
  effect with no merge rules. Another host's findings get the checks any
  finding gets and no extra one: one reaching a wave is confirmed or
  answered NOT CONFIRMED by its fixer (on the very-small lane, the
  controller as fixer), and one reaching the operator as a decision ask
  carries the evidence every decision ask's claims owe. The operator's
  ruling, accepting this over the controller's merge into one list and its
  check of another host's findings (fresh look 1).
- **D6. What ends the review.** A full-scope pass ends the review when no
  report of it leaves a BLOCKER or MAJOR open, read as the loop reads one
  report today; that pass is the branch review's terminal pass. Rationale:
  the ending rule stays the loop's own; only its input widens to every
  report of the pass.
- **D7. The ledger line.** A pass that lacks a seat asked for at it, or one
  an earlier pass had, gets one line naming the pass, the seat and why
  (lost, with what happened; the instructions' scope; the operator's word),
  under `## Progress`, on the very-small lane under `## Lane`, written once
  the pass's seats have returned or been lost, before any wave it opens. Other passes
  get none, as today. Rationale: the close readout (D2) and a resumed
  controller read a pass's missing seat from the ledger, not from memory;
  the report files show which seats a pass had.
- **D8. The time limit, told.** Every seat on another host, in a branch
  review or a spec campaign, is told in its dispatch the time limit at
  which its controller stops it. Rationale: the item's seats were
  time-boxed by their brief and returned reports; a seat not told reads a
  large branch at its own pace and is cut off with no report, a loss on
  every large branch; the adapter's one entry serves both phases, and a
  campaign seat gains the same budget. The operator's ruling, accepting
  this clause over keeping the adapter untouched, with the limit staying
  30 minutes.
- **D9. Records.** `docs/decisions/branch-review.md` records the decision
  and its evidence, leaving out the item's two passages that describe the
  maintainer's private setup and stance (the other host's quota, and how
  its proposed fixes are treated), and notes that reviews with an extra
  seat reach the cap of three waves sooner, the operator's answer at the
  cap being what may open a fourth; `README.md`'s passage on a reviewer
  from the other model family says such a seat can also be asked for in
  the branch review's passes, attributing no recommendation to the
  maintainer, and scopes its claim that crucible checks each of the seat's
  findings against the files to the redteam, the branch review's check
  being its fixer's (D5); the backlog item is deleted, as resolved.

## Constraints & invariants

1. **Never proposed.** No text this feature ships has crucible propose, offer
   or add an extra seat; only the operator's instructions or request do.
2. **Seats as asked.** Each full-scope pass dispatches every extra seat the
   operator's instructions or request ask for at it; a pass lacks one only
   by its loss or the operator's word, never by the controller's choice,
   and the lack is recorded.
3. **A review with no extra seat runs as on the base.** Where the operator
   asks for none, the seats dispatched, their report names, the ledger
   lines, the readout items and what ends the review are what they are on
   the base; the branch reviewer's template may carry what several seats
   need (D4).
4. **Reports add.** Nothing in one seat's report lowers, closes or answers
   anything in another's.
5. **Runtime-neutral skills.** Skill text names no host; host mechanics stay
   in the adapter pair (`AGENTS.md` § Authoring rules).

## Interfaces & boundaries

- **Report names** (read by the controller, finishing's record check and a
  resumed controller): `sdd/branch-review/pass-<k>.md` (the branch
  reviewer's, unchanged) and `pass-<k>-s<n>.md` (extra seat `<n>`,
  numbered from 2, its number kept across passes, D3). A seat the operator
  asks for after the close readout reports to its name for the pass that
  ended the review. Any seat whose name already holds a file (a
  replacement, or a seat asked for after its loss) takes `-r<R>` before
  `.md`, the first file staying as the record, as the dispatch
  composition's § Shared-tree rules state. Stated
  in `skills/redteaming/references/formats.md` (layout) and
  `skills/subagent-driven-development/references/finish.md` (step 1).
- **A complete report** (read by the controller for D2): the seat's report
  file exists, after the dispatch composition's item 5 recovery where the
  seat's host can resume it, and holds the template's final section,
  `### Assessment`; a run stopped at its dispatch reference's time limit
  has none.
- **The ledger line** (written by the loop, read by the close readout and a
  resumed controller): the pass, the seat it lacks, and why.
  Deferred to implementation: the line's exact form.
- **The status check**: a pass's seats are out at the same time and so are
  one window of `skills/subagent-driven-development/references/dispatch-composition.md`
  § Shared-tree rules; that section does not change.
- **The branch reviewer's template and card**: the template gains the D4
  line and a working path unique to its seat, and its closing reply
  instruction yields to a dispatch saying the final message is the report
  (D3); the card's `[REPORT_FILE]` slot names the per-seat report paths and
  its `[MANDATE_REMINDER]` the final-message form (D3). The template and `agents/branch-reviewer.md` are
  generated from the template's source and the shared references it
  splices; the card is edited by hand (`AGENTS.md` § Authoring rules).
- **The adapter's seat on another host**: its dispatch tells the seat its
  time limit (D8), in `skills/using-crucible/references/claude-code-dispatch.md`.

## Acceptance

1. A branch review whose operator asks for an extra seat has, in the
   skill's text, a dispatch of that seat at each full-scope pass asked
   for, a report path per seat, each report feeding the loop as the branch
   reviewer's does, and an ending rule over every report of the pass (D1,
   D3, D5, D6). Judged by review: prose fidelity.
2. A lost extra seat neither blocks the review's end nor goes unnoticed:
   the ledger line and the close readout carry it (D2, D7). Judged by
   review: prose fidelity.
3. The branch reviewer's template tells it other seats' reports are not
   its to read, gives it a working path of its own (D4) and lets a
   dispatch make its final message the report (D3): judged by review,
   prose fidelity. The generated template and agent match their source:
   standing test, the suite's run of `tools/instrument_agents.py check`.
4. A branch review with no extra seat runs as on the base, the template's
   D4 text aside (invariant 3). Judged by review against the base: prose
   fidelity.
5. No shipped skill text names a host. Standing test: the claude-ism
   scanner.
6. The prose budget is raised by the words the feature adds and the total
   stays under `TOTAL_CAP`, raised by at most 150 words where the feature
   needs them, by the operator's ruling of 2026-12-07. Standing test:
   `tests/test_prose_budget.py`.
7. `docs/backlog/branch-review-second-host-seat.md` is gone, and the
   decision record carries the decision with a `## Changes` line. One-time
   check: the file's absence, and the record's line, quoted in the task
   report.
8. The full suite passes. One-time check, quoted.

## Mechanism sketches

Advisory.

- The several-seat text may live in a reference beside `SKILL.md`, read
  only where an extra seat is asked for, with one sentence in § The
  branch-review loop pointing at it, so a review without one pays one
  sentence. A draft of the whole rule came to about 210 words.
- The ledger line might read `Branch review pass <k>: without seat <n> —
  <why>`.
- An extra seat's questions join the ledger's `## Questions` as the
  branch reviewer's do, carrying the seat's report name.
- A seat's throwaway worktree might sit under its scratch directory, or
  carry the seat's report name in its path.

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
| `skills/subagent-driven-development/SKILL.md` (if the D2 marker places text there) | 1 |
| `skills/using-crucible/references/claude-code-dispatch.md` | 1 |
| `tests/prose-budget.txt` | 1 |
| `tests/test_prose_budget.py` (only if `TOTAL_CAP` is raised) | 1 |
| `docs/decisions/branch-review.md` | 2 |
| `README.md` | 2 |
| `docs/backlog/branch-review-second-host-seat.md` (deleted) | 2 |

No overlaps.

### Inter-task contracts

- Task 1 produces the report names and the ledger line as § Interfaces &
  boundaries states; Task 2's decision record cites the skill sections
  Task 1 writes them in, by their final headings.

### Acceptance mapping

| Criterion | Task | Check |
|---|---|---|
| 1, 2, 4 | 1 | review (prose fidelity) |
| 3 | 1 | review (prose fidelity) and standing: generator check |
| 5 | 1, 2 | standing: claude-ism scanner |
| 6 | 1 | standing: prose budget |
| 7 | 2 | one-time: file absence, record line |
| 8 | 1, 2 | one-time: suite run, quoted |

### Task 1: The loop for a pass of several seats

**Why.** Enacts D1 to D8 in the text agents read: the loop, the card and
template, the workspace layout, finishing's record check and close
readout, the lane ledger and the adapter's clause.

**Files.** As the census rows for Task 1. Consumers found by search
(`git grep` for `pass-<k>`, `full-scope pass`, `terminal pass`,
`missing a verdict`): `skills/requesting-code-review/SKILL.md` §§ The
branch-review loop and Dispatch the branch reviewer;
`skills/requesting-code-review/code-reviewer.slots.md` `[REPORT_FILE]` and
`[MANDATE_REMINDER]`; `skills/requesting-code-review/code-reviewer.source.md`, its throwaway
worktree line (after the Read-only seats splice), its closing reply
instruction (before the report structure, D3) and the D4 line; `skills/redteaming/references/formats.md`
layout; `skills/subagent-driven-development/references/finish.md` step 1,
step 2 (its list of the ledger sources the close readout is assembled from
gains the D7 lines), step 3 (a seat asked for after the close readout is
loop activity, D2) and step 5, whose full-scope pass after a conflict
resolved by hand is a pass like any other (invariant 2);
`skills/subagent-driven-development/SKILL.md` § Rules every route shares,
whose missing-verdict rule an extra seat's report is exempt from (D2);
`skills/subagent-driven-development/references/very-small-lane.md` § The
lane ledger; `skills/using-crucible/references/claude-code-dispatch.md`
**Seat on another host** (D8). `skills/brainstorming/references/umbrella-children.md`
and `skills/subagent-driven-development/references/drift.md` name a
full-scope pass without its seats and need no edit.

**Contract.** Enacts D1 to D8; keeps invariants 1 to 5; produces the names
and line of § Interfaces & boundaries. Owns the spec marker "Deferred to
implementation: the line's exact form" (§ Interfaces & boundaries).
Deferred to implementation: whether the several-seat text lives in
`SKILL.md` or a reference beside it.
Deferred to implementation: whether D2's exemption from the
missing-verdict rule is stated in the several-seat text alone or also
beside that rule in `skills/subagent-driven-development/SKILL.md`.
Deferred to implementation: how a seat's throwaway worktree path is made
its own (D4).
Where the added text passes the 342 words of headroom, raise `TOTAL_CAP`
by the overrun, up to 150 words, its commit body quoting the operator's
ruling of 2026-12-07 ("OK on both counts", on that proposal); beyond 150,
stop and ask.

**Acceptance.**
- Happy: an operator instruction asking for a seat on another host yields,
  by the skill's text, both seats at every pass, two reports each feeding
  the loop, and the ending rule over both.
- Edge: the extra seat lost at pass 1 and returned at pass 2; a pass whose
  only extra seat is lost; one defect staked MAJOR by one seat and MINOR
  by the other (the MAJOR opens the wave); one seat labelling a defect
  `premise` that the other stakes MAJOR (both route, each by itself); an
  extra seat leaving a lead unruled (not a missing verdict); an
  instruction asking for the extra seat at the first pass only; the
  operator asking at the close readout for a lost seat; a report on disk
  without its final section (the seat lost, what it wrote taken); a seat
  on another host whose reply is only a verdict line (lost).
- Error: an extra seat's MAJOR that does not hold is answered NOT
  CONFIRMED by the fix implementer and goes to Disputes.
- Integration: generator check, claude-ism scanner and prose budget green;
  a review with no extra seat reads as on the base.

### Task 2: Records

**Why.** Records why the loop changed, tells the reader of `README.md` the
seat can be asked for in the branch review, and retires the backlog item
(D9).

**Files.** As the census rows for Task 2; inputs:
`.crucible/parallel-branch-review/brainstorm-decisions.md`,
`.crucible/parallel-branch-review/fresh-look-1.md`,
`docs/backlog/branch-review-second-host-seat.md` (read before deleting).

**Contract.** Enacts D9. The decision record's Decision states the position
and points at Task 1's sections; its Why carries the evidence with the
item's two private passages left out, the merge design set aside and why;
its `## Changes` gains a dated line.

**Acceptance.**
- Happy: the record states D1, D2, D5 and D6 and points at their skill
  sections; the backlog file is gone.
- Edge: the record carries no description of the maintainer's private
  setup or stance (`AGENTS.md` § No local context); README's claim that
  each of the seat's findings is checked against the files is scoped to
  the redteam.
- Error: a sentence of the record or README that has crucible propose or
  offer an extra seat (invariant 1) is a defect the task's review catches.
- Integration: full suite green.
