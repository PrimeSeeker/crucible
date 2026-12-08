# Evidence and findings

## Decision

**Finding hygiene.** Panel seats, the terminal pass and the execution reviewers stake a severity on each finding, and every finding carries its evidence and a location; a BLOCKER without evidence is a question in the spec campaign, the plan phase and the task and branch reviews, and the re-reviewer cites file:line for its verdicts and any new breakage (`skills/subagent-driven-development/references/seat-rules.md` § Findings, § Location; for the re-reviewer, `skills/subagent-driven-development/re-review-prompt.md` § Finding Verdicts). In the spec campaign and the plan phase a code-shaped claim in a finding carries a run transcript or the tag `UNVERIFIED`, and an `UNVERIFIED` finding never enters a fix list as it stands (`skills/redteaming/seat-prompt.md`; `crucible:redteaming § Merge and finding hygiene`); the task reviewer, the re-reviewer and the branch reviewer do not use the tag. Improvements and style are not findings, and the execution reviewers raise no formatting that no repo tool enforces (`skills/subagent-driven-development/references/seat-rules.md` § Questions, § Formatting).

**Premise findings.** A redteam seat, the terminal pass, the branch reviewer, an umbrella's closing-review seat or an implementer may claim, with evidence, that one of three things is wrong: the request, what the Intent asks for, or a firm decision, the finding carrying the label `premise` (`skills/subagent-driven-development/references/seat-rules.md` § Premise findings and § Binding changes). Every other decision, whoever proposed it, is lightly held, and no rule routes on who proposed a decision. Any other binding item shown wrong keeps its own route, and an execution reviewer's `literal-reading` finding its own label, since it questions an application, not the premise (the reviewer templates' `literal-reading` lines). A task reviewer raises none: its doubt about a premise is a question (`skills/subagent-driven-development/task-reviewer-prompt.md`). Every premise finding goes to the operator as a decision ask with a recommendation. It is an open decision ask, not an open BLOCKER or MAJOR: it holds no gate and no stop, opens no fix wave and consumes no cap, the readouts carry it until it is ruled, and work goes on while it is open (`skills/redteaming/references/premise-asks.md` § Premise findings; `docs/decisions/spec-campaign.md`).

**The goal check.** Before reading the Intent, each seat of a spec campaign's round 1 and, on the very-small lane, the branch reviewer restate in one sentence the goal that the request file asks for (`docs/decisions/the-spec.md`), then compare it with the Intent: a mismatch the seat can stand behind is a premise finding, a vaguer one a question. Later rounds' seats and plan-phase seats run no goal check, their card's `goal-check` selector set off, and keep the request among their inputs; the one exception is the round a degraded round 1 none of whose seats returned hands it on to (`docs/decisions/spec-campaign.md`). Off the lane the branch reviewer runs none, the passages its card's `lane` selector keys left out, and keeps the request among its inputs; on the lane it runs it with the note's Intent and Out of scope (`docs/decisions/routes.md`; `skills/requesting-code-review/very-small-lane-review.md`; `skills/subagent-driven-development/references/seat-rules.md` § The goal check).

**Questions.** Redteam seats, the task reviewer, the branch reviewer, the implementer and an umbrella's closing-review seats each have a `Questions` section for anything material they could not stake as a finding, with no severity (`skills/subagent-driven-development/references/seat-rules.md` § Questions). Nothing in it is dropped unrecorded: a redteam seat's item gets a disposition in the round record, a task reviewer's or an implementer's becomes a lead the branch reviewer rules on (`docs/decisions/branch-review.md`), the branch reviewer's own go under the ledger's `## Questions`, and a closing-review seat's is listed in the closing review's readout (`skills/brainstorming/references/umbrellas.md` § Closing review). A redteam seat's question that doubts the request, what the Intent asks for or a firm decision is always carried to the readout, since the operator settles such a doubt and the controller is the Intent's author, and the readout states it in plain words and then quotes it verbatim, as it does every question it carries. An improvement the controller adopts is a lightly held change it names in the readout, and rides the next fix wave; it never opens a wave by itself, the branch review's one cleanup wave aside (`docs/decisions/branch-review.md`), and the controller never applies one itself outside the very-small lane (`crucible:redteaming § Merge and finding hygiene`; `crucible:requesting-code-review § The branch-review loop`; `crucible:subagent-driven-development § What a report voices`).

**Evidence on the author's side.** Whoever writes the text under review carries the seats' rule: a spec's author checks each claim as it is written or tags it `UNVERIFIED` (`crucible:brainstorming § Spec contract`; `crucible:brainstorming § Spec self-review`); a plan's author reads every signature, format and pin from the code (`crucible:writing-plans § Self-review`); the controller's records, readouts and decision asks show the evidence for each code-shaped claim or carry the tag (`crucible:redteaming § Merge and finding hygiene`); and the implementer's report does the same (`skills/subagent-driven-development/implementer-prompt.md` § Report Format). Before a fix list freezes, each item names every artifact site restating the content it changes and, where it adds or changes a rule, each site brainstorming's consumer sweep and trace find. Every spec-campaign and plan-phase fix list takes the trace; execution's waves answer it with a fix report's reach (`docs/decisions/task-loop.md` § A fix's reach). A fix landing at fewer sites than its item names has not landed (`crucible:redteaming § Fix application and blind verification`). `UNVERIFIED` is the one marker; it tags a claim and never admits a finding to a fix list.

