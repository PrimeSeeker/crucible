# Routes

## Decision

**Four choices, three presets.** A feature's arrangement is four choices: review before code, the plan's form, per-task review, and inline or subagent execution. The branch review is no choice: every arrangement runs it, at full scope. The routes are presets over the choices, standard the usual one, folded and very small the others, stated in `skills/brainstorming/SKILL.md` § Proposing the arrangement; the other combinations are unsupported, each for the reason the list below gives it.

Each choice is made where its information exists: the preset at brainstorming's present-the-design step; per-task review in the plan, where a task may carry `Review: branch only` (`crucible:writing-plans` § Per-task structure; `docs/decisions/plans.md`); execution per task (`crucible:subagent-driven-development` § Inline mode, and on the very-small lane its reference; `docs/decisions/task-loop.md`). A campaign's width, its seats and rounds, is stated with the preset and then set by the stop rule (`crucible:redteaming` § Stop rule and terminal pass; `docs/decisions/spec-campaign.md`).

**Unsupported**, each for its reason: per-task review with no plan (there are no tasks); a plan phase without a separate plan (the spec campaign reviews a folded one); a campaign on a lane note, or a spec with no campaign (a feature's spec is always campaigned, a note never is; an umbrella approved without a campaign is a spec of its own kind); a lane note with a plan, or a spec with no plan (work that needs a plan takes a campaign preset, and a campaigned spec is planned).

**The preset is the controller's call.** The controller chooses a
preset as it closes the design presentation and states it, naming it,
the overturn answer with its reason and, for a campaign preset, the
reason the fold fits or does not; the operator may veto it, and
approving the design carries it. The preset the approved design
carries is the route entry in the brainstorm decision record, written
for every preset. The very-small lane is entered only by the
operator's approval of the design that proposes it, and the controller
writes its note from that design. The call covers the preset only: a
departure expected later, such as tasks the plan may route to the
branch review alone, is a heads-up. No feature enters a preset
mid-flight; the lane's upgrade hatch is the exception. An umbrella, the document holding an effort of
several features, takes no preset: it is campaigned or approved by what
it carries, and each of its children takes a preset of its own
(`docs/decisions/umbrellas.md`).

**The overturn question chooses.** A feature takes a spec campaign where
overturning a major mechanism after code is reasonably expected, and
none where it is not and one implementer can carry it; the question,
and the two usual cases in which it answers no before any review, are
defined in
`skills/subagent-driven-development/references/review-terms.md`
§ The arrangement questions, and a no for any other reason states that
reason. Width is no test of risk, since the branch review reads the
whole diff whatever its width, but it shapes the arrangement where work
needs coordinating: a settled change one implementer can carry takes
the very-small preset; a settled change that needs several tasks takes
a campaign preset, whose campaign can be expected to stop after its
first round. Between the campaign presets, an overturn expected or not,
folded fits a plan whose tasks are disjoint enough that no seam between
them is worth its own review, and whose entries are short enough for
every seat to read them all, standard the rest. File, line and task counts are not the test.

- **Folded:** spec and plan in one document, `folded.md`, no plan phase,
  and every review instrument unchanged
  (`skills/redteaming/references/folded-lane.md`).
- **Very small:** a frozen lane note (intent, change list, acceptance
  as runnable checks, none searching prose for its wording, out of
  scope; `skills/brainstorming/references/lane-note.md`), implemented inline
  where the change is overdetermined and fits the controller's context,
  by the inline test of `docs/decisions/task-loop.md`, and by a
  dispatched implementer otherwise; the repository's own gates and the
  branch review, with no spec campaign, plan or per-task review
  (`skills/subagent-driven-development/references/very-small-lane.md`).
  The branch reviewer, the lane's first review, runs the goal check
  with the note's Intent and Out of scope against the request in the
  feature workspace
  (`skills/requesting-code-review/very-small-lane-review.md`),
  and rules on a dispatched implementer's concerns, questions and
  proposals, which the controller transcribes to the ledger as leads.
  The scoped re-reviews of its fix waves, which the controller applies
  itself, run on the default role and check the fix itself, not only
  the controller's report of it
  (`skills/subagent-driven-development/re-review-prompt.slots.md`).
  Its NEEDS_CONTEXT or BLOCKED takes the task loop's handling of context
  and reasoning, stated in the lane's own text, and a change too big for
  one implementer takes the upgrade hatch's ask to move to the standard
  route, an answer to stay being the operator's direction on how the work
  continues.
  Where overturning a major mechanism of the change is reasonably
  expected now that it is coded, the upgrade hatch puts staying on the
  lane or moving to the standard route to the operator.
  The rest of `crucible:subagent-driven-development` holds on the lane
  except where the lane's reference says otherwise (that skill's
  § The very-small lane).

**The origin question.** A feature with non-trivial impact may skip
review before code where the overturn question answers no at
brainstorming and the change is one implementer's worth: the mandatory
full-scope branch review, with its goal and premise checks, is the
independent check, and an unsettled mechanism is the risk, not size.
This is a hypothesis, with the evidence and limits below.

**The trivial-edit waiver.** For a change it judges trivial, the agent
may offer in one line to make it without crucible's process, with no
lane and no artifact; the operator's yes covers that edit only, and the
project's own rules still apply (`skills/using-crucible/SKILL.md`).

## Why

### One process for review, lighter documents

