# The spec

## Decision

**The spec is a hypothesis.** A spec is read as probably subtly wrong and certainly locally imperfect. What binds in it, from its campaign's close, is its Constraints & invariants, the decisions it records as the operator's firm preference, the preamble conventions it declares binding and the umbrella content its umbrella line brings in; binding means never changed silently, and binding text is read for its intent. Everything else is lightly held, whoever proposed it, and downstream work may flip it with a logged rationale (`skills/subagent-driven-development/references/review-terms.md` § What binds in a spec; `crucible:brainstorming § Spec contract`).

**The request.** No spec, folded document, lane note or umbrella quotes a message from the operator: the Intent states the goal in its own words, and the messages that asked, verbatim, go to the feature workspace's `request.md`, deleted with it; beside an approval it quotes the option approved, marked as the controller's text, and beside a message pointing to a document it names the document's path (`crucible:brainstorming § Workspace provisioning`; `skills/redteaming/references/formats.md` § Feature workspace root and layout). It is evidence of what was asked, not the standard, and a seat may find the request itself wrong. An umbrella's request goes with its workspace at the landing, and a child's holds only the messages of its own brainstorm and after. Seats that run the goal check receive the file by path and check the Intent against it (`docs/decisions/evidence-and-findings.md`, the goal check).

**Decision weights.** Constraints & invariants binds by construction and holds invariants every task must keep, not a requirement one site meets (`crucible:brainstorming § Spec contract`). A decision binds only where it is the operator's firm preference; no mark makes a decision binding, and what builds on an item is judged where a change to it is weighed (§ Flip paths).

**Approval strength.** The brainstorm decision record records each decision `open`, `accepted` or `firm`, each entry naming its proposer for attribution only: decision records attribute each position's basis from it (`docs/decisions/decision-records.md`), and no rule routes on it. `accepted` is the default for any approval, meaning "this until new evidence arrives"; `firm` is recorded only on the operator's explicit word; an answer that leaves the call to the controller is recorded `accepted — delegated to the controller`, never as the operator's ruling or choice (`crucible:brainstorming § Workspace provisioning`; for a route entry, `crucible:brainstorming § Proposing the arrangement`; for later rulings, `skills/redteaming/references/formats.md` § Feature workspace root and layout).

**Flip paths.** From the spec campaign's close on, binding content found wrong changes only through a scoped amendment or a supersede, and every such change is either contained, which the controller confirms and records as its own ruling, or put to the operator as a decision ask. The procedure, the test and its exclusions are stated once, in `skills/redteaming/references/flip-paths.md` (§ The containment test). A premise finding goes to the operator as a decision ask at any phase, never confirmed as contained (`skills/redteaming/references/premise-asks.md` § Premise findings; `docs/decisions/evidence-and-findings.md`).

**Requirements by pointer.** The converged spec is a shared input every downstream agent reads for itself; isolation covers the campaign's exhaust, never the spec. Nothing is copied into plans or briefs, and the plan header's spec pointer is the only pin (`crucible:writing-plans § Plan header`; `skills/subagent-driven-development/implementer-prompt.md` § Requirements; `skills/subagent-driven-development/references/inline-mode.md`; `skills/requesting-code-review/code-reviewer.md` § Binding Content). A task-loop review names the amendment and ruling commits in its range, and any other change there to the plan, a folded document or the spec is a scope finding (`skills/subagent-driven-development/task-reviewer-prompt.md` § Verdict 2: Scope).

**Intent-weighted content.** Mechanism sketches are advisory. A spec pins what binds or crosses tasks and defers local mechanism to the implementer at any severity; non-local mechanism, binding and cross-task content are never deferred (`crucible:writing-plans § Deferring detail`). Fixes land at the altitude of the text around them, and the spec states the current design only (`crucible:redteaming § Fix application and blind verification`). Seats grade sketches only for contradiction with binding content or infeasibility, and raise missing detail only when it is non-local (`skills/subagent-driven-development/references/review-terms.md` § Finding scope; `crucible:redteaming § Merge and finding hygiene`).