**Evidence before claims.** Before saying work is complete, fixed or passing, an agent runs the check that shows it and reports what its output said (`crucible:using-crucible § The Rule`). Where a fix item's substance is a predicate, the controller runs it before recording the item applied, and a check of a state not yet reached must fail on today's tree (`crucible:redteaming § Fix application and blind verification`). The implementer quotes each test result from the run's own output, and until that output is read the outcome is unknown (`skills/subagent-driven-development/implementer-prompt.md` § Tests: Test-First, Evidence Before Done). The task reviewer takes that reported output as given; which seats run the full suite is stated in `docs/decisions/spec-campaign.md`.

**What the requirements leave unsaid.** The execution reviewers read the requirements' silence as no permission: a failure on an input they imply but never name is a defect, graded by its effect on a reasonable person using the software (`skills/subagent-driven-development/references/seat-rules.md` § Silence is not permission). A redteam seat, the terminal pass, the branch reviewer and an umbrella's closing-review seats report a consequential choice the artifact takes for granted with no decision recording it, for the branch reviewer one the code makes, and a binding item that is itself wrong; the task reviewer and the implementer do not read that section (`skills/subagent-driven-development/references/seat-rules.md` § Binding items and unrecorded choices). The implementer's test evidence names every failing test, whether its change caused it or not (`skills/subagent-driven-development/implementer-prompt.md` § Report Format), and the task reviewer and the re-reviewer re-read evidence that looks truncated before reporting it missing (`skills/subagent-driven-development/references/seat-rules.md` § Review evidence).

**A new use of an existing operation.** Where the work under review adds a use of an existing operation that asks more of its user than its signature states, or accepts a residual relying on one, the task reviewer, the branch reviewer and the redteam seat read the operation and what its user is shown, beyond the inputs their dispatch enumerates, and check the use against what it requires of its user (`skills/subagent-driven-development/references/seat-rules.md` § A new use of an existing operation). The implementer, the terminal pass and the re-reviewer do not take the section.

## Why

### Review that holds without a human reader

No step requires the operator to read code or a diff
(`docs/decisions/operator-steering.md`), so human review is not the
backstop and crucible's review has to hold on its own: claims are run,
not read, fixes are verified blind, and severities are staked
(2026-08-06). In "FactReview: Evidence-Grounded Peer Review with
Execution-Based Claim Verification", removing execution evidence changed
17.0% of claim statuses, more than removing any other single evidence
source (https://arxiv.org/abs/2604.04074). (Basis: judgment, accepted by
the maintainer; external.)

Improvements and style were ruled out of findings on 2026-08-06, with
the adversarial reviewer stance: the hunt is bounded by finding
hygiene, not by softening. Upstream's reviewer filed code style and
optimization under Minor and asked for strengths and recommendations
(`superpowers/skills/requesting-code-review/code-reviewer.md`). The
maintainer called the rule probably suboptimal (2026-10-20), and asked
for "more proactivity throughout the process? I believe we disallowed
improvement suggestions" (2026-10-28). Improvements stayed out of
findings, which cost a fix wave, and share the `Questions` section with
doubts, an adopted one riding a wave that something else opened: an
agent's proposal, which the maintainer accepted. (Basis: judgment,
accepted by the maintainer, for the 2026-08-06 rule and the shared
section; external, for upstream; the maintainer's preference, for
reopening it.)