The process started uniform: small edits have surprising blast radius,
and in the maintainer's experience no spec had come through its first
review round without a major finding, small ones included (2026-08-07).
That still holds for the review instruments, which is why the folded
lane drops none of them. What was disproportionate on a small change was
the plan phase and oversized panels: in one run the maintainer described,
a change of four file deletions took about 15 agent dispatches, while
its terminal pass caught a real major defect. Findings scale with the
artifact's surface, not the change's, so the fold removes an artifact,
not a check (2026-08-21). Undoing a fold is an operator decision ask on
the supersede path, and the route is known from `folded.md` and the
decision record's entry, with no folded-lane marker written anywhere.
(Basis: the maintainer's preference, for the uniform review; judgment,
accepted by the maintainer, for the fold; a single incident, for the
run.)

### Separable choices

The maintainer observed that a route fixed several decisions together,
"redteaming usage and then width, separate/folded plan and possibly
per-task review usage, direct/subagent execution", that "are correlated,
but don't have to be always aligned" (2026-10-28). (Basis: the
maintainer's preference, for separating them.) Of three forms an agent
offered, presets over the choices, the choices as fields alone, and the
routes plus two toggles, the maintainer took presets ("Agreed on form"),
and the other combinations are unsupported, each for a stated reason.
The step-4 call covers the preset alone because per-task review
needs the tasks and execution needs the task in hand, which only the
plan and the
task loop have. (Basis: judgment, accepted by the maintainer,
2026-10-29.)

Since 2026-11-03, where each choice is made and the unsupported list are stated here rather than in brainstorming's reference for step 4, which keeps the presets, the selector and the proposal: a controller proposing a preset needs neither, and offers only the three presets. The ready reason for refusing an off-preset combination at step 4 goes with them, a minor loss. An agent's proposal, on which the maintainer left the call to the agent. (Basis: judgment, accepted by the maintainer.)

The folded preset was kept rather than retired: about nineteen features
used it, on crucible before its move to this repository and on one other
project. Whether the overturn question leaves it a niche is left for
later. (Basis: measured, for the count; judgment, accepted by the
maintainer, for keeping it.)

A lane note with a plan and a spec implemented with no plan after its
campaign were both left out, each an agent's proposal the maintainer
accepted ("your call", and "Agreed"). Both stay out (2026-11-06): each
would add a route to maintain, and whether the need exists is unchecked.
Every feature with a role file after `compaction-fit` has been a lane
note, though whether a batch among them would have gone better with a plan
is unmeasured, and 44 of 98 spec and plan campaigns stopped after one
round, the shape a settled change takes, for reasons the counts cannot
show. The first was to reopen on its trigger, a settled change campaigned only
to get a plan. As first recorded, the
first had no known use; it has one, a settled change that needs several
coordinated tasks, and is unsupported
for its stated reason, that work needing a plan takes a campaign preset
(corrected 2026-10-30, after the audit,
`docs/decisions/evidence-and-findings.md`). (Basis: judgment, accepted
by the maintainer, 2026-10-29, and for leaving both out, 2026-11-06;
measured, by script over the transcripts on disk of this repository and
one other project, none read by eye, for the 44 of 98.)

That trigger fired in the re-audit of 2026-11-23 (its scope and limits in
`docs/decisions/fix-verification-and-merge.md` § Blind verification): of
the 8 campaigns there that stopped after one numbered round, 5 were settled
changes campaigned only to get tasks, their route entries or design
messages expecting no overturn. Those five still merged 2 to 4 MAJORs each
in that round, and whether a later stage would have caught them was not
checked then. So a lane note with a plan had met the condition that reopens
it, and waited on that check. (Basis: measured.)

A reader then judged, for each BLOCKER or MAJOR of those five campaigns,
who would have met it without the campaign. Of round 1's 15 MAJORs, 3 would
plausibly have met the implementer and 2 the branch reviewer. 3 would
have been built in or acted out silently: two gaps in the safety of the
work's own steps against the production database, the tables at risk
holding only test residue, and one rule whose effect shows only in the
product's output. For 6 the reader could not tell, 3 of them leaning
silent, and for one the build would have been the same either way. Of the 17 the
round-0 pre-pass staked, 1 BLOCKER and 16 MAJORs, 12 would have met the
implementer, 1 the task reviewer and 3, plausibly, the branch reviewer,
with 1 undetermined; a blind re-judging and a read of every round 0 since
are in `docs/decisions/spec-campaign.md`. None
of the 32 would have overturned something other tasks built on; three meant
about a task's rework. In those features the 12 branch-review passes raised
no BLOCKER or MAJOR, and the task reviews 4 MAJORs, all on documents or
records. Those stages did meet three defects of the kind round 1 raised,
failure paths in the code as built, one of which the campaign had answered
as harmless; none met a failure path the spec's own text defined wrongly,
the campaigns having removed those beforehand, so that cannot be counted
either way. The campaigns' seats took 1.39 million of those features' 4.29
million seat output tokens, each campaign's seat on another host and the
controller not counted.

So a lane note with a plan is rejected: it would save about a third of such
a feature's seat output and give up the findings no later stage is placed
to meet. The case against, as put to the maintainer: 9 of the 15 verdicts
are silent or undetermined on one reader's judgment of what did not happen,
and the two gravest concern the work's own handling of the operator's
database, which an instruction outside a campaign could also cover. An agent's
recommendation, which the maintainer accepted. The five were selected
because each stopped after one round, the later stages ran on specs the
campaigns had already corrected, and the read's other limits apply (above).
(Basis: measured, each verdict a reader's judgment; judgment, accepted by
the maintainer, 2026-11-23.)