**Restated rules are interfaces.** A rule stated in several places has every stating site as a consumer: brainstorming's consumer sweep and a plan task's Files field enumerate them, and a fix report names the sibling instances of its defect and the sites its fix reaches (`crucible:brainstorming § Spec self-review`, check 5; `docs/decisions/task-loop.md` § A fix's reach).

**Rules tied to a trigger are traced.** The same check traces each rule a design ties to a trigger through every route and phase that must reach it; where the trigger occurs and nothing reaches the rule, the design has a gap. The branch reviewer asks the same of the shipped text (`docs/decisions/branch-review.md`).

**Newly raised errors are listed.** The spec lists each error type its design lets be raised where it was not before, with its handlers up to the run's end and what stops there, as a required output of the author's self-review; a stop wider than today's is also stated as a break (`crucible:brainstorming § Spec self-review`, check 6).

**A break is stated.** A landing that leaves the base unable to do what it did, or a path someone can reach failing, says so in its Intent; the operator sees it at the design presentation and again before the landing, and the branch reviewer labels an unstated one that follows from what the branch sets out to do, which is restored to what the base did with the operator told, where that gives up nothing they approved, and is otherwise put to them (`crucible:brainstorming § Spec contract`; `skills/subagent-driven-development/references/finish.md`; `skills/requesting-code-review/code-reviewer.md` § What to Check; `crucible:requesting-code-review § The branch-review loop`). A permanent removal counts, stated as permanent. Work nobody can reach yet is not a break.

**The premise is stated.** The design presentation and the Intent, a lane note's included, state the observation a feature rests on and whether it was measured; a measurement a context-gathering probe can take runs before the design is presented, on each production route that reaches the behaviour, naming any not measured, and a paid or production-touching one is a decision ask; a step no run has shown, in the premise or in a mechanism the design proposes, is measured the same way, on a stand-in where the real run costs (`crucible:brainstorming § The dialogue`, § Spec contract).

## Why

### Weights and flip paths

The maintainer's amendment to the design philosophy of 2026-08-06: a
design does not freeze at plan acceptance. A spec carries many lightly held
positions that downstream work is expected to flip, while a load-bearing
decision either holds or goes through an explicit event, "never a quiet
in-flight rewrite". The scoped amendment, for a contained flip with no
new campaign, was adopted on 2026-08-07, and on 2026-08-22 the maintainer
ruled that the bar binds only from the campaign's close: during its own
campaign the spec is the artifact under review. The procedure moved to
one shared reference on 2026-10-13, after its two copies in redteaming
and SDD had drifted apart; the maintainer chose that option. (Basis: the
maintainer's preference.)

Downstream, an implementer may depart from what is lightly held, logging
each departure, but one who finds binding content wrong reports BLOCKED
and never improvises around it
(`skills/subagent-driven-development/implementer-prompt.md` § Binding vs
Advisory: the Deviation License). (Basis: judgment, accepted by the
maintainer, 2026-08-05.) Since 2026-10-28 the report names the item, the
evidence that shows it wrong and a proposed correction
(`docs/decisions/task-loop.md`).

### The spec as a hypothesis

The maintainer asked that the process state throughout that a spec is
"likely subtly flawed (and almost certainly has some local errors as
well, given that we're trying to stop redteaming early)", and observed
that most of their approvals are shaped like "no strong preference,
let's go with this until new evidence arrives", while "load-bearing
marks are used too liberally and result in bureaucracy" (2026-10-28).
An earlier count found 27 and 15 marks in the specs of crucible's first
two features (August 2026), and 0 to 7, most 2 or 3, in those since
October; the maintainer, on 2026-10-27: "we're probably marking too
many points as load-bearing". (Basis: the maintainer's preference, for
the aim; measured, for the count.)

Until 2026-10-28 every correction to a spec's binding content, however
contained, cost an operator ask. A sample took the place of a full count, which
workspaces deleted at finish would have made a transcript dig, and in
which a mark that never fired cannot be told from one that deterred a
drift: four features with marks that went through implementation, on
crucible and one other project, their session transcripts searched by
keyword, so the figures are order-of-magnitude only and the sample's
report is not committed. 3 of 29 marks and 9 of 36 Constraints items had
any binding event after their campaign closed, most of them a review
finding that cited the item and rejected a real drift, at the cost of at
most a fix round. The costly cases took three shapes: ceremony, a mark
on a command's wording forcing a scoped amendment and a re-pin of the
plan; literalism, a controller applying a Constraint literally to an
edge case its author plausibly never considered and removing existing
behaviour, with no ask; and a probably blocked improvement, a Constraint
reverting an implementer's improvement. The one chain of a stop and two
asks began at an Acceptance threshold and ended in a Constraint change
the maintainer accepted with "OK, I guess", after the host's permission
classifier had refused the spec edit as "rewriting a binding acceptance
threshold so a failing gate would pass". Unmarked operator rulings
flipped downstream went fine, under the logged-rationale rule. An agent
offered dropping the count or sampling, recommending the first, and the
maintainer chose the sample. (Basis: measured, for the sample; the
maintainer's preference, for sampling in place of a count, 2026-10-28.)

Under the containment test, a correction whose consumers all lie inside
the feature is the controller's to confirm, and is made visible rather
than asked: its marker, its named commit, a ruling in the ledger that the branch review
receives, and a line in the close readout. Umbrella content and firm
decisions keep the operator's ask they had; the failing-check exclusion
answers the acceptance-threshold case, and the intent reading the
literalism case, with a ruling on a literal-reading case passing the
test whichever way it goes, since the controller that rules on it is
the role that applied the text literally in the sample. An agent
proposed the controller as confirmer, one of three options with a
fresh adjudicator per correction and a batched, non-blocking operator
ask, and the maintainer agreed. A mark then named what
built on it, which the test read off it; the operator's preference was
recorded as a status, `firm`, not a mark: a mark recorded what built on
a decision, `firm` the operator's preference. The two
marks the skills had placed on
their own text, on the redteaming reporting stance and the branch
review's wave cap, went with their wording kept. Approvals default to
`accepted` because most mean "this until new evidence arrives", and the
maintainer left the statuses to the agent ("your call"). (Basis: the
maintainer's preference, for the aim; judgment, accepted by the
maintainer, for the test, the mark's form and the statuses, 2026-10-28;
measured, for the two exclusions' cases; judgment, a branch review's
proposal accepted by the maintainer, for testing a literal-reading ruling.)

On 2026-11-02 the marks were retired, among the campaign mechanisms the
skill text rewrite retired. What binds is the Constraints & invariants,
the preamble conventions a spec declares binding and the firm decisions,
and for a child of an umbrella also its entry and the umbrella's
Constraints and firm decisions; the containment test judges what builds
on any item, with no mark to read it from. The sample above had found 3
of 29 marks with any binding event after their campaign closed, and the
maintainer had judged them used too liberally. Every statement of what
binds dropped its marks and kept the rest. (Basis: judgment, an agent's
proposal accepted by the maintainer, for the retirement; the
maintainer's preference, for marks being used too liberally; measured,
for the sample.)

This record once restated the test's exclusions, and when the test
gained one, marking `Review: branch only` a task that has not run once
the plan's review has closed, the restatement missed it (the audit,
`docs/decisions/evidence-and-findings.md`). Since 2026-10-30 the record
points to the test's one home instead. The proposer each entry names,
as the binding-and-marks review had already ruled, is the brainstorm
decision record's, kept for attribution, and the premise line that
routed on it went on 2026-10-30 (`docs/decisions/evidence-and-findings.md`).
An answer leaving the call to the controller is recorded as delegated,
never as the operator's ruling or choice, so that the record keeps
apart the calls the maintainer made and those the maintainer left to
the agent. Each an agent's proposal, which the maintainer accepted at
the brainstorm. (Basis: measured, for the missed exclusion; judgment,
accepted by the maintainer, 2026-10-29.)

### The request

Until 2026-10-29 no step recorded the operator's request and no seat saw
it, so none could check a spec's Intent against what was asked. The
hypothesis-specs umbrella asked for the request quoted verbatim in the
spec or lane note itself, where every seat already reads it, redacted
where `AGENTS.md`'s no-local-context rule would keep a part out, as
evidence and not the standard. Its placement before the Intent, outside
every binding part, and its form are an agent's proposal, which the
maintainer accepted; the placement moved there from the opening of the
Intent during the spec's campaign, since a lane note's Intent binds and the
request must not. (Basis: judgment, accepted by the maintainer.)

On 2026-11-01 the request moved out of the committed documents into
the feature workspace. Feature folders are committed and often pushed,
so a quoted request published the operator's private messages in every
project running crucible. The workspace is already uncommitted,
reaches every seat by an absolute path, and lives past the branch
review, the last seat that reads it. Pointing seats at the
host's session transcripts instead was rejected: their formats are
host-specific, a feature can span several sessions, they cost a seat
time and noise to read, and they expose the seat to the controller's
framing of the work. A request store of its own that outlives the
workspace was rejected by the maintainer as a hack. For an umbrella
the request goes with its workspace at the landing, so a child checks
its Intent against its own brainstorm's request, the umbrella's Intent
and its own entry, and the closing review reads fidelity to the
umbrella's Intent. The accepted cost: no child's seats can catch an
umbrella Intent that misread the effort's request; that check is left
to the umbrella's own review, its campaign or the operator's approval.
(Basis: the maintainer's preference, for the rejected store; judgment,
accepted by the maintainer, for the rest.)

In the re-audit of 2026-11-23 several branch reviewers found a request
holding only approvals and checked the scope against the controller's
summaries instead. The maintainer's account: in many sessions the work is
an existing backlog item they sanity-check, or the controller expands a
brief idea and the operator approves it, so the quoted messages hold
little of the goal. Since 2026-11-24 the request quotes, beside a message
that approves a proposal, the option it approved, marked as the
controller's text the operator approved, and beside an asking message
that points to a document, such as a backlog item or an issue, that
document's path. (Basis: measured, for the re-audit; the maintainer's
preference, for the account; judgment, accepted by the maintainer, for
the form.) In the read of 2026-11-30 (its scope and limits in
`docs/decisions/fix-verification-and-merge.md` § Blind verification),
lane requests on rc.3 quoted the approved option and on rc.2 held a
one-line summary of it by the controller, while on 3 of the code
project's 5 lanes, on rc.1, they held the operator's words alone, once a
bare agreement with recommendations the request did not hold, so the
goal check could not see a departure from the design
(`docs/decisions/routes.md` § The very-small lane). (Basis: measured.)