An adopted improvement then rode a branch-review fix wave "as one of its
findings", while the fixer's contract is to confirm a defect before
editing and answer each finding fixed or NOT CONFIRMED: an improvement
has no defect, so a fixer that declined it could only dispute it to the
adjudicator (the audit below, at MINOR). Since 2026-10-30 an
improvement, an operator's ruling and requested work ride a wave
labelled as changes, applied or declined with a reason, and an applied
one reaches the re-review, which checks it landed and broke nothing. The
implementer's and re-reviewer's cards name the label, overriding their
templates' two-answer rule for labelled items, so neither template grew.
An agent's proposal, which the maintainer accepted. (Basis: measured,
for the finding; judgment, accepted by the maintainer, for the form.)

### Premise findings, the goal check and questions

The maintainer judged the execution reviewers' mandate narrower than
the redteam seats' and asked for it to be extended "to parity", and
asked whether the process could "detect that things aren't right when
there is no specific issue to point to": "your intents don't mean what
you seem to think they do" is "not a finding in a normal sense, but
potentially useful" (2026-10-28). Until then a seat could find a binding
item wrong, but a doubt about the premise behind it had no form: the
branch reviewer cited file:line for every finding and had no section for
questions, and no seat saw the request. (Basis: the maintainer's
preference, for the aim.)

An escape analysis (2026-10-28) over git history and the first
full-scope branch review of 109 features, on crucible and one other
project, attributed later fixes by blame to the task ranges whose
reviews had approved them. Task reviews let through 12 real defects: 10
minor wording, consistency or comment slips, and 2 MAJORs, both
premise-level, both needing other tasks' knowledge and both caught by
the branch review. Of 11 branch-review BLOCKERs or MAJORs on planned
routes, 6 were premise-level or plan-coverage gaps. (Basis: measured.)
A differential probe of the same day re-read 10 past task reviews that
had approved; on records and design prose its seat raised what the
rubric neither asks for nor forbids, an unruled decision recorded as
settled and controller proposals listed as operator rulings among them
(`docs/decisions/model-roles-and-effort.md`). (Basis: measured, on 10
samples.)

The `premise` label, its route to the operator as a decision ask that
holds no gate, a location that may be a passage, the goal check against
a quoted request, and one `Questions` section for questions, doubts and
improvements across seats are an agent's proposals, which the maintainer
accepted. (Basis: judgment, accepted by the maintainer.) Since
2026-11-01 the quoted request is the feature workspace's `request.md`,
not a section of the committed document, which published the operator's
messages (`docs/decisions/the-spec.md`).

As first written, the line between a premise finding and an ordinary one
followed who stood behind the decision challenged: a finding against a
decision the operator made was a premise finding, against one the
operator only accepted from the controller's proposal an ordinary one.
The audit below found that line unworkable: the spec contract made every
decision neither firm nor marked lightly held, while the shared
reference made a finding against "a decision the operator made" an
operator ask; seats never see a decision's proposer; the mislabel rule
corrected one direction only; and routing on the proposer reversed in
effect the declined mark of who decided (§ What the requirements leave
unsaid). Since 2026-10-30 a premise finding protects what a seat can
read for itself, the request, what the Intent asks for and firm decisions,
and every other decision is lightly held whoever proposed it, which
matches the maintainer's reading of an approval as "this until new
evidence arrives" (`docs/decisions/the-spec.md`). The proposer stays in
the brainstorm decision record, for attribution only, and the controller
corrects a mislabel in either direction. An agent's proposal, which the
maintainer accepted. That a change on a child's branch to what its
umbrella's Intent asks is a finding is stated once, in the shared
reference beside the premise line, rather than at each site restating
the umbrella's binding clause: an agent's call, confirmed as a contained
amendment at the plan phase and reported in its readout. (Basis:
measured, for the audit's findings; judgment, accepted by the
maintainer, for the line; judgment, an agent's call the maintainer has
not ruled on, for the one home: a contained amendment the agent
confirmed.)