### Whose call the preset is

Until 2026-11-19 the operator confirmed or vetoed the preset, and the
controller never declared one. A read of sixteen sessions of one code
project, twelve days of work, counted about 400 decisions put to the
operator; the route, the campaign's shape and whether to run another
round made up 56 of them, the largest housekeeping group, and none drew
a departure from the recommendation. The controller now chooses and
states the preset, which the operator may veto, and the approval of the
design carries it. Until 2026-11-23 the very-small lane kept the
operator's approval of its note, as the design it would carry. Since
then the same approval of the design carries the lane as it carries the
other presets; what sets the lane apart is that the design must propose
it and that this approval licenses implementation directly, no campaign
gate following it (§ The very-small lane). Nothing converts a feature
to a lighter preset later: the fold and the lane are entered only
through the route entry, and the paths out stay the unfold, the late
split and the upgrade hatch. The controller's proposal; the maintainer
answered "OK" to it, which the controller read as acceptance and said
so. (Basis: measured, by reader seats over the session transcripts,
which this repository does not hold, for the count; judgment, accepted
by the maintainer, for the change.)

### What the fold fits

The fold entered on 2026-08-21 for a small change, judged by its shape
with thresholds rejected, and relied on that size to keep the
whole-document read cheap. The 2026-10-29 rewrite worded it as a plan of
one or two tasks with no seam worth its own review, a folded design
being minor enough to steer at the gate with no digest, a reason that
lapsed with the digest (2026-11-02). On 2026-11-03 the maintainer noticed
a controller justifying standard by "more than 1-2 tasks" and placed the
boundary at the difficulty of decomposition, a plan of many mostly
disjoint tasks qualifying: the plan phase reviews the decomposition
(ownership, order, seams, acceptance mapping), and a disjoint plan
leaves it little to find. A count measures neither that nor the fold's
own cost, which grows with the task entries' length whatever their
seams: every implementer and reviewer in a folded plan's task loop reads
the whole document, where on standard each reads the plan's header and
its own task, and the plan half is written before a campaign chosen
because an overturn is expected. Neither cost has been measured against
a plan phase's. (Basis: measured, for the history, by reading the
2026-08-21 lane's spec in the repository crucible was developed in
before its move here, the arrangements design's D2 and
`docs/decisions/operator-steering.md`; the maintainer's preference, for
judging by the decomposition; judgment, accepted by the maintainer, for
keeping a length condition and for the wording.)

The branch review found the test's reach left open: a settled change
needing several tasks took standard because only the campaign presets
carry a plan, which stopped ruling folded out once the count went. Such
a change takes either campaign preset by the same test: the
decomposition argument holds unchanged, and with no overturn expected
the plan half written before the campaign is at less risk still. A
proposal of either campaign preset gives the reason the fold fits or
does not, since the reason the maintainer found off was a standard
one's. (Basis: judgment, accepted by the maintainer, who left both calls
to the agent.)

### The overturn question as the selector

The effort that brought it began with the maintainer's question, "is
routing features with potentially non-trivial impacts through very small
lane sound?", and the maintainer proposed the criterion: "do we
reasonably expect major mechanisms to be overturned further down the
line?", which "probably also should be used as the primary very-small
trigger - say, for lack of major mechanisms, or overdetermined
decisions" (2026-10-28). (Basis: the maintainer's preference, for the
selector, approved as a hypothesis like every approval, never firm.)

The test it replaced measured size: the two small routes qualified by
the change's novelty, reach across subsystems and touch on
[LOAD-BEARING] content, and were told apart by whether a design decision
deserved review before code, so a change with non-trivial impact whose
mechanism was already settled went to a campaign for its size. The
question replaces both. Width moved to the plan and execution choices,
where coordination is what it costs. The [LOAD-BEARING] clause went:
shipped specs are frozen, and under an umbrella a change to its
binding content is already a binding change with its own path; the
residual, a lane outside any umbrella changing what another feature in flight builds on, is
accepted as rare and visible at the merge. The alternatives offered were
the question plus a blast-radius limit, and the shape test kept beside
the question. (Basis: judgment, accepted by the maintainer, 2026-10-29.)

From 2026-10-29 the branch reviewer's Lane Fit asked the same question
of the diff, keeping its verdict words because other files, and
features in flight on older installs, read them. (Basis: judgment,
accepted by the maintainer, 2026-10-29.) The upgrade hatch's
stop-and-ask line asks it now (below).