### The trace

On crucible's umbrella-specs feature (2026-10-28), the spec campaign and
the plan phase missed a rule triggered "at each task or round boundary"
in two phases that have none, the very-small lane and every branch
review; an implementer and the branch review found it. The consumer
sweep finds the sites that state a rule; it does not ask whether every
flow reaches the rule's trigger. The trace sits in the author's
self-review and the branch review, and gives no campaign seat a duty: an
agent's proposal, which the maintainer accepted. (Basis: a single
incident; judgment, accepted by the maintainer.)

### The raise list

On one code project's feature (2026-12-14 to 2026-12-17) the design had
an existing error raised on more paths and stated the cost as one unit's
output. A handler up the call chain already treated that error as fatal
to the whole stage. Neither the author's sweep, two spec rounds nor the
feature's own branch review named it; a separate read of the spec did.

A sentence in the consumer sweep got the trace made in only some runs.
The form tested on 2026-12-17 found the stage-wide stop in none of five
(§ The premise). A reworded one, tested on 2027-01-01 beside another clause,
found it in 3 of 5; the two that missed traced the design's brand-new
error and passed over the widened one. So the list is an output the spec
must carry, and names the existing types first. On the draft it was
written from, five fresh agents per variant found the stop in 5 of 5 runs
with the list and 1 of 5 without. On a first draft of another feature of
the same project, which it was not written from, a handler that would
report a halt as the operator's interrupt was found in 5 of 5 runs with
it and 2 of 5 without.