On 2026-11-02 the skill text rewrite kept premise findings and dropped
their holds. A pending ask had held the campaign's stop and the
execution work that built on its premise; a pending ask's failure is
loud, since it still reaches the operator, and a ruling that upholds it
later still changes the artifact, in a spec campaign by the path any
ruling's change takes (`skills/redteaming/references/round-readout.md`),
from its close by the flip paths. Retiring the label as well was proposed and
withdrawn: that feature's campaign found that each place a doubt arises
would then need a rule of its own. In execution the controller tells
the operator of a premise finding when it is raised, so it no longer
waits for the close readout, a seat's proposal that the agent adopted.
The goal check narrowed to a spec campaign's round-1 seats and the
branch review. (Basis:
judgment, an agent's proposal accepted by the maintainer, for the holds'
retirement and the goal check's reach; judgment, accepted by the
maintainer, for keeping the label and for the timing, calls the
maintainer left to the agent.)

In the re-audit of 2026-11-23 (its scope and limits in
`docs/decisions/fix-verification-and-merge.md` § Blind verification), the
retired hold's target failure occurred once: a premise ask was still open
when its campaign's round was called the stop, the terminal pass flagged
that ask one-sided, and the operator's choice, put again, re-shaped the
mechanism, so the stop fell and a further round ran, at the cost of a round
and a wave. Other asks pending while a plan was written and tasks ran
invalidated nothing. Round-1 goal checks raised doubts that changed a
design in several campaigns, and the one departure after round 1 from what
the operator had agreed was caught by a round-2 seat's premise finding and
by the terminal pass. All 85 branch-review passes ran the goal check and
none raised a premise finding or a mismatch, though several noted a
request holding only approvals, so that the scope they checked came from the
controller's summaries; no execution seat labelled a finding `premise`.
(Basis: measured.)