The umbrella the maintainer approved had reworded the threshold, and
the skills followed it; on 2026-10-30 it returned to the
maintainer's own words, "reasonably expected", which the README's
"likely" already matched. The audit
(`docs/decisions/evidence-and-findings.md`) also found step 4 stating
the selector absolutely, no campaign wherever the reference's two cases
held, and then overriding it for a settled change that needs several
tasks, and giving an unsupported reason for leaving out a campaign on a
lane note or a spec with no campaign. The two cases are now the usual
grounds for a no, not the only ones, a no on other grounds stating
them; the selector keys on the answer, a no taking no campaign where
one implementer can carry the work; and the reason given is that a
feature's spec is always campaigned and a note never is, an umbrella
approved without a campaign being a spec of its own kind. The wider
question of how far the choices separate closed on 2026-11-06, with both
arrangements left out (§ Separable choices). An agent's proposal, which the
maintainer accepted. (Basis: judgment, accepted by the maintainer, for
returning to the maintainer's original words and for the rest;
measured, for the audit's findings.)

### The origin question's answer

The answer rests on the branch review: it is mandatory on every
arrangement, reads the whole diff, may raise premise findings and, on
the very-small lane, checks the goal against the request
(`docs/decisions/evidence-and-findings.md`). Two probes, read from
records outside this repository (session transcripts, the repository
crucible was developed in before its move here, and one other project's
feature folders), bear on it, as aggregates this tree cannot reproduce:

- Under the hypothesis-specs umbrella, the effort's own spec campaigns
  were stopped by the overturn question three times, after one, one and
  two panel rounds. Nothing the later phases found overturned a major
  mechanism: seven MAJORs came after the stops, each closed by one fix
  wave; one reshaped a decision, a widening the mandatory branch review
  caught; and every post-stop spec-level MAJOR whose origin could be
  traced was drift from a recent fix. The contrast case, umbrella-specs,
  ran four rounds under the earlier trigger: rounds 1–3 each overturned
  a mechanism, no readout foresaw the next, and the gap that escaped, a
  rule whose trigger never fires, is one the overturn question does not
  judge.
- Across 109 features' histories on crucible and one other project
  (2026-10-28), branch reviews staked a BLOCKER or MAJOR on 41% of
  very-small lanes against 24% of planned routes, and caught both
  premise-level MAJORs that task reviews let through; on one project a
  small change on the full route cost about 36 million input-equivalent
  tokens against about 10.6 million for five fixes in a direct-fix
  session (§ The very-small lane).

Limits: three stops, all prose changes to crucible's own skills, with
no counterfactual; the controller made each stop call and wrote the
readout justifying it, and terminal passes found readouts shaded toward
done in all four campaigns, one stop basis among them overstated. No
probe bears on whether a feature with no review before code ships
worse; the branch review is where its cost lands. (Basis: measured, for
the probes; judgment, accepted by the maintainer, for the answer.)

### The very-small lane

Measured on crucible's runs on one project (2026-09-27), in
input-equivalent tokens (input 1×, cache write 1.25×, cache read 0.1×,
output 5×): a small mechanical change on the full route, a 700-line spec
with its campaign, per-task review and branch review, cost about 36
million, 23% of it implementation; a direct-fix session with no spec and
an iterated branch review landed five fixes for about 10.6 million, and
its first scoped re-review caught a major defect the first fix had left
open. So for a change with nothing left to decide before code, the diff
is the review object and the branch-review loop iterates on it to its
severity floor. The comparison offers no counterfactual for what a spec
round would have caught. (Basis: measured.)

Since 2026-10-30 the lane implements inline only where the inline test
every route uses holds, the change overdetermined and fitting the
controller's context, in place of the context test alone
(`docs/decisions/task-loop.md`, which gives the reasons). (Basis:
judgment, accepted by the maintainer.)

The note binds through its intent, acceptance and out of scope; a
departure from its change list is logged, and where overturning a major
mechanism is reasonably expected once the change is coded, the operator
chooses: stay, or move to the standard route, never to the folded one,
whose entry comes before any artifact is written. The note and the
lane's ledger carry a `Lane: very-small` line. (Basis: judgment,
accepted by the maintainer.)

The lane's reference states only the lane's differences from the rest
of `crucible:subagent-driven-development`, whose other rules hold on the
lane. Until 2026-12-02 the skill's opening said the opposite, that the
rest applied to the lane only where the lane's section said so; read
that way, every rule the reference does not repeat, such as the
narration line and the dispatch composition, would lapse on the lane,
though the reference is written as a list of exceptions to those rules.
Whether a controller acted on that reading was not looked for. (Basis:
judgment, accepted by the maintainer.)

Nothing checked the lane's goal premise, whether the note's Intent is
what was asked. The maintainer found it "especially concerning for the
very-small, where we don't have independent review of the premises, but
it doesn't seem worth to introduce a redteam round" (2026-10-28). Lane
Fit gained the goal check beside its other verdict, read against the
note's quoted request
(`docs/decisions/evidence-and-findings.md`): an agent's proposal, which
the maintainer accepted. (Basis: the maintainer's preference, for the
aim; judgment, accepted by the maintainer, for the form.) Since
2026-11-01 the request is quoted in the feature workspace's
`request.md` rather than in the committed note
(`docs/decisions/the-spec.md`). Since 2026-11-02 the goal check is the
branch review's own, run on the lane with the note's Intent, and Lane
Fit is gone (below).

The skill text rewrite's audit found Lane Fit's shape verdict returning
"exceeds" twice in about 42 lane reviews, both on one lane
(`docs/crucible/2026-11-01-skill-text-rewrite/umbrella.md`). The
verdict went, its goal half being the branch review's goal check, and
the hatch became one stop-and-ask line, which the controller raises, a
reviewer's finding or question or its own reading prompting it: the
operator chooses between staying and moving, and on a move the answer
is the route entry and brainstorming starts with the note and the
existing diff, proposing no preset. The hatch's ledger line went with
the rest of its procedure.
(Basis: the umbrella's D3, the controller's proposals on the audit's
counts, accepted by the maintainer, 2026-11-01.) What the move keeps
was found while the spec was written: without the lane's records moved
aside, the standard route's execution would find a ledger naming the
note and escalate it as another run's. So the lane's whole `sdd/` moves
aside as `sdd-lane/`
(`skills/subagent-driven-development/references/very-small-lane.md`).
(Basis: judgment, accepted by the maintainer: the agent's proposal,
approved at the campaign gate; for moving the whole `sdd/`, the
maintainer left the call to the agent, 2026-11-02.)