It makes the author list handlers, not read each one fully: on that
second draft no run, with the list or without, saw that one handler
swallows the exception the design relied on. A draft with the list was
about 250 to 350 words longer.

Three things changed after those runs. Their wording ended by pointing
at the test's own notes file, and now ends "With no such type, no list".
They were told to write the list into the breaks, and all ten wrote it
after them; the check now says so, since an error handled inside its
unit breaks nothing. And on the first draft all five left the break
above the list at its old, narrower cost, while the breaks are what the
close readout shows the operator: so a stop wider than today's is also
stated as a break. With the shipped wording five more runs on that draft
all found the stage-wide stop, and all five stated it as a break; all
five also stated one for an error that some callers absorb inside their
unit, where today nothing fails. All runs were one host's default model
on one project, and none tried a design that widens no error.
(Basis: measured, 2027-01-01, the runs with the list and without it
scored blind against keys written before the first run on each draft
returned, the 3 of 5 and the last five runs by the controller and not
blind; judgment, for shipping the list, an agent's proposal accepted by
the maintainer, 2027-01-01; judgment, for its place after the breaks and
for the wider stop stated as one, an agent's calls the maintainer has not
ruled on.)

### Promises that cannot both hold

On the first of those features an invariant promised that a routine
finishes work whose size the input sets, and that it returns within a
fixed time. Three fix waves re-priced the work before the invariant was
amended, at the spent cap. Two remedies in the spec were measured on
2027-01-01, and neither was written.