On 2026-11-24 the goal check left the branch review except on the
very-small lane. Off the lane those 85 passes showed no catch for its
paragraph per pass, and round 1's goal checks, which changed designs, stay;
on the lane the branch reviewer's goal check is the one check of the note's
exclusions against what was asked, so it stays there. The reviewer keeps
the request among its inputs, for a premise finding. Beside an approval the
request now quotes the option approved, and beside a message pointing to a
document its path (`docs/decisions/the-spec.md`), so a goal check reads
more than a bare yes. (Basis: measured, for the counts; judgment, accepted
by the maintainer, for the withdrawal.) In the read of 2026-11-30 (its
scope and limits in `docs/decisions/fix-verification-and-merge.md`
§ Blind verification), none of the 29 lane goal checks, on the code
project and on crucible's own, called a note a mismatch, while 3 of the
12 notes departed from the approved design, each disclosed by its
controller, and one reviewer described a departure without calling it
one (`docs/decisions/routes.md` § The very-small lane); no lane pass
labelled a finding `premise`. (Basis: measured, the departures a
reader's judgment.)

Doubts stopped at the controller. A seat question could be carried to
the readout, but the readout's list had no item for it, and a doubt
about the Intent could be answered or rejected by the Intent's own
author: across the three features the audit read, seat questions were
answered 47 times, adopted 12, rejected once and carried never. Such a
doubt is now always carried, and the readout quotes each carried
question verbatim, so the operator reads the seat's words rather than
the controller's account of them; every other question keeps its four
dispositions. An agent's proposal, which the maintainer accepted.
(Basis: measured; judgment, accepted by the maintainer.)

In one run on a code project such a question needed translating before
the operator could answer it, so from 2026-11-20 the readout states
every question it carries in plain words before the quote, which stays
for the reason above; the terminal pass reads the statement against it
(`docs/decisions/terminal-pass.md`). The design first approved had the
controller answer a question no answer to which would change the
artifact, the seat's words kept in the record only, withdrawing the
quote; the maintainer accepted at the campaign gate the controller's
proposal to keep the quote and mark such a question instead. The mark
went in that spec campaign: nothing checks it, and the one case behind
it asked how firmly a decision was held, which changes what binds.
(Basis: a single incident, for the observation; judgment, the
controller's proposal accepted by the maintainer, for the plain
statement beside the quote of a carried doubt; the controller's calls in
the spec campaign: the mark's removal, on an ask the maintainer left to
it, and the plain statement for every carried question, not only the
doubts, for the rest.)

A branch's prose review once ran two waves of line-wrap fixes, each
seeding the next; with formatting no tool enforces out of scope, ragged
lines cost nothing (2026-10-07). (Basis: a single incident.)

### Evidence on the author's side

A classification on 2026-08-27 of about 1,620 findings from the 24
feature records then committed, 6 in crucible and 18 in one other
project, found where review effort went: about 40% of findings corrected
a false, mechanically checkable claim about code, files or tools that
the author could have checked when writing; about 29% surfaced consumers
or producers the author never enumerated; about 19%, and 60 to 90% of
findings from round 2 on in the three campaigns instrumented for it,
were introduced by fix waves, mostly a fix landing at one site while a
sibling statement stood. Only 14% were the design judgments a panel
exists for. Seats were held to evidence; the authors and fixers writing
what they review were not. Of 16 findings that overturned or attacked a
ratified decision or a recorded ruling, 15 overturned either a decision
ratified on a factual premise its author supplied and got wrong, or an
adjudication ruling: an unverified fact in a decision ask is how false
premises reach the operator's rulings. (Basis: measured.) The consumer
sweep that answers the second class is part of the spec contract
(`docs/decisions/the-spec.md`).

The rules shipped as prose, with `UNVERIFIED` the only marker and no
tiers of verified, inferred or guessed. A lint for untagged code-shaped
claims waits until the prose rules are seen eroding
(`docs/backlog/claims-lint-untagged-code-claims.md`), a deferral the
maintainer ratified on 2026-08-27. (Basis: judgment, accepted by the
maintainer.)

The propagation sweep finds the sites that restate what a fix changes;
it does not follow the change to what consumes it. In the audit below,
6 of the 10 clusters of lost or unseen findings began with a fix wave
that created the defect while nothing traced its consequences. From
2026-10-30 each fix item that adds or changes a rule takes
brainstorming's consumer sweep and trace before the list freezes, a
seat's suggested wording being a proposal traced like the controller's
own, and what the trace finds lands as restating sites, which the blind
verifier already checks, with no new record field. Execution's waves
were left out by choice, each being followed by a scoped re-review and, at
the branch review, a full-scope pass, while a campaign's last wave is
read only by the verifier and the terminal pass; since 2026-12-07 a fix
report's reach answers it there (`docs/decisions/task-loop.md` § A fix's
reach). The trace adds a little
work to every fix list of every feature, which word counts do not show.
An agent's proposal, which the maintainer accepted. (Basis: measured,
for the clusters; judgment, accepted by the maintainer, for the rule.)

### Evidence before claims

Upstream's verification-before-completion skill requires fresh
verification evidence before any claim of success or completion, and
before a commit or the next task: "Evidence before claims, always"
(`superpowers/skills/verification-before-completion/SKILL.md`).
Crucible keeps that as one always-loaded line in the router, added on
2026-10-07, instead of a skill that has to trigger, and each seat states
its own checks; SDD's Finish runs the full suite or the project's
declared merge gate on HEAD (`crucible:subagent-driven-development
§ Finish`). The maintainer confirmed that reason on 2026-10-20; whether
crucible's checks cover upstream's table of common failures is still to
be compared (`docs/upstream.md`). (Basis: external, for upstream;
judgment, accepted by the maintainer.)

Fix items whose substance was a check were twice recorded applied with
nobody having run them (2026-08-21 and 2026-09-24), and a check that
cannot fail on today's tree shows nothing about whether it can fire.
On 2026-10-05 the maintainer ruled that only the part of that item its
evidence supported should land. (Basis: measured; the maintainer's
preference, for the scope.)

Twice an implementer acted on a suite outcome no tool had shown it while
the output file it watched was still empty, which is why a result now
comes from the run's own output (2026-10-14). The rule binds the
implementer alone, the seat the focused-check rule leaves to the full
suite (`docs/decisions/spec-campaign.md`); controllers have the router's
line. (Basis: measured; judgment, accepted by the maintainer,
for the scope.)

### What the requirements leave unsaid

