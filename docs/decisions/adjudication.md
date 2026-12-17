# Adjudication

## Decision

**One dispute rule on every SDD route.** A finding is fixed or disputed,
never dropped. The implementer answers a finding it disputes NOT
CONFIRMED, with evidence, and edits nothing for it. The rule holds at
any wave, on the standard route, the folded lane and the very-small
lane, in the task loop and the branch review. An upheld finding
re-enters the loop, or after a task's third wave the operator ask, and
cannot be disputed again. A dismissed finding is closed by its ruling.
Every outcome is written under the ledger's `## Adjudication rulings`,
with its reason and the evidence or the adjudicator's report. A ruling
that touches binding content, what binds in the spec or its umbrellas
(`docs/decisions/the-spec.md`), or answers a literal-reading finding,
passes the containment test before the controller acts on it: a contained one the controller
records as its own ruling, and any other goes to the operator as a
decision ask, the finding open until the answer; on the very-small
lane, one changing the note's binding parts is the operator's
(`skills/redteaming/references/flip-paths.md` § The containment test).
A ruling adds no wave; a wave whose fix dispatch only disputes is still
a wave. Every ruling the controller makes, with its reason, and every
dismissed or parked BLOCKER or MAJOR reach the operator in the close
readout (`crucible:subagent-driven-development § Rules every route
shares`).

**Who rules.** The controller rules, with its evidence, on an
implementer's NOT CONFIRMED, a finding it judges wrong and a plan
conflict (is the plan or the work wrong?); a reviewer's finding that a
binding item's literal reading reaches a case its author did not
consider is such a plan conflict. A fresh adjudicator seat, on the
default role (`docs/decisions/model-roles-and-effort.md`), rules
instead on any of these that touches binding content or the Intent,
a literal-reading finding only where the controller concludes the
binding text itself must change, and on every dispute about
a diff the controller wrote: any commit it made itself, such as a task
it implemented inline, which its ledger line `Task <N>: inline`
records, or Finish's open items, and any very-small-lane diff; but on that
lane a MINOR or a lead is the controller's.
Its disputes go in batches, one wave's or those the controller raises
together; the seat builds the diff of each finding's review range
itself. The controller copies into its prompt the shared seat
reference's statements of what binds, of binding changes and of building the
diff (`skills/subagent-driven-development/references/seat-rules.md`
§ What binds, § Binding changes, § Building the diff), so the seat depends on
no read at startup and the controller's skill restates neither. A plan conflict that is a design
judgment goes to the operator as a decision ask. The contained
amendments the controller confirms, the plan phase's included, are
among its rulings in the ledger and the close readout. A finding that
both fails a verdict and conflicts with plan text is ruled first as a
plan conflict; if the plan stands, the verdict failure enters the loop.
The controller never parks a
BLOCKER or MAJOR on its own ruling: in the task loop a finding is
parked on the operator's answer after the third wave. A red suite at
Finish that the controller judges not the branch's is a dispute under
the same rule, and the red run goes to the operator with its ruling,
whoever made it: the operator's acceptance, not the ruling, lets
finishing proceed.

**Outside the loops.** The standalone branch review is not an SDD route:
the invoking agent handles its findings, and a disagreement that survives
its evidence goes to the operator (`crucible:receiving-review § Who
rules`).

## Why

### Upstream's rule and the first port

Upstream's controller adjudicates open findings itself, and only at the
breaker: "Adjudicate only at the cap. Adjudicating earlier to end a loop
is pre-judging with a different name." A finding that conflicts with plan
text is put to the human, and so is the pre-flight scan's batch of
conflicts (`superpowers/skills/subagent-driven-development/SKILL.md`).
Crucible's first design (2026-08-06) made plan conflicts the controller's
authority, since no step requires the operator to read a plan or code
(`docs/decisions/operator-steering.md`), with two guards: every rejected
BLOCKER or MAJOR stays visible to the operator with its ruling, and no
self-adjudication, a fresh adjudicator seat ruling on findings against a
diff the controller wrote. Ending a fix loop by adjudication stayed
cap-gated. (Basis: external; judgment, accepted by the maintainer.)

