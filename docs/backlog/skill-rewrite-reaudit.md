# What the reads of real runs leave open, and recalibration

## Observation

- Two reads of one code project's runs are recorded in the records that
  hold each question: the re-audit of 2026-11-23, 36 features on crucible
  0.33.1, and the read of 2026-11-30, 12 sessions on 0.38.0-rc.1 to rc.3
  with crucible's own sessions of the same days. The second read's scope
  and limits are in `docs/decisions/fix-verification-and-merge.md`
  § Blind verification: one project, one operator, one reader a question,
  and classifications that are a reader's judgment.
- The second read reopens questions the maintainer has not ruled on:
  - The full-scope pass after every wave (`docs/decisions/branch-review.md`
    § An iterative loop with a floor and a cap): 1 of 24 later passes
    raised a MAJOR, one the first pass had missed; controllers flagged a
    full pass or round after a small change as costly 5 times, the
    operator once skipping the pass after a wave past the cap; and on the
    largest branch the third to sixth passes read part of the diff and
    relied on earlier passes for the rest.
  - The terminal pass's wait (`docs/decisions/spec-campaign.md` § Stop
    rule and cap): held in 6 of 10 campaigns, 31 hours in all, mostly
    with the operator absent; two of its six answers changed
    nothing in the artifact.
  - The ledger's questions (`docs/decisions/branch-review.md` § The
    ledger's questions): the condition reopening the exclusion's removal
    was met, later passes restating earlier passes' questions in 4
    features; the two that said so restated questions still open, and
    carried them to a disposition.
  - Process notes (`docs/decisions/operator-steering.md` § Process notes):
    the offer of the full list was taken none of the 19 times made, the
    reference behind it was never read, so no draft issue was offered,
    and most seats' remarks never reached the notes. The controller
    recommended cutting the unused parts; the maintainer: "On process
    notes, given what was highlighted (various flavours of oops, which
    are on priors unfruitful to fight), I wasn't inclined to look
    further, maybe I should eventually"; and, asked whether that was a
    ruling: "For now I'm unsure if "unused" in notes means in principle
    or incidentally". No ruling.
  - Record corrections: widening them is agreed in principle and has an
    item of its own (`record-corrections-wider.md`).
  - The calibrations (below).
- Neither read reached:
  - The routes on prose-only branches. Two such features of similar size
    were built back to back on crucible itself: the folded route took 27
    seat runs, the very-small lane 6, and none of the lane's three
    full-scope reads raised a BLOCKER or MAJOR. One pair settles nothing,
    and the folded feature changed review mechanics across routes while
    the lane's replaced no mechanism. No folded prose feature ran in the
    second read's window. Crucible's own 7 features then all ran on the
    lane, and 4 of their 17 full-scope reads raised a MAJOR, in 2 of
    them; one, forecast to overturn nothing, re-shaped the landing's
    merge, which every route builds on, while every reviewer answered the
    overturn question no. Still unanswered: what the folded feature's
    spec campaign found that a branch review would have missed, and
    whether the overturn question
    (`skills/subagent-driven-development/references/review-terms.md`
    § The arrangement questions), which asks how likely an overturn is,
    should also weigh what one costs where the branch is text.
  - Whether a reviewer who finds a lane note excluding something asked
    for raises it as a premise finding, which the lane passage's
    "mismatch" implies and the definition in
    `skills/redteaming/references/premise-asks.md` does not name: no
    reviewer found one in the second read's 29 lane passes.
  - A plan phase meeting a ruling between its readout and its terminal
    pass, which has no stated path: none in 6 plan phases, the readout
    going out with or after the pass in 5.
  - Whether the retirement of `[LOAD-BEARING]` marks
    (`docs/decisions/the-spec.md`, 2026-11-02) let a failure reach a
    later stage. Of the rest the re-audit left unexamined, snapshot
    blessing fired in neither read, and the containment test's
    exclusions fired in none of about 9 applications in the second; the
    waves' line counts the readout trace lost were measured from git,
    and whether their loss reached a later stage was not read.
  - Whether a stop was overturned after code
    (`campaign-early-stop-investigation.md`).