In the re-audit (§ Separable choices), 13 of the 34 features that reached a
branch review ran on the lane, their first reviewed ranges from 4 files to
34, one growing from 10 files to 16 and over 2,000 added lines. Two outgrew
the lane, judged by passes, waves and severity: one drew a BLOCKER and two
MAJORs at its first pass and ran four waves, one of whose tests overwrote
live state on the operator's machine; the other ran five passes and four
waves on one recurring class of finding. Neither was raised as a shape
problem, the stop-and-ask line was never used, and both landed on the lane,
the operator approving or delegating the waves past the cap. The lane's 13
features drew 1 BLOCKER and 6 MAJORs at the branch review, in 3 features,
against 1 MAJOR in 14 folded features and 2 in 7 standard ones. (Basis:
measured, the two sightings a reader's judgment.)

The lane gets no check for a change outgrowing it (2026-11-24). The
boundary is judgment by nature, and in the two sightings the signals that
mattered belonged to other mechanisms: a recurring class of finding is a
fresh look's sign (`docs/decisions/model-roles-and-effort.md` § A fresh
look), and the test that overwrote live state ran before any review, as it
could have on any route. The first reason is the maintainer's, put to the
controller as a question on its recommendation, the second the
controller's answer to it. (Basis: the maintainer's preference, for the
first reason; judgment, accepted by the maintainer, for the second.)