Crucible kept upstream's pre-flight scan, the controller reading the
plan once before Task 1 for tasks contradicting each other, the spec or
what binds, and ruling on each as a plan conflict. It went on
2026-11-02: conflicts that emerge from implementation are the review
loop's, as they already were. (Basis: the skill-text-rewrite umbrella's
D3, the controller's proposal on its audit's counts, accepted by the
maintainer.) The re-audit of 2026-11-23 (its scope and limits in
`docs/decisions/fix-verification-and-merge.md` § Blind verification) found
seven conflicts of a plan task with the tree or other plan text, three of
them reported BLOCKED by the implementer, and eight literal-reading findings
that patched or amended binding text, all caught inside the task loop by
the implementer or the task reviewer; none reached the branch review as a
plan conflict, and none cost a revert. (Basis: measured.)

### Disputes at any wave

With disputes heard only at the breaker, a wrong finding cost up to five
waves or landed as an edit made only to comply, while the very-small lane
had sent a contested finding to a fresh adjudicator at any wave since
2026-09-27. On 2026-10-07 that became the rule on every route, replacing
inline mode's guard and the lane's own rule, and the maintainer asked for
it to be part of that feature. An upheld finding cannot come back as a
dispute, and adjudication adds no wave, so the caps on a task's waves and
a branch's still terminate the loops. (Basis: judgment, accepted
by the maintainer.)

### Who rules

The controller holds the plan and the cross-task context a reviewer
lacks, which is why the plan-conflict ruling on others' work stays with
it; on its own diff it would be grading itself. The adjudicator runs on
the default role because its dismissals close findings without further
review. Rulings go to the ledger so a resumed controller rebuilds the open
set from it, and to the close readout so a ruling is never the last
anyone hears of a finding. (Basis: judgment, accepted by the maintainer,
2026-08-06 and 2026-10-07.) The readout lists every ruling the
controller made itself, as upstream's executing-plans lists its rulings
in its final message (v6.4.1): the ledger is deleted at Finish, so a
wrong ruling of the controller's is otherwise seen by no one. (Basis:
external, for upstream's list; judgment, accepted by the maintainer,
2026-10-27.)