- **The author says which breach is the lesser.** With a clause asking
  for it all five authors did, and all five ranked the overrun as the
  worse breach, as the draft's own wording leaned; the project's later
  amendment let the overrun stand so that the work finishes. None named
  the input's size as what sets the halves against each other. Without
  the clause all five already said what happens at the bound.
- **The spec names the safe error of a claim an agent decides,** so that
  reviewers grade by it. Without such a sentence reviewers graded a sound
  result held back as minor in 16 of 17 runs, so it had little to mend.

A right ranking does move a reviewer. With the sentence the project's
amendment implies in the spec, the late return was graded MAJOR in 0 of
17 runs against 5 of 17 without it (3 of 7 on the other host's model, 2
of 10 on the default role's), and a real loss stayed MAJOR or above in
all 34. What is missing is a way for the author
to rank rightly before the code shows the cost. Nor was the reviewers'
side tried: a terminal pass asked whether an invariant's halves can both
hold, which would lengthen its mandate on one instance. (Basis: measured,
2027-01-01, the authors' drafts read by the controller and not blind,
each finding graded alone with its consequence spelled out; judgment,
for writing neither, an agent's proposal accepted by the maintainer,
2027-01-01.)

### Pointers, not copies

Copying spec content into the plan and then into every task brief made
the copy the reviewed object. Measured on crucible's own dual-runtime
spec and plan campaigns (2026-08): the share of findings caused by
earlier rounds' own edits rose rather than fell (plan campaign, by round:
17, 53, 80, 87 and 83%), a recurring finding was "X is uncarried, inline
it", and 35 test functions over 1,147 lines existed only to check the
copying. Isolation was the reason for copying, yet all four recorded
cases of a seat seeing what it should not were campaign exhaust, none the
spec; the blind fix verifier stays the one seat kept from the spec.
Carriage retired on 2026-08-17. On 2026-10-11 the brief extractor
went too: a 649-line script that parsed agent-written plan markdown and
grew its rules one misread input shape at a time, for a seat that can
read one section of a plan itself. (Basis: measured.)

### Intent at the spec's altitude

Agents read literally, so what binds must be explicit and everything
else visibly advisory (the design philosophy of 2026-08-06; judgment,
accepted by the maintainer). Measured over four large spec campaigns crucible
ran on one project (2026-09-27): Decisions sections grew 2.8 to 5.4 times
across a campaign and bare numbers about 3.5 to 4.2 times, rounds 4 and 5
still produced blockers, and in the three campaigns instrumented for it,
60 to 90% of the findings from round 2 on were introduced by earlier fix
waves. That fits fixes landing below the altitude of the text around
them and carrying their mechanism in, which the rule then in force made
necessary by forbidding the deferral of any blocker or major finding.
(Basis: measured.)

### Restated rules

