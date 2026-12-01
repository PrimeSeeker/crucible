Lane: very-small (operator-confirmed 2026-12-01)

# The read of the runs on 0.38, recorded

## Intent

The re-audit of 2026-11-23 read runs on crucible 0.33.1 and left a second
read owed: once features of real code had run on 0.38 or later, what did
the changes made since 0.33.1 do (`docs/backlog/skill-rewrite-reaudit.md`,
on the base). That read ran on 2026-11-30. This change records what it
found and what the maintainer said of it, and changes no skill text.

1. **Results go into the decision records**, each into the record that
   holds its question, as measured outcomes with their limits, beside the
   earlier read's figure where there is one. No position changes: the
   maintainer has ruled on none of the questions the read reopens.
2. **The backlog holds what stays open.** The re-audit item shrinks to the
   questions these runs could not answer, with what the read saw and
   nobody ruled on. The maintainer agreed in principle to widening record
   corrections: that takes an item of its own, with the counts behind it,
   and is not built here. Other observations join the items that already
   cover them.

Outcomes the reviewer judges, since no check can:

- Every figure is an aggregate. Nothing names the project the runs came
  from, its domain, its features or its content.
- Each result states its limits where it is recorded or by pointing at
  them: one project, one operator, twelve sessions, crucible 0.38.0-rc.1
  to rc.3, one reader a question, and classifications that are a reader's
  judgment. Where a figure is set beside the earlier read's and the two
  count different units, the record says so.
- A result is stated as strongly as its count supports and no more. A
  question the runs did not reach is recorded as not observed, not as
  holding. A difference between sessions whose controllers ran different
  models is reported with what else differed between them, and explained
  by none of it.
- A statement of what the maintainer said is theirs: quoted, or attributed
  as an agent's reading. An agreement in principle is not recorded as a
  ruling that changes a position.
- A record states its position and how it was learned; it does not restate
  procedure, and it grows by sentences, not by a section per result.

Premise, measured: the read covered the transcripts of 12 sessions of one
code project between 2026-11-23 and 2026-11-29, 530 dispatched seats, all
on crucible 0.38.0-rc.1 to rc.3, and five sessions on crucible's own
repository in the same days, 40 seats, by six reader seats on the default
role; a seat on another host recounted the branch-review passes and
matched the reader's counts of passes, BLOCKERs and MAJORs, not of
minors. Half the code project's
sessions ran a controller on the alternate role's model, and the readers
split their figures by it; the earlier read's sessions ran both models
too, and its figures were not split. The controller checked the table sums
behind the headline figures of four of the six reports, and three single
claims against the transcripts or the seats' own reports; everything else
is one reader's reading. The
figures cannot be reproduced from this repository: the transcripts are not
in it.

Break: none.

## Change list

- `docs/decisions/operator-steering.md`: what was put to the operator and
  what controllers decided alone; what process notes did.
- `docs/decisions/branch-review.md`: passes and waves, what later passes
  found, record corrections made after a review, the ledger's questions
  re-raised, later passes that read part of a large branch, conflicts
  resolved by hand that landed unread.
- `docs/decisions/terminal-pass.md`: the record check's corrections, the
  pass's findings, the wait for the operator's answers, rulings after the
  pass's dispatch.
- `docs/decisions/spec-campaign.md`: seats, rounds and the cap in these
  runs; what later rounds found and where it sat; the stop bases the
  terminal pass flagged.
- `docs/decisions/fix-verification-and-merge.md`: the path for a ruling
  after the last round and its verifier; recorded readouts against the
  messages delivered; the blind verifier's runs.
- `docs/decisions/routes.md`: the routes chosen; lane notes against the
  designs approved; the lane that outgrew itself; that no new prose
  feature on a campaign preset ran.
- `docs/decisions/task-loop.md`: task reviews, implementer statuses, the
  `Review: branch only` mark after its rule changed, snapshot blessing.
- `docs/decisions/adjudication.md`: literal-reading rulings and their
  reversals.
- `docs/decisions/instruments.md`, `docs/decisions/evidence-and-findings.md`,
  `docs/decisions/the-spec.md`, `docs/decisions/model-roles-and-effort.md`,
  `docs/decisions/shared-tree.md`: the outcome of the question each holds
  (seats' remarks on the report file; the goal check and the request; fresh
  looks; reviewers writing to the repository), a sentence or two, where
  the read has one.
- `docs/backlog/skill-rewrite-reaudit.md`: rewritten to what stays open.
- `docs/backlog/record-corrections-wider.md`: new.
- `docs/backlog/review-seat-report-write.md`,
  `docs/backlog/campaign-early-stop-investigation.md`,
  `docs/backlog/landing-text-at-the-cap.md`,
  `docs/backlog/prose-compaction-owed.md`: what the read adds to each.
- A `## Changes` line in each record whose reasoning changes.

## Acceptance

1. `python -m pytest tests/` passes.
2. `git diff --name-only master...HEAD` lists only paths under `docs/`.
3. `git ls-files docs/backlog/record-corrections-wider.md` prints the path.
4. `git diff --name-only master...HEAD -- docs/crucible` lists only
   `docs/crucible/2026-12-01-second-reaudit-results/note.md`.
5. For each of `operator-steering`, `branch-review`, `terminal-pass`,
   `spec-campaign`, `fix-verification-and-merge`, `routes`, `task-loop` and
   `adjudication`, `git diff master...HEAD -- docs/decisions/<name>.md`
   adds a line beginning `- 2026-12-01:`.

## Out of scope

- Any change to skill text, templates, tests, tools or versions.
- The frozen feature folders: their figures stay as written.
- Widening record corrections, and acting on anything else the backlog
  items observe.
- A ruling on any question the read reopens: the full-scope pass after a
  wave, the terminal pass's wait, the calibrations, process notes.
- The questions these runs did not reach; they stay in the re-audit item.