Until 2026-10-28 every ruling that touched a [LOAD-BEARING] mark went
to the operator. With the spec read as a hypothesis
(`docs/decisions/the-spec.md`), a ruling that touches any binding
content passes the containment test instead, so the adjudicator marks
what touches binding content and the controller confirms what is
contained. A reviewer's finding that a binding item's
literal reading reaches a case its author did not consider is a plan
conflict, whether the binding text or the work is wrong; until
2026-11-02 the controller ruled on it, not sending it to the
adjudicator as an ordinary dispute, except on a diff it wrote (§ The
controller rules, with three independent reads), and has again
since 2026-11-19 (§ Literal-reading findings). Either seat's ruling on such a finding passes the
containment test whichever way it goes, since upholding the literal
reading changes no binding content and would otherwise go untested.
(Basis: judgment, accepted by the maintainer, 2026-10-28; judgment, a
branch review's proposal accepted by the maintainer, for testing the ruling.)

### The controller rules, with three independent reads

From 2026-10-07 every contested finding went to a fresh adjudicator,
and the controller ruled only on plan conflicts in diffs it did not
write. The skill-text-rewrite umbrella's audit found adjudication had
run 5 times and upheld nothing, and the controller's lean toward its own
position documented repeatedly in the terminal pass's record checks.
(Basis: measured.) Since 2026-11-02 the controller rules on a dispute with its
evidence, and the independent read stays where that lean would cost
most: a dispute touching binding content or the Intent (the umbrella's
D4), and one on a diff the controller wrote, since a ruling on its own
diff that only the close readout lists would be silent to an operator
who does not read diffs (the umbrella's D2). The `Task <N>: inline`
line keeps that trigger readable after a compaction. A plan conflict
is one of the disputes this sorts: one touching binding content or the
Intent goes to the adjudicator, a literal-reading finding only as
§ Literal-reading findings states, and the ruling still passes the
containment test; one
touching neither stays the controller's; one that is a design judgment
goes to the operator. The adjudicator's inputs point to the Deviations
paragraph, so no partial restatement of what binds can drop a clause.
A red suite judged not the branch's needs the operator's acceptance
whoever ruled, so the controller's ruling never lets finishing proceed
by itself. (Basis: the umbrella's D4, the controller's proposal
accepted by the maintainer; the read on the controller's own diff, the
controller's proposal accepted by the maintainer at this change's
brainstorm; for plan conflicts, the controller's ruling on a task
review's finding against a narrower first draft, read from the
umbrella's D4 and this change's spec.)

### On the lane, a MINOR or a lead is the controller's

Since 2026-12-17 a contested MINOR or lead on the very-small lane is the
controller's to rule on, with its evidence, and the close readout shows the
ruling; the adjudicator keeps the lane's BLOCKERs and MAJORs, and every
other route is as it was. On one lane a seat was spent dismissing a minor
that asked for an open item which would have been false. An undisputed
minor was already the controller's to leave, so a seat to dismiss one
guarded nothing. A lead confirmed as an intent gap, which opens a wave, is
among them: its dismissal is a ruling in the controller's own favour, and
the safeguard left is that the operator is shown it. The exception opens
the adjudicator's sentence: put at its end, 4 of 5 agents given the case on
paper read it as covering the last clause only and dispatched the seat; put
first, none of 5 did. The change was first written for every route; the
branch review found that this passed what the maintainer had approved.
(Basis: a single incident; judgment, the controller's proposal, accepted by
the maintainer.)

### Literal-reading findings

A read of sixteen sessions of one code project on crucible 0.33.x, over
twelve days, counted 16 adjudicator seats: 13 ruled on a literal-reading
finding, and 11 of those 13 dismissed it. Its script counted from a seat
index holding 640 of the window's 880 seats. The re-audit (§ Upstream's
rule and the first port), counting every seat over 36 features of the same
project, found 21 adjudicator seats giving 24 rulings, 18 of them
dismissals, and no ruling reversed; it did not recount which ruled on a
literal reading. Neither read can be reproduced from this repository, the
transcripts not being in it. (Basis: measured.)
Since 2026-11-19 the controller rules on such a finding with its evidence,
and its ruling passes the containment test as an adjudicator's does. Two
cases keep the fresh seat: a finding on a diff the controller wrote, as
every dispute about one does, and one where the controller concludes the
binding text itself must change, so a change to binding content still gets
an independent read. The branch reviewer checks every ruling of the task
loop against the final code, and a ruling made in the branch review, which
a later pass reads only where a wave follows, reaches the operator in the close readout with every
other ruling the controller made. The alternatives put were keeping the
rule, and the controller accepting such a finding with an adjudicator to
dismiss one. (Basis: judgment, the controller's recommendation among
those options, to which the maintainer answered "Agreed, unlikely to miss
anything substantive", read by the controller as choosing it; the two
cases' present wording the controller's, in the spec campaign.)

In the read of 2026-11-30 (its scope and limits in
`docs/decisions/fix-verification-and-merge.md` § Blind verification) no
adjudicator ran. Controllers ruled on 28 literal-reading findings, 22 in
the task loop and 6 in the branch review, and none was reversed by a
later pass or the operator, who confirmed three explicitly and met the
rest, listed in close readouts, with blanket answers. Three of the six
were on very-small-lane diffs, two of them written by the controller
itself; it upheld all three findings, so no dispute arose for an
adjudicator
(`docs/decisions/routes.md` § The very-small lane has its rulings on a
note's text). That counts
controllers' rulings on literal readings, the earlier figure
adjudicators' rulings on any dispute. In the campaigns every finding
framed as a literal reading of binding text was applied, not ruled on.
(Basis: measured.)

## Rejected

- **Adjudicating only at the cap**, upstream's rule: a wrong finding cost
  up to five waves or landed as an edit made only to comply (§ Why).
- **Every dispute to a fresh adjudicator**, the rule from 2026-10-07 to
  2026-11-02: the audit found it had run 5 times and upheld nothing, and
  the independent read stays where the controller's lean would cost most
  (§ Why).
- **Every literal-reading finding to a fresh adjudicator**, the rule from
  2026-11-02 to 2026-11-19: in a read of one code project's sessions, 11
  of 13 such rulings dismissed the finding (§ Why).
- **The controller ruling on findings against its own diff**, a MINOR or a
  lead on the very-small lane aside, or parking
  a BLOCKER or MAJOR on its own ruling: it would be grading itself, in a
  ruling silent to an operator who does not read diffs (§ Why).
- **Asking the operator which governs** on every plan conflict: only a
  design judgment, or a change to binding content the containment test
  does not find contained, reaches the operator (§ Why).
- **An operator ask for every ruling touching a mark**, the rule until
  2026-10-28: the containment test decides instead, the controller
  confirming what is contained (§ Why).
- **A pre-flight plan-conflict scan** before Task 1, the rule until
  2026-11-02: conflicts that emerge from implementation are the review
  loop's already (§ Why).

## Changes

- 2026-12-17: on the very-small lane the adjudicator rules only on a BLOCKER or MAJOR, a contested MINOR or lead being the controller's, shown in the close readout; because a lane spent a seat dismissing a minor the controller could have left unfixed without one (§ On the lane, a MINOR or a lead is the controller's).
- 2026-12-01: the outcome of the read of 2026-11-30 is recorded: controllers ruled on 28 literal-reading findings with no adjudicator running, and none was reversed. No position changes.
- 2026-11-23: the counts behind the literal-reading rule are qualified: the read of 2026-11-19 counted adjudicator seats on a partial index, and the re-audit, counting every seat, found 21 seats and 24 rulings, 18 of them dismissals, without recounting the literal-reading split; the rule stands. The retired pre-flight scan's target conflicts were all caught inside the task loop in the re-audit's runs.
- 2026-11-19: a literal-reading finding is the controller's to rule on, with its evidence and through the containment test; a fresh adjudicator rules on one only on a diff the controller wrote or where the controller concludes the binding text itself must change; because in a read of sixteen sessions of one code project, 13 of 16 adjudicator seats ruled on such a finding and 11 of those 13 dismissed it.
- 2026-11-03: the copied statement of what binds is the shared seat reference's one core section, § What binds, into which § What binds in a document and § What binds in a range merged.
- 2026-11-03: the adjudicator's prompt also carries § Binding changes, where the shared seat reference's grading of a range moved out of § What binds in a range.
- 2026-11-02: the adjudicator's prompt carries the shared seat
  reference's sections on what binds in a range and on building the
  diff, copied by the controller, in place of a pointer to SDD's
  Deviations paragraph and the diff procedure written out in SDD: one
  owner text for each, and no read at startup for a composed seat
  (judgment, accepted by the maintainer).
- 2026-11-02: a diff the controller wrote covers any commit it made
  itself, Finish's open items included, not only an inline task's and a
  lane diff; the branch review found the list, read as exhaustive, left
  the controller ruling on findings against its other commits.
- 2026-11-02: the pre-flight plan-conflict scan retired, with its
  rulings and the close readout's "pre-flight" plan conflicts; after the
  skill-text-rewrite umbrella's audit (§ Why).
- 2026-11-02: the controller rules on disputes with its evidence; a
  fresh adjudicator rules only where a dispute, a plan conflict
  included, touches binding content or the Intent (a literal-reading
  finding always does), or concerns a diff the controller wrote, which the new
  ledger line `Task <N>: inline` records; the adjudicator's inputs point
  to the Deviations paragraph instead of restating what binds; a red
  suite ruled not the branch's goes to the operator with its ruling,
  whoever made it, the operator's acceptance letting finishing proceed.
  The every-dispute-to-a-fresh-seat rule goes, and
  the Rejected bullet on parking now covers every route. After the
  skill-text-rewrite umbrella's audit (§ Why).
- 2026-11-02: the breaker retired: the controller no longer rules on
  consequences at the task-loop cap or parks a finding there, and a
  finding upheld after a task's third wave joins the operator ask that
  stops the task; after the skill-text-rewrite umbrella's audit found the
  breaker never ran (`docs/decisions/task-loop.md`).
- 2026-11-02: the containment rule's present-tense wording drops the
  words naming a mark beside binding content, since marks no longer exist and binding content is all
  it names. (Basis: judgment, accepted by the maintainer, in retiring
  marks.)
- 2026-10-28: testing a literal-reading ruling, accepted by the
  maintainer at the landing.
- 2026-10-28: a ruling on a literal-reading finding, the controller's or
  the adjudicator's, passes the containment test whichever way it goes,
  after a branch review found an upheld literal reading untested.
- 2026-10-28: a ruling touching any binding content, not only a mark,
  passes the containment test, a contained one becoming the controller's
  ruling and any other an operator ask; a reviewer's literal-reading
  finding is ruled on as a plan conflict.
- 2026-10-27: the close readout lists every ruling the controller
  made itself, not only dismissed or parked BLOCKER/MAJOR findings: the
  ledger is deleted at Finish, so the readout is the one place the
  operator can find a wrong ruling (after upstream's final message, at
  the v7.0.1 review).
- 2026-10-07: one dispute rule: NOT CONFIRMED answers and the
  controller's own disputes go in batches to a fresh adjudicator seat at
  any wave on every SDD route; the controller rules
  only on plan conflicts in diffs it did not write and on the breaker's
  consequences; rulings go to the ledger and the close readout.