Until 2026-11-03 the move also linked the lane's ledger from the standard route's as a predecessor, and the plan phase's close carried the lane's open findings, at their staked severity, and its unruled leads to the standard route's branch reviewer, so that the lane's rulings, departures and leads reached a close readout. That carry-over sat in text every standard run reads, the plan phase's close, the branch reviewer's template on every pass and Finish, to serve a move whose trigger fired twice in about 42 lane reviews (above), with no completed move in this repository's feature folders. It went: the brainstorm the hatch invokes takes the lane's open findings, unruled leads and departures in its incoming document, beside the note and the diff, and the lane's rulings no longer reach the final close readout, a minor loss. An agent's proposal, on which the maintainer left the call to the agent. (Basis: measured, for the trigger's count; judgment, accepted by the maintainer.)

A change too big for one implementer moves to the standard route on the
upgrade hatch's ask, as a settled change needing several tasks already
takes a campaign preset. Staying used to split the change across fresh
implementers, one per part, with a resume from the report's sections
(2026-11-04). That went on 2026-11-05: no run had used it, the feature that
added it had raised the skill's prose budget by 194 words, of which its
removal returned 68, and its last full pass found seams in what its
previous wave had added, such as a stopped part reading as finished. A
settled oversized change now pays for a campaign or waits for the
operator's direction on staying, which, as the ask states, leaves the
branch review as the first review and the fix waves the controller's
unless that direction says otherwise. An agent's proposal, which the
maintainer accepted, withdrawing the acceptance of the split.
(Basis: judgment, accepted by the maintainer.)

From 2026-10-07 the note and the lane proposal shared one gate: a
separate gate re-presented decisions just made and never showed the note
whose acceptance binds the reviewer. (Basis: judgment, accepted by the
maintainer.)

Since 2026-11-23 the note is not shown. On the two lane features of
2026-11-21 and 2026-11-22 the controller showed the design in a few
numbered items and wrote the note fuller, recording the difference as its
own call, and the maintainer read the note as the reviewer's document:
"The note is mostly for the final review, I believe?" The operator now
approves the design that proposes the lane, as on the other routes, and
the controller writes the note from it. In exchange the branch reviewer's
goal check reads the note's Out of scope with its Intent against the
request, so an exclusion of something asked for is found. A committed
note stays frozen, a change to its binding parts the operator's decision:
the controller often writes the lane's diff, and would otherwise edit the
checks its own work is judged by. The cost: the controller alone writes
the standard the lane's one review holds the work to, and nobody sees it
before code. This withdraws the reason of 2026-10-07 for showing the
note. (Basis: the maintainer's view, for whose document the note is;
judgment, the controller's proposal, accepted by the maintainer.)

Since 2026-11-23 a note's Acceptance takes no check that searches prose
for its wording. Acceptance is runnable checks, and a check of the state
a change brings about must fail on the tree before it; for prose that
produced searches for exact sentences. On one of those two features, two
of six checks searched for sentences the branch reviewer then improved,
and since Acceptance binds, each rewording took the maintainer's decision
and a re-pin of the note; the searches passed on every run of both
features. The Intent now states such an outcome and the reviewer judges
it, the rule this repository already applies to its tests (`AGENTS.md`,
Authoring rules). The cost: a prose change has no check that fails before
it and passes after. (Basis: a controller's process notes on two
features; judgment, the controller's proposal, accepted by the
maintainer.)

In the read of 2026-11-30 (its scope and limits in
`docs/decisions/fix-verification-and-merge.md` § Blind verification), 5
of the code project's 14 features that reached a branch review ran on
the lane, about 36% against 13 of 34 before, and drew no BLOCKER or
MAJOR there, against 1 MAJOR in 3 folded features and 1 in 6 standard
ones. Every route was the controller's proposal, the operator changing
none; two changed after approval on the controller's own call, one to
standard with no operator word after the notice. Four of the five lanes
ran in sessions with the controller on the default role's model, all
backlog batches the operator had picked as small. Crucible's own 7
features in those days all ran on the lane, and 4 of their 17 full-scope
passes raised a MAJOR, in 2 features. Of the 12 lane notes, written
without being shown, 3 departed from the design the operator approved,
all on crucible's own, and 1 was borderline; each departure's controller
disclosed it. None of the 29 goal checks called one a mismatch: on 3 of
the 5 code lanes, on rc.1, the request held only the operator's words,
so the check could compare the note only with an approval, and in one
case the reviewer described the departure without calling it one, the
controller then putting it to the operator, who re-ruled. No lane review
found the Out of scope excluding something asked for, and no lane pass
labelled a finding `premise`. One outcome a note required, in an
Acceptance item, landed uncarried, recorded as a departure and
disclosed, one was borderline, and the branch review caught four before
landing, two of them at MAJOR. Four times a controller ruled alone on a
committed note's binding text: three left the note and recorded a
departure, and one edited the note's Intent after the handoff to
execution, crediting its choice of a word to an operator's "your call"
the operator never wrote. One of crucible's own lanes outgrew the lane,
by the reader's judgment: six passes and five waves, with three MAJORs
on one ruling, its
fix growing into a change to the landing on every route, which the
controller met with decision asks offering exits and never the move to
the standard route, and no reviewer raised the shape. (Basis: measured,
by one reader, the departures and the outgrowing that reader's
judgment.)

Whether the lane or the folded route better serves a change to text
alone is unsettled. Two such features of similar size, built back to
back on crucible itself, took 27 seat runs on the folded route and 6 on
the lane, and none of the lane's three full-scope passes raised a
BLOCKER or MAJOR; one pair settles nothing, and the folded feature
changed review mechanics on every route while the lane's replaced no
mechanism. Of the 2 features above whose passes raised a MAJOR, one,
forecast to overturn nothing, re-shaped the landing's merge, which every
route builds on, while every reviewer answered the overturn question no.
What the folded feature's spec campaign found that a branch review would
have missed, and whether the overturn question should also weigh what an
overturn costs where the branch is text, stay unsettled: on 2026-12-03
the maintainer was unsure how they could be settled without a controlled
comparison of the routes on like changes, which is expensive, and left
them so. The overturn question stays as it is. (Basis: one pair and one
read, measured; the maintainer's ruling.)

Since 2026-12-02 the lane's scoped re-reviewer runs on the default role,
runs the focused tests covering each fix and reads the files the
changed lines name or call. The controller applies each wave's fixes and
writes the fix report, so a re-reviewer taking the report's quoted runs
and reading only the diff checks the author's account of the author's
own fix. In one lane run on crucible itself, every wave fixing prose,
the wave-1 re-reviewer, on the bounded role, passed its wave after two
tool calls, and the next full-scope pass found a new defect in that
wave's fix. The re-reviewers of the next two waves and of a fourth the
operator opened past the cap ran on the default role, told by the
controller to check the changed text against what it describes and to
run the covering tests, and each found a defect in the controller's fix
that the controller had missed. A prose fix's covering tests are
structural, so those catches came from reading. A defect a re-review
lets through costs a full-scope pass and a wave, more than a
default-role re-review. Dropping the lane's re-review for the full-scope
pass alone was the other option, and a second run could have told the
role from the instructions and from chance; the maintainer chose the
default role and the tests on the agent's recommendation, and the
reading past the template's read scope on its further one. The role and
the reading are not told apart. (Basis: a single incident; judgment,
accepted by the maintainer.)

Since 2026-12-03 those focused tests are the ones the fix report names
or, where it names only a package-wide run, those that exercise or read
the changed files, and the lane's fix report names each fix's focused
tests apart from the gate run. Until then the re-reviewer was told to
run the covering tests the report names within the suite bound, and the
controller, who runs the gates at each wave, could name the full suite
alone, which the bound forbids a seat to run. In one lane run on
crucible itself the report named only the full suite; the re-reviewer
said its instructions conflicted and ran the tests that read the
changed documents instead. Either change alone would close that run's
gap: the re-reviewer's holds whatever a report names, the report's
removes the cause. The maintainer chose both and raised the word cap
for them rather than cutting elsewhere. (Basis: a single incident;
judgment, accepted by the maintainer.)

### The waiver

A trivial change is a typo, a comment or wording the operator dictated;
if the work turns out larger, the agent stops and returns to the
operator. The maintainer's ruling of 2026-10-07 chose an offered waiver
over two alternatives: no route for trivial edits at all, which keeps
the overhead, and an agent-declared route, which hands the agent the
judgment the router exists to check. On 2026-10-12 brainstorming's hard
gate was left as written: the waiver is offered before brainstorming
loads, and the router's precedence line ranks the operator's yes above
any skill. The waiver is unmeasured. (Basis: the maintainer's preference,
for the ruling; judgment, accepted by the maintainer, for the hard
gate.)

## Rejected

- **A lane note with a plan, or a campaigned spec with no plan** (§ Separable choices); the first met its reopening condition on 2026-11-23 and was rejected the same day, on a check of what its campaigns' first rounds found.
- **Splitting a lane change across fresh implementers**: no run used it,
  and several tasks already take a campaign preset (§ Why).
- **One uniform process for every change**: on a small change the plan
  document, not the review, was the disproportionate part, and a change
  with nothing left to decide before code is best reviewed as its diff
  (§ Why).
- **Choosing a preset by file, line or task counts**: a count measures
  neither the risk, an unsettled mechanism, nor the fold's limits, the
  plan's seams and length (§ Why).
- **The shape test**, and the split of the small routes by whether a
  decision deserved review before code: both measured size, not risk;
  and the overturn question beside a blast-radius limit or beside the
  shape test (§ Why).
- **The choices as fields with no presets, or the routes plus two
  toggles** (§ Why).
- **A separate gate for the lane note** (§ Why).
- **Showing the lane note for the operator's approval**, the rule until
  2026-11-23, and **searching prose for its wording in a note's
  Acceptance** (§ The very-small lane).
- **No route for trivial edits, or an agent-declared one** (§ Why).

## What a project may change

The waiver never skips the project's own rules, worktrees and tests
included. The operator's instruction files and direct requests outrank
the skills (the router's precedence line), so a project can rule out a
small preset or the waiver for its work.

## Changes

- 2026-12-03: whether the lane or the folded route better serves a change to text alone is recorded as unsettled, with its figures, and the overturn question stays as it is; because the maintainer was unsure how it could be settled without a controlled comparison of the routes, which is expensive. No position changes.
- 2026-12-03: the very-small lane's re-reviewer runs the focused tests covering each fix, the report's or, where it names only a package-wide run, those exercising or reading the changed files, and the lane's fix report names focused tests apart from the gate run; because a report naming only the full suite left the re-reviewer a run the suite bound forbids, in one run.
- 2026-12-02: the very-small lane's scoped re-reviewer runs on the default role, runs the covering tests the fix report names and reads the files the changed lines name or call, on the agent's recommendation the maintainer accepted; because on the lane the fix report is the controller's account of its own fix, and in one run a bounded-role re-reviewer taking it as given missed a defect while default-role ones told to check found one in each later wave.
- 2026-12-02: the rest of SDD holds on the very-small lane unless the lane's reference says otherwise, and the skill's opening no longer says it applies only where the lane's section says so; because the lane's reference and `crucible:subagent-driven-development` § The very-small lane already took that default, the reference being written as a list of exceptions, and the narrow reading would drop every rule the reference does not repeat.
- 2026-12-01: the outcomes of the read of 2026-11-30 are recorded: the lane's share and its branch-review findings; lane notes written without being shown departing from the approved design in 3 of 12, each disclosed, none called a mismatch by a goal check; no exclusion of something asked for found; a controller editing a committed note's Intent alone; and one lane outgrowing itself, unraised. No position changes.
- 2026-11-24: the very-small lane gets no check for a change outgrowing it, its reasons recorded, no position changing: the boundary is judgment, and in the re-audit's two sightings the signals that mattered belonged to other mechanisms, a fresh look's sign and a test that ran before any review. The origin question's answer notes that the branch reviewer checks the goal on this lane alone (`docs/decisions/evidence-and-findings.md`).
- 2026-11-23: a lane note with a plan is rejected, no longer waiting on a check, on an agent's recommendation the maintainer accepted; because a reader of the five settled-change campaigns judged that of their 15 round-1 MAJORs 3 would have been built in silently and 6 could not be placed, against 5 a later stage would plausibly have met, while the campaigns took about a third of those features' seat output.
- 2026-11-23: a lane note with a plan has met the condition that reopens it, 5 of 8 one-round campaigns in the re-audit's runs being settled changes campaigned only to get tasks, and is not built yet, since those five still merged 2 to 4 MAJORs each in round 1 and whether a branch review would have caught them is unchecked: an agent's recommendation the maintainer accepted. What the lane did without Lane Fit's shape verdict is recorded.
- 2026-11-23: the very-small lane is entered by the operator's approval of the design that proposes it, and the controller writes the note from that design, no longer showing it for approval; the branch reviewer's goal check reads the note's Out of scope with its Intent; because on two lane features the controller showed the design and wrote the note fuller, and the maintainer reads the note as the reviewer's document. A note's Acceptance takes no check that searches prose for its wording; because two such checks each cost the maintainer's decision and a re-pin when a reviewer improved the sentence, and none ever failed.
- 2026-11-19: the preset is the controller's call, stated with its reasons as the design presentation closes, which the operator may veto and the design's approval carries, the route entry recording it, in place of the operator's confirmation; the very-small lane is still entered only by the operator's approval of its note; because in a read of about 400 decisions over sixteen sessions of one code project the 56 on the route, the campaign's shape or a further round drew no departure.
- 2026-11-06: a lane note with a plan and a campaigned spec with no plan stay out, no longer waiting in the backlog, and the wider question of how far the choices separate closes with them; because each would add a route, whether the need exists being unchecked. The first's trigger stands in § Separable choices.
- 2026-11-05: a change too big for one implementer no longer stays on the lane by splitting: moving to the standard route is the upgrade hatch's ask, and an answer to stay is the operator's direction; because no run had used the split and its reviews kept finding seams in it.
- 2026-11-04: staying on the lane for a change too big for one implementer splits it across fresh implementers, one per part, in order, each told to append to the report and that the note's Acceptance is the last part's to meet, its ledger line naming the part and a resume starting at the first part with no report section, because nothing said what followed that answer; the ask states that the branch review stays the first review and the fix waves stay the controller's, and the answer to stay accepts both, since a split is wider than the lane's fit assumes.
- 2026-11-04: the lane states what follows a dispatched implementer's NEEDS_CONTEXT or BLOCKED, with a ledger line for an operator ask it raises, since that handling lived in the task loop's text, which the lane does not load; a change too big for one implementer joins the upgrade hatch's question.
- 2026-11-03: a settled change needing several tasks takes folded or standard by the folded test, no longer standard alone, and a proposal of either campaign preset gives the reason the fold fits or does not; because "only the campaign presets carry a plan" stopped ruling folded out once the task count went, and the reason the maintainer had found off was a standard proposal's.
- 2026-11-03: the folded preset fits a plan whose tasks are disjoint enough that no seam between them is worth its own review and whose entries are short enough for every seat to read them all, in place of a plan of one or two tasks, and task counts join file and line counts as no test; because the maintainer found a controller justifying standard by a task count, which measures neither what the plan phase reviews nor what the fold costs.
- 2026-11-03: the citation of brainstorming's arrangement section uses its shortened heading.
- 2026-11-03: where each choice is made and the unsupported combinations, each with its reason, are stated in this record, moved from `skills/brainstorming/references/proposing-the-arrangement.md`, which keeps the presets, the overturn question and the proposal; because a controller proposing a preset at step 4 needs neither, and the ready reason for refusing an off-preset combination, which goes, is a minor loss.
- 2026-11-03: on the upgrade hatch's move the lane's `sdd/` still moves aside as `sdd-lane/`, but the standard route's ledger no longer links it as a predecessor and the plan phase's close no longer carries the lane's open findings and unruled leads to the branch reviewer; the brainstorm the hatch invokes takes them, and the lane's departures, in its incoming document; because the carry-over sat in text every standard run reads to serve a rare move, and the loss, the lane's rulings missing from the final close readout, is minor.
- 2026-11-03: the arrangement questions' citation follows their move from the shared seat reference to `skills/subagent-driven-development/references/review-terms.md`, a reference of their own, so a controller that applies them no longer loads the seat rules.
- 2026-11-02: the shared seat reference's citations follow its rename
  to `seat-rules.md`.
- 2026-11-02: the branch reviewer's Lane Fit section, its shape
  verdict (EXCEEDS SHAPE, WITHIN SHAPE) and its goal verdict (GOAL
  MATCHES, GOAL DIFFERS) go, its goal half being the branch review's
  goal check, run on the lane with the note's Intent, and the
  branch-reviewer card's `lane` selector no longer names Lane Fit;
  the upgrade hatch becomes one stop-and-ask line, the operator's answer
  its route entry, its `Hatch:` ledger line and the rest of its
  procedure going; on a move the lane's `sdd/` is moved aside as
  `sdd-lane/` and linked as the standard route's predecessor, its open
  findings and unruled leads carried to that route's branch reviewer;
  because the skill text rewrite's audit found the verdict firing twice
  in about 42 lane reviews, both on one lane.
- 2026-11-02: the exceptions to entering a preset mid-flight drop the
  operator-confirmed downshift, a late `Review: branch only` mark, which
  the containment test no longer excludes (`docs/decisions/plans.md`).
- 2026-11-02: the digest gate is the campaign gate, and the very-small
  lane's list of what it lacks drops the design digest, which is retired
  (`docs/decisions/operator-steering.md`).
- 2026-11-02: the reason the size test's `[LOAD-BEARING]` clause went
  names an umbrella's binding content, no longer its marks, which are
  retired (`docs/decisions/the-spec.md`).
- 2026-11-01: the lane note no longer carries the request, which the
  feature workspace's `request.md` holds, and Lane Fit's goal check
  reads it there; because the quoted request in committed feature
  folders published the operator's messages.
- 2026-10-30: the overturn question asks whether an overturn after code
  is reasonably expected, the maintainer's words, its two cases the
  usual grounds for a no rather than the only ones; step 4 keys on the
  answer, for work one implementer can carry, with a supported reason
  for a spec always campaigned and a note never; a lane note with a
  plan has a known use and is unsupported for its stated reason,
  correcting "no known use"; the lane implements inline only where the
  change is overdetermined, replacing the context-only test; after an
  audit of the hypothesis-specs umbrella.
- 2026-10-29: the routes became presets over four choices, each made
  where its information exists, the step-4 proposal naming a preset and
  the route entry written for every preset; the overturn question
  replaced the shape test and the "worth reviewing" split as the
  selector, and Lane Fit asks it of the diff; the origin question's
  answer is recorded with its evidence and limits; after the
  maintainer's observation that the choices need not align and proposal
  of the overturn criterion.
- 2026-10-29: the lane note carries the request, and the branch
  reviewer's Lane Fit checks the note's Intent against it beside the
  shape check and rules on a dispatched implementer's leads; after the
  maintainer's concern that the lane's premises had no independent
  review.
- 2026-10-28: an umbrella takes none of the three routes, since it has
  no plan or code of its own; its review follows what it carries, and
  its children take routes of their own.
- 2026-10-13: the folded lane: spec and plan in one document, every
  review instrument unchanged, the route known from `folded.md` and the
  decision record.
- 2026-10-12: the very-small lane: a frozen lane note, review moved to
  the diff, the repository's own gates.
- 2026-10-12: the trivial-edit waiver, offered by the router before
  brainstorming loads.