- The second read saw these, and nobody has ruled on them:
  - Controllers ruled alone on a committed lane note's binding text four
    times, and one edited the Intent after the handoff to execution
    (`docs/decisions/routes.md` § The very-small lane).
  - Controllers read answers as covering more than they said: engagement
    with a side question as a design's approval, and "Your call here",
    given on three decisions, as a go-ahead for a landing, which the
    controller then made; and in three sessions the confirmation that an
    umbrella's next child is not in flight elsewhere, which a skill
    prescribes asking for, was stated instead of asked.
  - The same `CONCLUSION-CHANGING` stop correction was met two ways, one
    controller running the further round without the decision ask the
    correction is (`docs/decisions/terminal-pass.md` § What the pass
    reports).
  - A rulings list that re-shaped a major mechanism passed its verifier,
    which checks landing; only the terminal pass saw the re-shape.
  - Recorded readouts were fuller than what the operator received in 5
    of 68, three of them never sent, and a second read passed a close
    lacking an ask the operator was sent
    (`docs/decisions/fix-verification-and-merge.md` § Readouts and the
    trace).
  - Three defects of one feature that the passes before them had missed
    were found by the controller's own runs on real data, which no
    reviewer may make, two of them at a process boundary the tests mock.
  - Process notes outlived their workspace in ways the rule does not
    provide for: the notes of four workspaces, and of one of crucible's
    own lanes, were copied outside them, and an item one controller gave
    the operator after its landing never reached the notes
    (`docs/decisions/operator-steering.md` § Process notes, which records
    no store beyond the workspace).
  - Notes written during finishing itself still go unread where its
    worktree removal takes the workspace, on a local merge or a confirmed
    discard: the reread SDD's Finish makes since 2026-12-02 comes before
    finishing (`skills/subagent-driven-development/references/finish.md`,
    step 6). On a local merge that reread's own line reaches the operator
    with no wait before the worktree goes, so its offer of the rest of the
    notes lapses in the same turn.
  - Seats' recurring tool frictions (a scratch script's import path,
    shell heredocs, duplicate waiters on one test run, a search tool
    finding nothing in the ignored workspace) mostly never reached a
    note.
- Crucible's calibrations (four or five seats in a large new spec's first
  round, the cap of four rounds, plan sizes) come from one project, and
  were meant to be re-derived before reuse elsewhere; the README says where
  they come from. The maintainer's estimate is that redteaming works, while
  the specific parameters are unclear. A/B runs on properly large tasks are
  too expensive: one run can burn about 5% of a weekly usage limit. The
  outcome review found no detectable difference
  (`docs/decisions/publication.md`), and a recount of campaign records left
  the cap unchanged (`campaign-early-stop-investigation.md`). The
  re-audit's campaigns seated two seats in round 1 in 10 of 23 and four or
  five in 10, ran one to four rounds, one reaching the cap, and planned 3
  to 14 tasks. The second read's 13 seated 2 to 5 seats on this host in
  round 1, with a seat on another host in each, ran one to four rounds,
  two reaching the cap, and planned 4 to 17 tasks: in both, what
  controllers chose, not what serves. Answering a controller's process
  notes, the maintainer: "yep, I believe normally the process converges
  in two rounds".

## Follow-up

- Each reopened question waits on the maintainer's ruling; record each
  ruling in the record that holds the question.
- Once runs reach what these did not, read them for those threads. Count
  seats from the transcripts themselves; take a seat's reply from the
  host's hand-back call, not the seat file's last message, and an
  operator's message typed while the controller works from its queued
  attachment, which digests have missed; recover records written through
  the shell from the transcripts' reads of them. Take figures from a
  report's tables, not its summary lines, report aggregate figures only
  for any project, and judge a session by its events' timestamps.
- From the same runs, read seat counts, rounds and plan sizes against the
  calibrations and re-derive what they support, labelling results from
  one project as one project's. A second project is better evidence, not
  a condition.