The four rules came from superpowers releases v6.4.1 to v7.0.1, adopted
at the review of that range
(`docs/crucible/2026-10-27-upstream-review/dispositions.md`). Upstream
also had brainstorming record which choices the person made and which
the agent made; the maintainer declined it, since a mark saying the
operator decided invites deference to the choice, and took the seats'
clause in its place, which asks for the missing decision instead.
(Basis: external; judgment, accepted by the maintainer.) The premise
line of 2026-10-29, keyed on who proposed a decision, undid that decline
in effect, and since 2026-10-30 no rule routes on the proposer
(§ Premise findings, the goal check and questions).

The clause asking for a missing decision, and the one that a binding
item is itself wrong, sat in the redteam seat's template alone, so the
branch reviewer had neither (the audit below). On 2026-10-30 both moved
to a section of the shared reference that the redteam seat, the
terminal pass and the branch reviewer read; for the branch reviewer the
missing decision is one the code makes. The task reviewer's and the
implementer's templates do not name the section, so the rejection of a
premise-finding mandate for task reviewers stands (§ Rejected). An
agent's proposal, which the maintainer accepted. (Basis: measured, for
the gap; judgment, accepted by the maintainer, for the move.)

### A new use of an existing operation

A read of one code project's committed records and history (2026-12-08)
followed a whole-record overwrite operation used by an agent shown a
projection of the record that lacked fields the agent had to restate.
The invariant this broke, that a whole-record overwrite's user sees the
whole record, was stated in no spec. Four later changes touched it, and none checked the use against what the
operation requires of its user: a spec campaign's terminal pass raised
the overwrite, kept it with a one-field carry-over and accepted a
residual resting on the agent restating full records it is not shown; a
folded feature copied the carry-over for a second field; and two
standard-route features each added a prompt line telling the agent to
correct a record through the overwrite, neither spec nor plan naming the
operation. Those two went through task and branch review, inferred from
their route: their workspaces are gone, so what the reviewers wrote is
unseen. Throughout, the project's backlog item describing the blind spot
was open. (Basis: measured, the last two reviews inferred.)

Each change checked its own write path, while the defect lay in what the
operation needs from its user, which no seat was asked to read, and in
two of the four the reviewed text did not name the operation. So the
check keys on the use, not on the text naming the operation, and the
seat reads the operation and what its user is shown beyond its
enumerated inputs. It fires only on an operation that asks more of its
user than its signature states, since nearly every diff adds a call to
some function. The task reviewer, the branch reviewer and the redteam
seat take it, the seats reading a use where it is added. The terminal
pass, like the implementer and the re-reviewer, takes no new text: a
residual its fix accepts binds later work rather than coming under
review. Where that residual relies on a use later work adds, the seats
check it there; where it relies on a use that already exists, as in the
first case, no seat checks it, a gap the maintainer accepted, since the
fix is written after the terminal pass and the section there would not
reach it. Hunting for missing invariants in review was the
maintainer's direction; keying it on a use, the trigger, and the seats
were an agent's proposal, which the maintainer
accepted. (Basis: the maintainer's preference, for the direction;
judgment, accepted by the maintainer, for the trigger, the seats and the
accepted gap.)

### The audit of the hypothesis-specs umbrella

The umbrella shipped three features through the full process. At the
maintainer's request (2026-10-29), five fresh auditors read the shipped
tree blind to the review records, and two more traced each finding back
through the records. Of 23 distinct correctness findings, 11 had been
raised during development and lost (6 dropped, 3 dismissed, 2 "fixed"
into the defect) and 12 were never seen. Grouped into 10 clusters, the
misses had five patterns: a fix wave created the defect and nothing
traced its consequences (6 of 10); findings arrived after a batched
landing approval, were handed over only in chat and were lost when
Finish deleted the ledger (4); reviewers read the diff, not the
unchanged text it contradicts (5); nothing read across the children
(5); and the operator's approvals were in no reviewer's inputs (4). The
records that cite "the audit" draw on these figures. (Basis: measured.)

## Rejected

- **Tiers of certainty** beside `UNVERIFIED` (§ Why).
- **A lint for untagged code-shaped claims**, until the prose rules are
  seen eroding (§ Why).