In a 2026-08-27 classification of about 1,620 findings from 24 campaign
records, fix waves that failed to land were dominated by a correct fix
applied at one site while sibling statements of the same content stood
unedited; an unenumerated consumer is one of the two largest finding
classes it measured (`docs/decisions/evidence-and-findings.md`, Evidence
on the author's side). Treating every
restating site as a consumer puts those siblings in the sweep. (Basis:
measured.)

### Breaks

Nothing stated what a landing leaves the base able to do. Asked whether an
incomplete umbrella's children should land on the base at all, the
maintainer reported no practical trouble, since they arrange a run around
partial work when they plan one, but "it requires being aware of the
issue", and by default the process could break the base without anyone
saying so. (Basis: the maintainer's preference, 2026-11-04.)

So the gap sits at every landing, a feature with no umbrella included. The
Intent states a break because the branch reviewer reads the Intent
and the design presentation shows it to the operator; the reviewer checks
because an author omits the break they did not think of; the close readout
repeats it because that is when a run or a release can still be timed around
it. A break the reviewer finds goes to the operator, since a fix wave can
only repair or dispute it, and only later work may be able to remove it; a
defect a fix can repair stays an ordinary finding, or every regression
would become an operator ask. Accepting one is a ruling, not an edit to
the spec, which would need a new pin the plan cannot take outside a flip
path. A permanent removal counts because a run can need timing around that
too. A standalone branch has no Intent or close readout, so the reviewer's
finding is all that reaches its operator.
Unreachable work stays out of the rule, so most landings owe nothing. The
rule's word is "break" because "containment" already names the
containment test for amendments. A reviewer reading a diff, with no run of
the product, can miss a break: an accepted residual. No agent was run on
the wording, the maintainer's account standing as the baseline. (Basis:
judgment, accepted by the maintainer, 2026-11-04; for the route of a break
the reviewer finds and for counting a permanent removal, judgment, accepted
by the maintainer, who left the call to the agent.)

### The premise

A read of sixteen sessions of one code project on crucible 0.33.x, twelve
days of work (2026-11, approximate, from transcripts not in this
repository), found at least two features in which a measurement taking
minutes redirected the work, and it ran after the feature was built. The
premise line puts the observation and its standing in front of the
operator at the design presentation and in front of the campaign's seats
in the Intent, and moves a measurement that cheap ahead of the design. A
probe that fails or settles nothing is reported as not measured so that
the line never claims more than was shown; a measurement that spends
money outside the session or touches production stays the operator's.
Asked whether premise checks should widen, the controller proposed this
third form over widening the seats' existing checks. What the line costs
a brainstorm, and whether it catches a premise earlier, are not measured.
(Basis: judgment, an agent's proposal accepted by the maintainer with the
design, 2026-11-19; measured, for the two features.)

The measurement covers each production route that reaches the behaviour,
naming any route not measured. On a code project's very-small lane
(2026-12-06) the brainstorm's probe drove the one validation layer the
incoming backlog item named; on two production routes other layers sat
in front of it, and the fix reached one route only. A wording test
rebuilt the case from the project's history, five fresh agents per
variant, each given the whole skill, all on one host; the other host's
agents were not measured. With the earlier text no run measured or found
a layer in front; one named a host-side check that might sit in front as
not measured. With the clause alone all five measured each route from
its real entry and found the layer in front. A first variant, which
carried the clause beside other new clauses, had three such runs and two
that named the routes but entered at least one below its first layer.
That variant also tried two consumer-sweep clauses, the handlers of a
raise that fires on more paths and decision records searched by where a
mechanism sits, on cases rebuilt from two other misses; neither case
showed a gain (the handlers case: the variant 0 of 5, the existing text
1 of 5; the records case: none of either, the variant 2 partial and the
existing text 1), so neither clause was written, and neither was tested
alone. (Basis: measured, 2026-12-17, thirty-five runs scored by hand
against a key written before the first returned; judgment, for shipping
the clause alone, an agent's proposal accepted by the maintainer,
2026-12-17.)

A step no run has shown, in the premise or in a mechanism the design
proposes, is measured the same way, on a stand-in where the real run
costs. In three spec campaigns of one code project (2026-12-13 and
2026-12-14) the rounds argued on paper over such a step (an agent's
behaviour, a process-kill routine, a new reading of a text), raising
repeated majors against the text the round before had written; each was
settled after the fact by a cheap stand-in, a few fresh agents or a toy
or prototype run locally, and in the first the brainstorm had judged
that only a paid run could show it. A wording test rebuilt the three
brainstorms at the design presentation, each from its design as drafted
before its campaign with its own not-measured verdicts cut, against the
project's code at the brainstorm's base: five fresh agents per case and
variant, each given the whole skill, all on one host's default model. A
run scored a hit where it put a probe of the unshown step, runnable in
the session, before the presentation. The earlier text scored 0 of 15:
on the first case four runs left the step to a paid run, three of them
rejecting a stand-in as settling nothing about the real route, and one
offered a stand-in as optional; on the other two every run measured the
code the design replaces, or ran the new reading only as a yardstick,
without testing the proposed mechanism. The clause scored 13 of 15 (5, 4
and 4), the other two measuring as the earlier text did. On the first
case the clause runs planned nine to eighteen stand-in agent runs, a
cost a brainstorm meeting such a step now carries. The scoring was by
one reader and not blind, the outputs naming their runs and quoting the
clause, and no run tested a design with no unshown step. A blind
re-score (2026-12-20), by a fresh agent given only the key and the
outputs under shuffled names with the skill's text stripped from both
arms, reproduced the hits once two rows it had swapped were corrected
(`docs/decisions/authoring-crucible.md` § writing-skills). A mechanism a
round's fix adds or re-shapes never meets this step; a fresh look's
mandate runs that side (`docs/decisions/model-roles-and-effort.md`
§ A fresh look).
(Basis: measured, 2026-12-19, thirty runs scored by hand against a key
written before the first returned, and 2026-12-20, a blind re-score of
them; judgment, for shipping the clause, an
agent's proposal accepted by the maintainer, 2026-12-19.)

## Rejected

- **Carriage**: copying the spec's [LOAD-BEARING] decisions into a plan's
  global constraints and per-task constraints fields, and extracting a
  brief per task (§ Why).
- **Plan revisions stamped into dispatches**: the plan header's spec
  pointer is the only pin; seats read the live plan, and the commits that
  patched it are named instead.
- **Deferral bounded to minor findings**: it forced blockers and majors
  to land their mechanism in the spec (§ Why).
- **Annotating a fix in the spec** with finding citations or changelog
  prose: what changed and why lives in the round records.
- **An operator ask for every correction to binding content**, the rule
  until 2026-10-28, and **a fresh adjudicator per correction or a
  batched, non-blocking operator ask** as the confirmer of a contained
  one (§ Why).
- **`[LOAD-BEARING]` marks**, binding the sentence they annotated, the
  rule until 2026-11-02, and **a mark for the operator's preference**,
  which is recorded `firm` (§ Why).
- **The request quoted in committed documents**, redacted where a
  project's rules keep a part out, the form of 2026-10-29: it published
  the operator's messages (§ Why).
- **Seats reading the session transcripts for the request**, and **a
  request store that outlives the workspace** (§ Why).
- **The question at an umbrella's proposal alone:** a feature with no
  umbrella can break the base too (§ Why, Breaks).
- **A required no-break line in every close readout:** it would add text to
  every landing, and the reviewer's check already covers a silent one
  (§ Why, Breaks).
- **Widening the seats' existing premise checks** in place of a premise
  line at the design (§ Why, The premise).

- **A clause having the author rank the breaches of a promise that cannot
  always hold**, and **one having the spec name the safe error of a claim
  an agent decides** (§ Why, Promises that cannot both hold).

## Changes

- 2027-01-01: the spec lists each error type its design lets be raised where it was not before, with what stops there; because a sentence in the consumer sweep got the trace made in only some runs, and a required list in all, on two drafts, one of them not the draft it was written from. A stop wider than today's is also stated as a break, because all five runs with the list on the first draft left the break at its old, narrower cost. Two clauses are rejected on their measurements: the author ranking a promise's breaches ranked them the wrong way, and naming the safe error of a claim an agent decides had little to mend (§ Promises that cannot both hold).
- 2026-12-20: the 2026-12-19 wording test's hits stand on a blind re-score as well as the hand scoring; because the record called that scoring not blind, and a fresh agent scoring blind against the same key matched the hand scores once two swapped rows were corrected.
- 2026-12-19: a step no run has shown, in the premise or in a mechanism the design proposes, is measured as the premise is, on a stand-in where the real run costs; because three campaigns argued on paper over such a step that a cheap stand-in later settled, and a wording test showed the clause putting the probe before the presentation where the earlier text did not.
- 2026-12-17: the premise is measured on each production route that reaches the behaviour, naming any not measured; because a probe at the one layer an incoming item named was taken for every route, and a wording test showed the clause finding the layer in front where the earlier text did not.
- 2026-12-17: an unstated break restored to what the base did, where that gives up nothing the operator approved, is a fix they are told of, no longer a ruling they give; because its repair only puts back what nobody chose to change (`docs/decisions/branch-review.md` § Purposes in place of lists).
- 2026-12-01: the outcome of the read of 2026-11-30 for the request is recorded: lane requests on rc.3 quoted the approved option, and on rc.1 held only the operator's words on 3 of 5 code lanes. No position changes.
- 2026-11-24: the request file quotes, beside an approval, the option it approved, marked as the controller's text, and beside a message pointing to a document, its path; because branch reviewers found requests holding only approvals, and in many sessions the work is a backlog item or a brief idea the controller expands, so the quoted messages hold little of the goal. The reason a landing's break is stated in the Intent names the branch reviewer's read of it, no longer its goal check, which off the very-small lane it no longer runs (`docs/decisions/evidence-and-findings.md`).
- 2026-11-19: the premise line: the design presentation and the Intent, a lane note's included, state the observation a feature rests on and whether it was measured, a measurement a context-gathering probe can take running before the design is presented and a paid one put as a decision ask; because in at least two features of a sixteen-session read a measurement taking minutes redirected the work after it was built.
- 2026-11-04: a landing that breaks the base, permanently or not, states it in its Intent, the operator sees it at the design presentation and before the landing, and the branch reviewer labels an unstated one that follows from what the branch sets out to do, for the operator to repair or accept by a ruling; because by default a landing could break the base with nobody saying so.
- 2026-11-03: the citations of brainstorming's workspace provisioning use its shortened heading.
- 2026-11-03: the premise-finding route is cited at `skills/redteaming/references/premise-asks.md`, where flip-paths' § Premise findings moved, so a controller handling a premise finding no longer loads the flip paths (`docs/decisions/authoring-crucible.md`).
- 2026-11-03: what binds is cited at its one controller statement, `skills/subagent-driven-development/references/review-terms.md` § What binds in a spec, moved there from flip-paths' opening so every route's controller reads it from brainstorm on (`docs/decisions/instruments.md`).
- 2026-11-03: citations follow the rules to their owners: what binds to
  flip-paths' opening, the measured finding classes to the evidence
  record, where brainstorming no longer states them.
- 2026-11-02: approval strength is recorded in the brainstorm decision
  record alone, the design digest being retired
  (`docs/decisions/operator-steering.md`).
- 2026-11-02: `[LOAD-BEARING]` marks retired: what binds is the
  Constraints & invariants, declared preamble conventions and firm
  decisions, and for a child its entry and the umbrella's Constraints
  and firm decisions; the containment test judges what builds on any
  item; because the marks were used too liberally and rarely fired.
- 2026-11-01: the request moves from a section of every committed
  document to the feature workspace's `request.md`, with no redaction;
  an umbrella's request goes with its workspace at the landing and a
  child's holds only its own brainstorm's messages; because quoting it
  in committed, often pushed feature folders published the operator's
  private messages.
- 2026-10-30: the containment test's exclusions are no longer restated
  here, the record pointing to the test's one home, after an audit found
  the restatement missing the newest; the proposer an entry names is the
  brainstorm decision record's, for attribution only, no rule routing
  on it; a call left to the controller is recorded
  `accepted — delegated to the controller`; a premise finding is a claim
  that the request, the Intent or a firm decision is wrong.
- 2026-10-29: a `## Request` section, outside the binding parts, before
  every spec's, folded document's, lane note's and umbrella's Intent; a
  premise finding goes to the operator at any phase; check 5 traces each
  rule tied to a trigger through every route and phase; after the
  umbrella-specs run and the hypothesis-specs umbrella's entry.
- 2026-10-28: testing a literal-reading ruling, accepted by the
  maintainer at the landing.
- 2026-10-28: sampling in place of a count attributed to the
  maintainer's preference, as the brainstorm record has it.
- 2026-10-28: a ruling on a literal-reading case passes the containment
  test whichever way it goes, after a branch review found the
  controller's own literal application unguarded.
- 2026-10-28: the spec as a hypothesis: firm decisions bind, binding
  text is read for its intent, the controller confirms a scoped
  amendment the containment test finds contained and records it as its
  ruling, a mark names what builds on it and the skills carry none, and
  approvals are recorded `open`, `accepted` or `firm` with a proposer;
  after the maintainer's request and a sample of marks and Constraints
  items after their campaign's close.
- 2026-10-13: flip paths: the scoped amendment and the supersede, stated
  once in a shared reference.
- 2026-10-11: requirements by pointer: the plan's path and task number,
  with no brief extracted.
- 2026-10-01: a rule restated in several places is an interface whose
  consumers are its restating sites.
- 2026-09-27: intent-weighted content: local mechanism deferred at any
  severity, fixes at the text's own altitude.
- 2026-08-06: decision weights: [LOAD-BEARING] marks bind, everything
  else is lightly held.