- **Recording a predicate's result both before and after the change**,
  with a written argument that it is not vacuous: declined, with its
  reason, in `docs/decisions/rejected-machinery.md`.
- **A premise-finding mandate for task reviewers**: on code the
  differential probe found the task review's rubric hiding nothing, and
  on prose the catches it missed were things the rubric neither asks for
  nor forbids, which `Questions`, the default role and the decision-record
  basis check cover (§ Why).
- **Improvements as findings**: a finding can open a fix wave, and an
  improvement never does by itself (§ Why).
- **A premise line keyed on a decision's proposer**, the form of
  2026-10-29: seats cannot see the proposer, and it undid the declined
  mark of who decided (§ Why).
- **The controller answering a carried question nothing turns on**
  (2026-11-20): approved with a design, its withdrawal accepted at the
  campaign gate; the mark on such a question that replaced it went in that spec
  campaign (§ Why).
- **Mapping each spec invariant that spans files to a standing test**,
  so that it outlives the frozen spec: the incident behind the check on
  a new use of an existing operation broke an invariant no spec ever
  stated, so the mapping would not have caught it (§ Why).

## Changes

- 2026-12-08: the task reviewer, the branch reviewer and the redteam seat check a new use of an existing operation that asks more of its user than its signature states, or a residual relying on one, against what the operation requires of its user, reading the operation and what its user is shown beyond their enumerated inputs, and mapping spec invariants to standing tests is rejected; because on one code project four changes added or accepted uses of a whole-record overwrite by an agent not shown the whole record, with no seat asked to check them, and the invariant they broke was in no spec.

- 2026-12-07: execution's fix waves are no longer left out of the consumer sweep: a fix report's reach answers it there (`docs/decisions/task-loop.md` § A fix's reach); because four fixes on record closed the named site while the scoped re-review, one of the reasons given for leaving them out, was not placed to hold the finding open at the other sites, and the full-scope pass, the other, found three of them only at later passes, once with the cap spent, the re-review staking the fourth as a new minor.
- 2026-12-01: the outcome of the read of 2026-11-30 for the lane's goal check is recorded: 29 checks called no note a mismatch while 3 of 12 notes departed from the approved design, each disclosed. No position changes.
- 2026-11-24: the branch reviewer runs the goal check only on the very-small lane, keeping the request among its inputs; because in the re-audit all 85 branch-review goal checks raised nothing, several checking against the controller's summaries of a request that held only approvals, while round 1's goal checks changed designs and the lane's is the one check of the note's exclusions against what was asked.
- 2026-11-23: the re-audit's outcomes for the retired premise hold and the narrowed goal check are recorded: the hold's target failure occurred once and the terminal pass caught it, at the cost of a round, and 85 branch-review goal checks raised nothing, several noting a request that held only approvals. No position changes.
- 2026-11-23: on the very-small lane the goal check reads the note's Out of scope with its Intent; because the operator no longer approves the note, so nothing else holds its exclusions against what was asked (`docs/decisions/routes.md`).
- 2026-11-20: the readout states every question it carries in plain words before quoting it verbatim, the quote kept for its 2026-10-30 reason, and the controller answering or marking a question nothing turns on is rejected; because one carried question needed translating before the operator could answer it.

- 2026-11-20: a premise ruling that upholds the finding later in a spec campaign changes the artifact by the path any ruling's change takes there, the flip paths from its close, since a ruling arriving once the last numbered round's fix list was applied had no stated path (`docs/decisions/fix-verification-and-merge.md`).
- 2026-11-04: the round a degraded round 1 none of whose seats returned hands it on to runs the goal check, which that round 1 otherwise dropped (`docs/decisions/spec-campaign.md`).
- 2026-11-04: the trace reaches every repair, not only the plan phase's, since the verifier's repair now runs in the spec campaign too (`docs/decisions/fix-verification-and-merge.md`).
- 2026-11-03: the premise paragraph cites where its sentences live after the compaction: seat-rules' § Premise findings and § Binding changes, `premise-asks.md` and the reviewer templates.
- 2026-11-03: the premise-finding route is cited at `skills/redteaming/references/premise-asks.md`, where flip-paths' § Premise findings moved, so a controller handling a premise finding no longer loads the flip paths (`docs/decisions/authoring-crucible.md`).
- 2026-11-03: who raises premise findings is stated in the shared seat reference's preamble and the task reviewer's own template, since the task reviewer no longer takes § Premise findings (`docs/decisions/instruments.md`).
- 2026-11-02: the `literal-reading` label is the execution reviewers',
  a redteam seat raising such a case as a finding naming the item and
  the case; finding hygiene, formatting and truncated evidence cited at
  their one home in the shared seat reference; because the reference's
  sentence on the label reached redteam seats, whose templates define
  no such label.
- 2026-11-02: the shared seat reference's citations follow its rename
  to `seat-rules.md`.
- 2026-11-02: on the very-small lane the goal check is the branch
  reviewer's own, run with the note's Intent, no longer part of Lane
  Fit, which is retired with its GOAL MATCHES and GOAL DIFFERS verdict
  (`docs/decisions/routes.md`).
- 2026-11-02: a labelled change has nothing to dispute, worded without
  the adjudicator, since a dispute no longer always reaches one
  (`docs/decisions/adjudication.md`).
- 2026-11-02: a pending premise ask no longer holds the stop or the
  work that builds on its premise, the `premise` label and its routes
  kept; in execution the controller tells the operator of a premise
  finding when it is raised; the goal check runs only at a spec
  campaign's round-1 seats and the branch review, the plan-phase
  comparison with the plan's Goal removed; because the skill text
  rewrite retired the holds, whose failure is loud, and narrowed the
  goal check.
- 2026-11-02: a mark no longer appears among the binding items shown
  wrong that keep their own route: `[LOAD-BEARING]` marks are retired
  (`docs/decisions/the-spec.md`).
- 2026-11-01: the goal check reads the request from the feature
  workspace's `request.md`, named in the seat's dispatch, no longer from
  a section of the document; an umbrella child's seats compare the goal
  its own request asks for with its Intent, the umbrella's Intent and
  its entry; because the
  quoted request in committed feature folders published the operator's
  messages.
- 2026-10-30: a premise finding protects the request, what the Intent
  asks for and firm decisions, readable from the document, every other
  decision being lightly held whoever proposed it, and the controller
  corrects a mislabel in either direction; this reverses the 2026-10-29
  line by who stands behind a decision, which had undone the declined
  attribution mark, and that decline holds again; a doubt about the
  request, the Intent or a firm decision is always carried to the
  readout, quoted verbatim; adopted improvements, rulings and requested
  work ride a branch-review wave as labelled changes, applied or
  declined, an improvement opening none but the cleanup wave; each fix
  item that adds or changes a rule is traced before its list freezes;
  the binding-item and unrecorded-choice clauses moved to the shared
  reference, reaching the branch reviewer and the terminal pass; after
  an audit of the hypothesis-specs umbrella. The one home's basis is
  labelled an agent's call the maintainer has not ruled on. The
  terminal pass and an umbrella's closing-review seats are named among
  the seats that raise premise findings, as the shared reference names
  them.
- 2026-10-29: premise findings, the goal check and a widened `Questions`
  section: a seat may claim that the operator's premise is wrong, as a
  decision ask that holds no gate; a premise finding's location is the
  passage it contradicts; improvements stay out of findings and go in
  `Questions`, an adopted one riding the next fix wave; after the
  maintainer's request and two probes.
- 2026-10-27: what the requirements leave unsaid: the execution
  reviewers grade a failure on an implied input by its effect on a
  reasonable person, seats report an unrecorded consequential choice,
  the implementer names every failing test, and the task reviewer and
  re-reviewer re-read evidence that looks truncated; adopted from
  upstream at the v7.0.1 review.
- 2026-10-14: evidence before claims: a completion claim rests on a check
  run, a predicate fix is run and must fail before its change, and a test
  result comes from the run's own output, unknown until read.
- 2026-10-07: finding hygiene: staked severity, a BLOCKER without
  evidence is a question, campaign seats' code claims run or tagged
  `UNVERIFIED` and kept out of fix lists, and improvements, style and
  unenforced formatting not findings.
- 2026-08-27: evidence on the author's side: claims checked when written,
  record hygiene for the controller and the implementer, and the
  propagation sweep before a fix list freezes.
