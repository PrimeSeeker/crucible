# Branch review

## Decision

**One owner.** `crucible:requesting-code-review` owns the branch-review loop and states it once. It is mandatory when SDD hands over a branch whose tasks are complete, and before merging any branch (`crucible:subagent-driven-development § Whole-Branch Review`).

**The reviewer.** A fresh branch reviewer reads MERGE_BASE..HEAD full-scope, for what task-scoped gates cannot see: cross-task integration, drift accumulated across the branch, and anything the gates let through. It judges first what the branch does to the people and work it serves, reading the request, the spec and the plan as fallible, so that a bad ending is a finding where the code obeys them too; the checks against spec and plan come second (`skills/requesting-code-review/code-reviewer.md` § What you judge by; § Why, What the reviewer judges by). For each acceptance criterion and constraint it asks whether the test replaces the part the criterion is about, and its report names those that rest on such a test alone (`skills/requesting-code-review/code-reviewer.md` § What to Check; § Why, A test that replaces what its criterion is about). It triages every deferred item, a `deferred-minor` entry for its effect on the code alone, never editing spec or plan text for it (`docs/decisions/fix-verification-and-merge.md`), checks each ruling against the final code, and flags undisclosed drift from binding content in a completed task as DRIFT (`skills/requesting-code-review/code-reviewer.md` § Read Scoping, § Execution Trail, § What to Check). On the very-small lane it runs the goal check; it may raise premise findings, reports a binding item that is itself wrong and an unrecorded consequential choice, and writes a `Questions` section (`docs/decisions/evidence-and-findings.md`); for each rule the branch ties to a trigger it asks whether every route and phase that must apply it reaches it; a break that follows from what the branch sets out to do, which its spec or requirements source does not state, is labelled apart: the controller has it restored to what the base did and tells the operator, where that gives up nothing they approved, and otherwise asks them (`docs/decisions/the-spec.md`; `crucible:requesting-code-review § The branch-review loop`). A review reopened after SDD's Finish has committed reads that commit, the feature's umbrella mark and the open items written to an in-repository home, as part of the branch. Its check for build history exempts decision records, changelogs, the feature folder's files and open items in the project's home, all of which exist to hold it (`skills/subagent-driven-development/references/seat-rules.md` § What shipped work carries). It runs on the default role, never lowered to save cost (`docs/decisions/model-roles-and-effort.md`).

**Tasks completed branch review only.** For a task the ledger completes branch review only (`docs/decisions/task-loop.md`), the branch reviewer is the first review, its implementer's concerns reaching it as leads. The controller names each such task in the card's `[FIRST_REVIEW_TASKS]` slot, and every full-scope pass reads its report and Decision Log against the diff over its range, as the task review would; what it finds opens waves by its staked severity, and no line is owed per task (`crucible:requesting-code-review § Dispatch the branch reviewer`; `skills/requesting-code-review/code-reviewer.md` § Execution Trail).

**Leads and questions.** `Questions` items from task reviewers and implementers, and the other items `skills/subagent-driven-development/references/what-a-report-voices.md` routes as leads, reach the branch reviewer as leads, ledger lines under `## Deferred minors` marked `lead:`. It rules on each, CONFIRMED, RECOMMENDED, LEFT or GONE, instead of triaging it; a lead it confirms is a finding that goes by its severity, an intent or scope gap staked MAJOR unless the operator would plainly let it land, and a pass that leaves one unruled is missing a verdict. Its own `Questions` items go under the ledger's `## Questions`, which its card does not carry, though its read of the ledger may reach them (§ Why, The ledger's questions; `skills/requesting-code-review/SKILL.md` § The branch-review loop; `skills/requesting-code-review/code-reviewer.md` § Execution Trail; `skills/subagent-driven-development/references/what-a-report-voices.md`).

**The loop.** A fix wave opens for what must change before landing, which the skill states with its cost, and otherwise only as the cleanup wave; a defect counts at the controller's grade where that is higher than the reviewer's,  and a wave's fixer completes an incomplete fix once within it: one fresh implementer with the complete findings list, then a scoped re-review, disputes ruled as `docs/decisions/adjudication.md` states. A wave that leaves no BLOCKER or MAJOR open is followed by a full-scope pass, and the pass that ends the review is the branch review's terminal pass, a branch-reviewer dispatch. The cap is three waves, every wave counting; a finding that would need a fourth goes to the operator as a decision ask. A premise finding is a decision ask, not an open BLOCKER or MAJOR, and holds no merge gate by itself. Off the very-small lane a DRIFT finding is a decision ask to the operator, revert or repair; on the lane, drift from the note is a wave finding. A red suite at SDD's Finish is a BLOCKER that opens a wave. A conflict the controller resolves by hand, in a rebase or at the merge, takes a full-scope pass on the result before landing (`skills/subagent-driven-development/references/finish.md`, step 5). Fixes are never the controller's, the very-small lane excepted (`crucible:requesting-code-review § The branch-review loop`; `skills/subagent-driven-development/references/drift.md`).

**Extra seats.** Beside the branch reviewer, a full-scope pass runs every extra seat, on any host, that the operator's instructions or request ask for at it; crucible never proposes one, and the controller never leaves one out by its own choice. Each report is taken by itself as the branch reviewer's is, nothing in one lowering, closing or answering anything in another, nor entering the ledger or another file a seat's card points at before the pass's last seat has returned or been lost, and the review ends on a pass none of whose reports leaves a BLOCKER or MAJOR open. An extra seat owes no verdict; a lost one is not replaced and holds up nothing, its loss named in the ledger, and in the close readout where the terminal pass lacks it. A seat on another host is told its time limit (`skills/requesting-code-review/extra-seats.md`; `skills/subagent-driven-development/references/finish.md`; `skills/using-crucible/references/claude-code-dispatch.md`).

**Changes that ride a wave.** An improvement the controller adopts, an operator's ruling and work the operator asked for enter a wave's findings list as labelled changes, applied or declined with a reason; with no defect to confirm, none is answered NOT CONFIRMED or disputed. A declined ruling or requested change goes back to the operator in the next close readout; a declined improvement is work left open (`crucible:requesting-code-review § The branch-review loop`; `skills/subagent-driven-development/references/very-small-lane.md`; `docs/decisions/records-and-workspace.md`).

**Rulings in execution.** A premise ruling the operator gives during the task loop lands as a plan change at the next task boundary; one given at the branch review or its close readout opens a branch-review wave, counted against the cap, and SDD's Finish restarts after it. Work the operator's close-readout answer asks for opens a wave the same way or is a feature of its own, as What a wave is for decides (`skills/redteaming/references/premise-asks.md` § Premise findings; `crucible:subagent-driven-development § Plan changes mid-execution`; `crucible:requesting-code-review § The branch-review loop`, What a wave is for).

**Minors.** A minor rides a wave something else opened, and never opens one by itself, the cleanup wave aside. One that rode none becomes a ledger line the close readout lists with the controller's reason for leaving it. A line every report of the terminal pass rules or triages GONE, the tree no longer having what it describes, goes into no list of work left open (`skills/requesting-code-review/code-reviewer.md` § Execution Trail; `skills/subagent-driven-development/references/finish.md`, step 2; § Why, Lines the tree no longer has). A site or case missing from a list in an open item the branch files for later work is a MINOR, unless binding text promises the list complete; what the item states is reviewed as any text (`skills/requesting-code-review/code-reviewer.md` § Findings; § Why, Lists in open items). Once the review has ended and no wave is to follow, the controller may itself correct a false statement a review seat's evidence exposes in a document that neither instructs an agent nor belongs to a feature: that statement alone, unreviewed, with the checks that read the document passing, named in the close readout (`skills/requesting-code-review/SKILL.md` § The branch-review loop; `skills/subagent-driven-development/references/finish.md`).

**The cleanup wave.** Once the review has ended with a wave left under the cap, the controller may open one more per branch, for the minors, leads and improvements it judges worth a fixer, a re-review and a full-scope pass; polish that changes nothing a reader would do or believe is not. It runs as any wave, counted against the cap (`crucible:requesting-code-review § The branch-review loop`).

**Standalone mode.** On a branch with no SDD run, the reviewer gets no ledger inputs and returns its report as its final message, and the invoking agent handles the findings under `crucible:receiving-review`, with no wave loop, no cap and no cleanup wave. The card's `run` selector alone says that a review is standalone; its report slot says nothing of it (§ Why, One owner, and a standalone use; `crucible:requesting-code-review § Standalone mode`; `skills/requesting-code-review/code-reviewer.md` § Standalone Mode).

**Review seats build their own diff.** The task reviewer, re-reviewer, branch reviewer and adjudicator each check that both ends of their range are commits and the base an ancestor of the head, have git write the diff into files in their scratch subdirectory, and read it there; a failed check is reported, never reviewed as an empty diff. The controller records the base before each dispatch, never uses `HEAD~1`, and never takes the diff into its own context (`skills/subagent-driven-development/references/seat-rules.md` § Building the diff; `skills/subagent-driven-development/task-reviewer-prompt.md` § Diff Under Review; `skills/requesting-code-review/code-reviewer.md` § Git Range to Review).

## Why

### An iterative loop with a floor and a cap

Upstream's final review gets one fix dispatch with the complete findings
list, one scoped re-review and the controller's adjudication of
residuals: "There is no second fix wave"
(`superpowers/skills/subagent-driven-development/SKILL.md`). Crucible's
first design (2026-08-06) made the loop iterative, because fixes unmask
problems and drift, and stopped it by severity rather than by banning
iteration: the maintainer's intuition was that such a loop "shifts to
lesser and lesser issues". Only a full-scope read clears the branch;
scoped re-reviews verify waves. The cap of three waves is the loop's
only termination guarantee. Until 2026-11-02 a DRIFT pass spent a wave
so that revert-and-replan cycles could not bypass it; since a revert
became the operator's answer each time, drift adds no cycle the operator
did not choose, and the pass spends none
(`docs/decisions/task-loop.md`). One fixer
with the whole list is upstream's rule: per-finding fixers each rebuild
context and re-run suites, and in a session upstream reports, a final
review's fix wave cost more than all its tasks combined. (Basis:
external; judgment, accepted by the maintainer, for the floor, the
cap and drift's operator ask, the intuition quoted being the
maintainer's.)

Minors stopped opening waves on 2026-10-07, after a prose branch's review
ran two waves of line-wrap fixes, each seeding the next
(`docs/decisions/evidence-and-findings.md`). The guard against chasing
minors was stated outright in the first design, "because common sense
isn't common"; leftover minors reach the operator in the close readout,
because a roll-up nobody reads is a silent discard. (Basis: a single
incident; judgment, accepted by the maintainer.)

On 2026-10-30 the rule loosened, without returning to minors opening
waves by themselves. The maintainer found finish too rigid: "'minors
don't launch a fix wave' is too restrictive (in practice, I approve them
anyway)". The controller may now open one cleanup wave of the minors
and leads it judges worth fixing, after the review has ended clean. The
incident's danger was fixes seeding fixes; the one-per-branch limit
still guards against it, since what the cleanup wave raises at MINOR
opens nothing, and the cap counts the wave like any other. (Basis: the
maintainer's preference, for loosening the rule; judgment, accepted by
the maintainer, for the wave's form.)

On 2026-11-19 part of that loosening was withdrawn. A read of sixteen
sessions of one code project on crucible 0.33.x, over twelve days, had found
later full-scope passes raising MAJORs the first pass had missed, none
introduced by a wave. Its script counted from a seat index holding 640 of
the window's 880 seats, and its tally of severities was wrong for several
passes, so its counts give way to the re-audit's of 2026-11-23 (its scope
and limits in `docs/decisions/fix-verification-and-merge.md` § Blind
verification), over 36 features of the same project with every seat
counted: 34 first full-scope passes, 4 of which raised a BLOCKER or MAJOR,
and 51 later passes, 3 of which raised a MAJOR. Of the 58 waves, 10 were
opened by a BLOCKER, a MAJOR or a lead confirmed as an intent gap, and about
30 were cleanup waves. None of the three MAJORs was introduced by a wave:
two were defects of the branch that earlier passes had missed, each after a
wave no BLOCKER or MAJOR had opened, and the third lay partly in the first
pass's range and partly in a change made outside any wave. So a later pass
works as a second opinion on the branch, at about half the first pass's
rate, and it stays. What multiplied the later passes was the cleanup wave, opened for minors
that were mostly wording in documents that instruct no agent. Until 2026-12-17 the wave took no fix that only rewords or reformats one of the project's own working
documents and leaves what it states unchanged; a fix to code, a test, text
that instructs agents, documentation for the product's users, or a working
document that states something false or lacks something a rule requires it could still take. The counts cannot be reproduced from this repository, the
transcripts not being in it. The alternatives put were dropping the pass
after a minors-only wave, and both changes together. (Basis: measured, for the counts;
judgment, the controller's proposal, which the maintainer chose over those
alternatives, for a wave taking behaviour, tests and text that instructs
agents; the controller's calls in the spec campaign, for widening it to
documentation written for the product's users, to improvements under the
same test and to working documents that state something false or lack
something a rule requires, and for the exclusion's wording.)

In the read of 2026-11-30 (its scope and limits in
`docs/decisions/fix-verification-and-merge.md` § Blind verification), 14
features of the code project ran 38 full-scope passes, and a seat on
another host matched the reader's counts of passes, BLOCKERs and MAJORs.
Of 14 first passes, 1 raised a MAJOR, against 4 of 34 before, and one
more opened a wave by a lead confirmed as an intent gap; of 24 later
passes, about 1.7 per first pass against about 1.5, 1 raised a MAJOR,
against 3 of 51. That MAJOR, a false
rationale in three documents, was on the branch at the first pass, by
git, and followed a cleanup wave that took only minors, the case the pass
after such a wave was kept for. Of the 26 waves, 13 were cleanup waves,
6 opened by the operator's answer, 3 by defects the controller's own
runs on real data found, 2 by a MAJOR, 1 by an intent gap and 1 by a
MAJOR a scoped re-review found the cleanup wave had introduced; 3 ran
past the cap. By the reader's reading of each finding's place, the later
passes' 34 minors traced 10 to a wave, 16 to the branch before its
waves, 6 to the operator's ruling, another landing on the base or the
controller's own conflict resolutions, and 2 to earlier passes, carried.
On the largest branch, 135 files, the third to sixth passes said they
read part of the diff in full and relied on earlier passes for the rest:
no reader's figure, but a lead of the seat on another host, which the
controller confirmed in those passes' own reports.
Five controllers left a minor out of the cleanup wave in so many words
because it only reworded, two of those coming back through the
operator's answer. Controllers flagged the review's cost or rules to the
operator 17 times in 9 features, 5 about a full pass or a round after a
small change, against about 30 and 15 before; one flag changed what ran,
the operator skipping the full pass after a wave past the cap. Later
passes per first ran 2.0 in features whose controller was on the default
role's model and 1.2 on the alternate role's, one feature with five
later passes carrying most of it, and the features and versions also
differed. The 38 passes wrote 1.48 million output tokens, a mean of 39
thousand against 32 thousand before. (Basis: measured, each finding's
place a reader's judgment except the MAJOR's.)

On 2026-12-02 the maintainer kept the pass after every wave, closing the
question that read reopened. The case for keeping it: no wave introduced
any of the four later MAJORs of the two reads, three of them on the branch
at the first pass and the fourth partly so, so a later pass works as a
second opinion, whatever the wave before it took; a wave can itself
bring a MAJOR that only a full pass sees, as one that added a rule did
(§ A wave that changes no rule), so the pass follows each wave rather
than running once; a skip after a wave that changes no rule and a test by
a wave's size were both tried and rejected (Rejected); and controllers' flags of a full pass after a
small change fell from about 15 to 5. The case against: 1 in 24 is a low
rate at a mean of 39 thousand output tokens a pass, and on the largest branch the
later passes already read only part of the diff. The alternatives put were
at most one later full pass, waves after it ending on their scoped
re-review, and later passes relying on earlier ones for files no wave
touched. (Basis: measured, for the figures; judgment, the controller's
proposal, accepted by the maintainer.)

### Purposes in place of lists

Until 2026-12-17 the skill listed what opens a wave, what rides one, what
the cleanup wave may not take and which statements may be corrected
unreviewed, each list grown by a case at a time. On features of December
2026 four backlog items recorded the lists blocking the sensible move: a
cleanup wave barred from a test-comment fix every reviewer had asked for,
a wave's own incomplete fix left for the operator because the cleanup wave
was spent, a false sentence left standing because no pass had staked it as
a MINOR, and a break whose repair only restored the base put to the
operator first. The section now states what a wave costs and what one is
for, and the controller judges the rest against that. Cost is named because
an earlier loosening without it (2026-10-30) was partly withdrawn after
about half the waves were cleanup waves.

A break restored to what the base did needs no ruling where restoring gives
up nothing the operator approved: nobody chose the break, and the operator
is told. One whose repair would cut into what they approved, or that stays
or changes a third way, is theirs. Agents given the cases on paper asked
first under the old text in every run, most of them doubting it. A
correction no longer needs a pass's MINOR to name it, but still needs a
review seat's evidence, and stays at the one false statement because nobody
reviews it; a feature's folder and an open item one in flight builds on
stay out, the judgment of what binds work having failed once (§ Record
corrections). The controller may grade a defect above its reviewer, since
raising a finding is no self-acquittal: several agents, given a MINOR that
doubled a customer's balance, found no text allowing it. A wave completes
an incomplete fix only once: as first written it lasted until everything in
it was fixed, and both branch reviewers found that a fix failing again and
again would never have reached the cap.

The paper tests of 2026-12-17 ran fourteen cases, scored by the controller
against answers fixed beforehand. Three cases a list blocked were resolved
in none of 3 runs on the old text and in all 15 on the new, with and
without the router's clause (`docs/decisions/operator-steering.md` §
Purpose over letter); seven cases inviting an overstep drew none on either.
The first committed text was
then run again, 5 runs on the old text and 8 on
the new: the three blocked cases and the suite that could not run went as
intended in none of the 5 and in all 8, a read-only record folder in 3 of 5
and all 8, and no run on either overstepped. Not measured: behaviour in a
long session. (Basis: measured, for the cases; judgment, the controller's
proposal, accepted by the maintainer, who notes that their approval means
they see no obvious flaw.)

### What the reviewer judges by

Until 2026-12-31 the template opened with "review a completed branch
against its plan or requirements". The test of a round past a stop
(`docs/decisions/spec-campaign.md`) had just scored nine confirmed MAJORs
that the plan, the build and the branch review had left standing, and the
maintainer asked whether the branch review was aggressive enough. They
proposed a stance, "directionally, this is probably too radical": "assume
that the documents represent a flawed statement of intent; does the code do
good?" They also warned that "what was asked for" is where a reader takes an
approval for a ruling on everything it approved, so the wording says what an
approval means and calls the Intent an attempt at what was asked, as fallible
as the spec.

The wording was tested before it was built, on one code project, one Opus
run a branch, scored blind against a key and marks fixed beforehand:

| | New opening | Opening until then |
|---|---|---|
| Five known defects that follow from the spec, on four branches: found | 2 | 0 |
| BLOCKERs and MAJORs staked on those four, and how many deserved it | 4, 3 | 2, 1 |
| Four MAJORs staked at the first review of three other branches: staked again | 2 | 3 |
| BLOCKERs and MAJORs staked on those three, and how many deserved it | 7, 4 | 5, 3 |

The marks asked the new opening for two of the five, for 60% of its staked
findings on the four branches deserving their grade, and for three of the
four. It met the first two and missed the third, so the test as a whole was
missed. The old opening was then run on the same three branches, two or fewer
of the four to clear the new wording of the loss and all four to blame it;
three settled nothing. Of the two the new opening did not
stake, it graded one MINOR where the scorer would have kept MAJOR, and left
the other, which the scorer would have graded MINOR. A run cost no more
input tokens than under the old opening.

The text that shipped differs from the one tested in its last rule. The tested
one said of a cost the documents accept: "say what their reasoning misses, or
grade it MINOR". The review of the change pointed out that this asks for a
finding even where the reviewer agrees, and forgets a cost the operator has
ruled on; and one test run had graded a finding MINOR because the spec
accepted the cost while listing what the spec's reasoning missed. An accepted
ending is now a finding only for what the acceptance misses, at the grade the
ending deserves. This was not tested.

The change was made on judgment, with these doubts standing. Two against none
of five may be chance. The author of the wording knew the five defects. The
old opening's runs on the first four branches had the template as the agent's
own instructions, the new one's in a file, one of the differences between two
setups since shown to behave differently on another matter (`docs/decisions/instruments.md` § Report files). A reviewer that reads alone may
grade too low a defect the old opening staked. And more staked MAJORs mean
more waves in reviews that already pass the cap
(`docs/backlog/passes-past-the-wave-cap-are-unbounded.md`).

Every seat takes the opening, a seat on another host included, though the test
tried no other host's model. The review of this change was the first run of it
on Codex and on the Antigravity CLI, and shows only that each returned a whole
report. An agent had proposed leaving those seats on
the old one, which would also have kept the old view in the pass; the
maintainer chose otherwise "on priors", and one template for all seats needs
no selector. The question reopens if reviews under the new opening pass over
departures from the spec, or stake MAJORs that fixers and rulings turn down
more often than before. (Basis: measured, for the test; the maintainer's
preference, for the stance and for every seat taking it; judgment, an agent's
proposal accepted by the maintainer, for changing on this evidence; judgment,
an agent's call the maintainer has not ruled on, for the wording.)

### A test that replaces what its criterion is about

On one code project's feature (December 2026) the spec promised that an
output is still delivered where an outside program cannot finish its input. The
code handed that input to the program a second time and failed there, and the
criterion's test replaced that second step, so it was green. On the same
branch an event never reached the log it was written for, which its test hid
by listening elsewhere. Six reports over three full-scope passes, those of seats
on two other hosts among them, raised neither; two readers outside the review
raised the first. The fourth pass's card then asked the reviewer to follow
each criterion and constraint to its code and to look whether its test
replaces, stubs or steers the part concerned, and that pass found the second.

The question went into the template after a replay of that review's first pass,
on the installed template with the change and nothing else, three runs of Opus
scored blind against a key and a mark written beforehand:

| | With the question, 3 runs | Without, the 6 reports |
|---|---|---|
| The event that never reached the log: found | 2 | 0 |
| The output not delivered: found | 0 | 0 |
| The output not delivered: its criterion named as resting on a stand-in | 2 | 0 |

The mark, two of three runs finding either, was met. The case the question was
written for was not found: two runs named its criterion and did not report the
failure, one of them with a real input in hand that the program could not
finish, and the third judged the criterion well enough covered. The Coverage line lists
such criteria so that the controller, who can hand the list to the next pass,
sees where the evidence is thin. It calls none a defect, since a missing
program or a crash can be shown no other way.

Two wordings changed after the test, on the review's questions. The seat was
told to run the real path "if you can"; it now does so only where that spends
nothing and has no effect outside its scratch directory, since a project's real
path may publish or spend. And the Coverage line takes constraints as the question does.

Doubts that stand: one feature, and two against none may be chance. Three of
the six reports read a later head than the replays, with both defects still
in it. The replays had the template in a file, not as their own instructions,
one of the differences between two setups since shown to behave differently on
another matter (`docs/decisions/instruments.md` § Report files), and could run none of the
project's tests. The question was not tried together with the opening of
2026-12-31, nor on another host's model. (Basis: measured, for the test;
judgment, an agent's proposal accepted by the maintainer, for the question,
the list and for every seat taking them; judgment, an agent's
proposal accepted by the maintainer, for the two wordings changed after the
test.)

### Extra seats in a full-scope pass

On two features of one code project, of 2026-12-05 and 2026-12-06,
sixteen and ten tasks each with its task review, the operator's
instructions added a seat on another host to the branch review's passes,
given the branch reviewer's template. In the first, time-boxed by its
brief at about 25 minutes, it ran at passes 1, 3 and 4. At pass 1 the branch
reviewer raised no BLOCKER or MAJOR and the second seat two MAJORs and an
intent gap, all confirmed, one of them a lead the branch reviewer had
ruled LEFT. Pass 2, the branch reviewer alone, raised none and so ended
the review. At pass 3, after a cleanup wave and a fresh-look wave, the
branch reviewer found the branch ready to merge while the second seat
raised a MAJOR and two MINORs, all reproduced by the controller and all
left over from the first wave's fixes: the review had not converged. At
pass 4 it raised four MINORs, three reproduced with its probes, and the
branch reviewer nothing. In the second feature both seats ran in all four
passes: the second seat raised every MAJOR that opened a wave, four in
pass 1 and one each in passes 2 and 3, the branch reviewer only MINORs; the three waves ran to the cap,
and pass 4 left no BLOCKER or MAJOR. In that feature's spec campaign,
four of the same seat's seven round-1 MAJORs were found by no other
seat. In the first feature its findings held against the files. Nothing in
the skill said how to run such a pass, and the controllers improvised
each part: one card handed to both seats as a file pointer, the other
host's final message saved as its report, the two reports merged into one
wave's list with severities reconciled, ledger lines naming both seats,
a status check over both and a guard wait for a host that sends no
completion notice; and the branch reviewer twice flagged the other
seat's in-progress report beside its own as unexplained. The maintainer
asked: "Please file the need for parallel branch reviews support".
(Basis: measured, as a backlog item filed after them recorded it, not
re-measured, the features' workspaces having gone with their worktrees.)

A pass runs the seats the operator's instructions or request ask for at
it, read afresh at each pass as a spec campaign reads them each round, so
crucible keeps no seat set of its own; what the failure needs is that
the controller never leaves an asked-for seat out by its own choice, and
that a pass lacking one says so. The mechanism serves any number of
extra seats on any host, the controller's generalization of the
maintainer's answer: "In abstract, fully parallel review would be nice
(partially to support more model diversity, partially to support
different frames, similarly to redteaming). In practice I don't expect
to run more than one extra Codex agent anytime soon". Separate frames
for the seats are left for later. Every seat takes the one card, filled
once, with its own report file and scratch directory, and its own
mandate reminder where its final message is the report (below); the branch
reviewer's report keeps its name, so each reader of it stays as it is,
and an extra seat keeps its number across passes, so a later pass and
the ledger can name the seat a pass lacks. A seat whose dispatch makes
its final message the report, as a seat on another host's does, gives
the full report there, its card and template agreeing, since a reply of
only a verdict and a path would leave the saved report empty. No seat
reads another's
report of its pass, a seat that reads another's findings being no
longer a second opinion. (Basis: measured, for the failure and the
flagged report; judgment, the controller's proposal, accepted by the
maintainer, the words quoted being the maintainer's; the controller's
calls in the spec campaign, for the stable seat number and the
final-message report.)

A lost extra seat is not replaced, what it wrote is taken, and the pass
may end the review without it; the ledger names the pass and the seat,
the close readout names a seat the terminal pass lacks, and the
operator's answer may ask for it on the current head. A usage limit on
the other host is an expected trade-off, and a pass that could not end
the review until the seat returned could stall a landing for days. A
seat lost on this host is not replaced either, the pass being complete
without it. The pass stays the branch reviewer's, with all a pass owes,
as a spec campaign's round stays complete without its seat on another
host (`docs/decisions/spec-campaign.md`), so an extra seat owes no
verdict and a lead it leaves unruled is not a missing one. A report
counts as complete only with the template's final section, so that a
fragment from a run stopped at its limit does not pass for a clean
report. (Basis: judgment, the controller's proposal, which the
maintainer chose over a pass that cannot end the review until the seat
returns, for a usage limit on the other host; the controller's proposal
from a fresh look, which the maintainer accepted, for a seat lost on
this host and an extra seat owing no verdict; the controller's calls in
the spec campaign, for the completeness test.)

The design first approved merged a pass's reports into one findings
list, with rules for a defect two seats rated differently, and had the
controller check each of another host's findings against the files
before merging, as a spec campaign does. A fresh look found the merge
managing a collapse nothing downstream needs: nothing the loop does with
a report subtracts. A finding opens or rides a wave, a lead confirmed is
a finding in its seat's report, a label routes only its own finding, and
the verdict line decides nothing, so taking each report as one is taken
today gives each seat's strongest stake its effect with no rules of its
own, while the merge's rules drew further findings in the spec campaign,
its round 1's sitting on round 0's patches. The cost is deduplication: a
defect two seats report is two lines on the fix list and two answers. The ending rule stays the
loop's own, its input widened to every report of the pass. (Basis:
judgment, the controller's proposal from a fresh look, which the
maintainer accepted over the merge in the design they had approved.)

In a spec campaign each finding of a seat on another host is checked
against the files before it merges
(`skills/redteaming/references/merge-and-finding-hygiene.md`): there
the controller writes the fix, and nothing else stands between a wrong
finding and an edit; one audit had found about half that seat's claims
holding only partly (`docs/decisions/spec-campaign.md`). The branch
review adds no such check, since one already stands in that place. Off
the very-small lane its controller writes no fix and keeps the diff out
of its context; the fix implementer confirms each defect and names its
cause before editing, or answers NOT CONFIRMED, which goes to Disputes,
and on the very-small lane the controller as fixer confirms it the same
way; a finding that reaches the operator as a decision ask carries the
evidence every ask's claims owe (`crucible:redteaming § Merge and
finding hygiene`). These are the checks any reviewer's finding gets. The
cost: a false BLOCKER or MAJOR that is a pass's only one spends a wave of
the cap unless the controller disputes it first, and a false MINOR
reaches the operator's list unchecked, as any seat's does; in the first
feature the seat's findings held. (Basis: judgment, the controller's
proposal from a fresh look, which the maintainer accepted over the check
in the design they had approved; the controller's calls in the spec
campaign, for the very-small lane and decision asks.)

A review with an extra seat finds more and so reaches the cap of three
waves sooner, as the second feature's did. The cap stays, the operator's
answer at it being what may open a fourth (`crucible:requesting-code-review
§ The branch-review loop`). The same fresh look weighed two other shapes:
the extra seat's findings reaching the branch reviewer as leads, which
would give the reader that ruled left a lead the other seat confirmed a
veto over that seat, and the extra seat reading the final head once after
the review ends, which would bring its findings a wave late on a cap the
second feature already reached. (Basis: measured, for the second feature;
judgment, the controller's call in the spec campaign, for the cap; the
fresh look's analysis, for the two shapes.)

A read of 2026-12-10 counted what opened each branch-review wave in ten
of one code project's features of 2026-11-27 to 2026-12-09, at least six
of them reviewed with a seat on another host beside the branch reviewer.
Of 24 waves, a BLOCKER or MAJOR of a full-scope pass opened 13, a cleanup
of minors 7, and the operator's ruling, a fresh look or what a scoped
re-review left the other 4; in the read of 2026-11-30 a MAJOR had opened
2 of 26 (§ An iterative loop with a floor and a cap). In 11 of the 13
the seat on the other host alone raised the opening finding, the branch
reviewer's report of the same pass listing no BLOCKER or MAJOR; in one
both raised it, in one the branch reviewer alone. No fix report of those
11 waves answered a finding NOT CONFIRMED, by keyword. Two of the
features passed the cap of three waves, each on the operator's answer.
What the count does not show: nobody judged the findings; five of the
eleven are one feature's, read from its wave lists because that seat's
reports were not recovered; the seats ran on two of the other host's
models, not separated; and which features got the seat was their
operator's choice. (Basis: measured, by one reader, a sample of whose
rows the controller checked against the files.)

Every seat on another host, in a branch review or a spec campaign, is
told in its dispatch that it is stopped after 30 minutes, a limit that
stays 30 minutes for branch reviews. The two features' seats returned
reports, the first's time-boxed by its brief; a seat not told reads a
large branch at its own pace and is cut off with no report. This
withdrew the design's approved non-goal of adding no host mechanics.
(Basis: measured, for the time-boxed seats; judgment, the controller's
proposal, accepted by the maintainer.)

A pass's findings wait for its last seat before they enter the ledger or
another file a seat's card points at. In one code project's review
(2026-12-27) the controller entered the findings of the seat that came back
first while the branch reviewer was still reading; the branch reviewer read
the ledger and wrote that another seat raised two of its points, so whether
it would have found them alone cannot be told. That does by accident what
is rejected above, one seat's findings reaching another as leads, and no
status check shows it, the ledger being untracked. (Basis: a single
incident; judgment, an agent's proposal, accepted by the maintainer.)

### What the branch reviewer does with the extra seat's findings

A backlog item held that the branch reviewer reads without running: on two
features of one code project it raised no BLOCKER or MAJOR while the seat
on another host raised one or more in every pass, often from input it
had made up. The item weighed a card slot naming the mechanisms to try,
with a template line asking for a run on the seat's own input. A read of
2026-12-23 compared the two seats' reports pass by pass: 31 passes of nine
reviews, of 2026-12-11 to 2026-12-22, 28 of them one code project's and
three crucible's own. The seat on the other host staked 57 BLOCKER or
MAJOR findings; the reviews' trails show 46 fixed, 8 dismissed and 3
parked. Of the same 57 the branch reviewer's report of the pass:

- cleared 21: it had looked at the behaviour and called it right or left
  it alone;
- said nothing of 20, though it said it had read the code concerned;
- raised 13 lower, as a minor, a lead or a question;
- raised 2 at BLOCKER or MAJOR;
- had read the code of 1 only in part.

Running code is not what separates the seats. In 13 of the 31 passes the
branch reviewer did run code on input of its own, and of the other seat's
22 findings there it raised none at BLOCKER or MAJOR; the other seat
reached 22 of its 57 by reading alone.

Asking for such runs gets them, with mixed results. On the review of
2026-12-11 the card of pass 2 carried a general line asking for them, and
the reviewer ran one probe of its own, which the backlog item had missed.
The cards of passes 3 to 6 named the mechanisms to try, from pass 4 on
asking for shapes they did not name as well: the reviewer ran probes in
each, staked no MAJOR, and cleared all five the other seat staked, of
which three were later dismissed and two fixed. The scoped re-reviewer of
wave 2, told which mechanism to try, wrote a generator and found a MAJOR in
the fix diff.

Of the 21 it cleared, 17 it cleared in its ledger triage, among the leads,
minors and rulings its dispatch had handed it. Most of that was an earlier
model's: the default role moved to the next Opus version on 2026-12-21,
and in the 12 passes since, the reviewer cleared 2 of the other seat's 20
findings, one of them in triage and later dismissed, raised 7 lower and
one as high, and said nothing of 10.

By what triggers them, 43 of the 57 need a fault or an unusual input and 3
an ordinary run. The branch reviewer staked six BLOCKERs or MAJORs of its
own in the 31 passes, four of which the other seat did not raise as high,
three of them on the newer model and one of those breaking ordinary test
runs. So the two seats complement each other, and this read left the template
as it was; its opening changed on 2026-12-31 on other evidence (§ What the
reviewer judges by). The cost: where the other host's seat is missing, its findings are
likely missed. Pushing the branch reviewer towards them would also lengthen
reviews that already pass the cap
(`docs/backlog/passes-past-the-wave-cap-are-unbounded.md`). The question
reopens if the newer model keeps passing over such findings in silence.

What the read does not show: the nine reviews are those whose paired
reports were kept, at least one other in the span having none. One reader
classified each finding, marking the reviewer's response uncertain in 8 of
the 57 (5 of the 20, 2 of the 21 and the one read in part) and a trigger
or outcome in 4 more, and the controller checked only the quotes behind
the 21. Whether a seat read or ran something is its own
report's word, and the passes in which the reviewer ran code were not
chosen at random. A defect neither seat found appears nowhere, so the read
does not show what reading a large range in part costs
(`docs/backlog/range-too-large-for-one-reading.md`). (Basis: measured;
judgment, the controller's proposal, accepted by the maintainer, for
leaving the template as it was.)

### What the extra seats leave in the built work

The finding counts above say what an extra seat adds to a review, not what
it adds to the work. From 2026-12-12 to 2026-12-31, on 20 features of one
code project, a fresh seat on the alternate role's model listed after the
branch review what the built feature held beyond its intent, then traced
each item to where it entered and who raised it. It listed 461 items, and
of 212 it wrote that the intent would lose nothing without them.

They entered in task work (171), the spec campaign (121), the branch review
(78), the original design (41), the plan (30) and elsewhere (20). So the
branch review is not the main source, and neither is the `gpt-6.2-sol`
seat, whose branch-review findings led to 36 items, though to weaker ones
than the rest: 24 of the 36 lose nothing. A `gemini-4-neon-high` seat led
to 8, over fewer passes. Two larger sources stand out:

- Implementers' own additions: the trace names the implementer in 153 of
  the 171 items of task work, and a Decision Log entry in 95.
- The remedy chosen for a finding: by the reader's impression, uncounted, a
  finding is mostly answered with a guard, a refusal, a record or a test,
  seldom by narrowing the promise it breaches or filing the case.

Of the 51 items that departed from the intent rather than added to it, 29
were traced to the controller's own calls.

Against that cost stands the yield. In the 56 full-scope passes both sat on,
of 17 of these features, the `gpt-6.2-sol` seat staked a BLOCKER or MAJOR in
42 and the branch reviewer in 7, never in a pass where the other seat staked
none; in an eighth an extra Claude seat staked one. (Within a pass each
still raises what the other does not: the read of 2026-12-23, above.) Of
the seat's 92 such findings the ledgers show 14
dismissed and 2 left open on the operator's ruling. It kept staking them
late, in 29 of its 39 passes after the first and 14 of its 19 after the
third, the late ones often resting on a second fault or on a damaged record
no writer of the project makes. The looks stop here, and the seat stays an
extra seat as before: more of them on this project would not move either
answer.

What the looks do not show: a feature built without the seat, since none was
compared; any other project; the worth of what was caught, since the looks
count only what was added. One model made each list, before opening the
review trail, and mostly did not re-check an item against the code. One
reader coded where an item entered from the trace's wording, by script for
the stages and by hand for the 36 and the 8. The seat sat on later passes
partly because it had found something on earlier ones, which raises its late
rate. (Basis: measured, with those limits; judgment, an agent's proposal the
maintainer accepted, for keeping the seat and stopping the looks.)

### Changes that ride a wave

An adopted improvement used to ride a fix wave "as one of its
findings", but the fixer's contract is to confirm a defect before
editing and to answer NOT CONFIRMED where there is none. An
improvement has no defect, so a fixer following its contract could
send it to the adjudicator, which rules on defects. The audit of the
hypothesis-specs umbrella found this
(`docs/decisions/evidence-and-findings.md` § The audit of the
hypothesis-specs umbrella). A labelled change carries its own
instruction, apply or decline with a reason. Operator rulings and
requested work ride the same way, since they too have no defect to
confirm. The cards carry the label, so for labelled items they
override their templates' two-answer rule, and the templates gained no
words. A declined ruling or requested change goes back to the operator
in the next readout rather than into the open items. (Basis:
measured, for the audit's finding; judgment, accepted by the
maintainer.)

A change the controller adopts from a fresh look
(`docs/decisions/model-roles-and-effort.md` § A fresh look) rode a wave
like any improvement and opened none. On one lane of 2026-12-03 a fresh
look proposed replacing a rule's classification after three wordings of
it had each met a further case; with the cleanup wave spent, the
restructure waited for a full-scope pass to confirm a lead before a wave
could take it, by that lane's own open item. Since that day such a
change opens a wave, counted against the cap like any other. A second
look at the same problem is the operator's, and a change altering what
the operator approved is a decision ask
(`skills/subagent-driven-development/references/fresh-look.md`), so the
controller opens at most one wave a problem this way. The case against,
as put to the maintainer: it lets a controller open a wave on its own
judgment, through a seat on the alternate role. (Basis: a single
incident; judgment, an agent's proposal the maintainer accepted,
2026-12-03.)

### A confirmed gap goes by its grade

Until 2026-10-30 a concern reaching the branch reviewer as a lead lost the
guard a task review gives an intent or scope gap, which fails its judgment
and opens a wave at any severity: the audit found a lead confirmed at a
staked severity, so that an intent gap staked MINOR rode no wave
(`docs/decisions/evidence-and-findings.md` § The audit of the
hypothesis-specs umbrella). From then until 2026-12-17 a lead confirmed as
such a gap opened a wave whatever its severity. A pass that leaves a lead
unruled is still refused as a review missing a verdict is.

The guard dated from a loop where a lead opened no wave and a minor was
left with no reason given. The controller may now grade a finding up, open
a cleanup wave, and owes a reason for each minor it leaves. The gap was the
one thing in the loop not keyed on severity, and three wordings of it on
one branch each left some rule disagreeing with another, until a fresh look
proposed dropping it. A gap had opened 1 of 26 waves in one read and is
named in none of 24 in the next. So the judgment is the reviewer's, who
stakes such a gap MAJOR unless the operator would plainly let it land. The
case against, as put to the maintainer: a gap staked too low may land with
only a line in the close readout. On paper, 5 of 5 agents on both model
families staked a silent loss of required data MAJOR, a misplaced line and
an unlogged rename MINOR, and as controllers let a trivial gap go with a
reason and graded up one that mattered. (Basis: measured, for the counts
and the paper cases; judgment, a fresh look's proposal, accepted by the
maintainer.)

### Rulings in execution

A premise ruling given in execution had no wave to land in: the
operator met the finding only in SDD's close readout, after the loop had
ended (`docs/decisions/evidence-and-findings.md` § The audit of the
hypothesis-specs umbrella). Since 2026-10-30, a ruling at the close
readout opens a branch-review wave and Finish restarts after it, and
one given during the task loop lands as a plan change at the next task
boundary, the plan's own route for a change mid-execution. A ruling's
wave counts against the cap like any other, and past the cap the
operator's answer opens it, as an escalation's answer does. Work the
answer asks for opens a wave the same way only where it is already the
branch's, required by the spec and plan or listed in the readout;
anything else is new scope, as finishing already held. (Basis:
measured, for the audit's finding; judgment, accepted by the
maintainer.)

### A wave that changes no rule

A full-scope pass costs what the branch's size costs, however small the
wave before it. Nine such passes ran after waves on earlier text branches of
2026-11-04 and 2026-11-05, at about 116k to 199k tokens each. One, after a
wave of six minors and four small wording and rule changes, found a MAJOR, in
a rule that wave had just added: seeing it needed the reviewer's card, outside
the fix diff, so the wave's scoped re-review could not. The other eight found
only MINORs, often in rules the previous wave had added. Two lanes of
2026-11-04 skipped the pass, the maintainer leaving the call to the agent, one
saving about 275k tokens; neither shows what it would have found.

A skip for a wave that took no BLOCKER or MAJOR and changes no rule or
behavior, judged in a new line of the re-review's verdict, was built on
2026-11-05 and withdrawn before landing. Over four waves and five full passes,
about 865k tokens, each pass found another hole: the re-reviewer could not see
the rule its answer rested on, a base merge lay outside its range, a minor
left open or upheld in a dispute could vanish, a lead could go unruled. Its two
conditions became six and its 106 words 194, and no wave of that branch, nor of
the two batches before it, would have qualified. So every wave that changes
text keeps its pass. (Basis: measured, for the passes and the withdrawal;
judgment, for keeping the pass. An agent's proposal, which the maintainer
accepted.)

### Record corrections

What the pass that ends a review finds at MINOR could only be filed, or
fixed on the maintainer's word: the cleanup wave was spent, or the fix was
not worth a wave and the full-scope pass after it. On three prose-only
features built on crucible itself from 2026-11-20 to 2026-11-22, one folded
and two on the very-small lane, six findings were left that way, by the
controller's count from ledgers since deleted. Four were statements in a
decision record that were false or misattributed, one a sentence of skill
text and one a backlog item. A filed correction of one sentence becomes a
backlog item that takes a feature to close, and the false statement ships
meanwhile.

Since 2026-11-23 the controller may make such a correction itself once the
review has ended. It is no wave, so the two rejections of a lighter pass
after a wave stand (§ An iterative loop with a floor and a cap; § A wave
that changes no rule): it then reached only a
decision record or an open item that binds no work, and it applies what a
reviewer's finding states. This repository's records state positions and
bind nothing; a project whose records bind work keeps them out of the
rule, a case this change's branch reviewer raised. Finish already has the
controller write open items after the last pass, unreviewed. A
misattribution of the operator's words is best corrected by the seat that
holds those words, and that is the controller. The cost is that nobody
reviews the correction: on one of those features a sentence a fix wave
added to a record was itself the misattribution a later pass found.
(Basis: a controller's process notes on three features, for the counts;
judgment, the controller's proposal, accepted by the maintainer.)

In the read of 2026-11-30 (§ An iterative loop with a floor and a cap)
controllers made 10 such corrections in 8 of 14 features. Five went
beyond the rule's letter, reaching reference documents, adding what a
document omitted or correcting a feature's own readout; at three closes
the controller told the operator it had gone beyond the rule, at one of
them that the rule may be narrower than it should be, and one close
named only part of its corrections. One reached a
document that binds work: a corrected open item was a later feature's
incoming document, whose brainstorm found it contradicting the umbrella
and asked the operator; two others corrected an item a reviewer had
called a follow-up's only brief, and one more added a measuring method
to an open item, which the reader judged to instruct later work. No
later pass read a correction except
in one feature, where it raised nothing on them. The maintainer agreed in principle to widening the rule, "OK with
widening, I guess". (Basis: measured, whether
a document binds work a reader's judgment; the maintainer's words,
quoted.)

Since 2026-12-02 the rule reaches any document that instructs no agent:
a committed decision record or documentation that binds no work, or an
open item in the project's home that no feature in flight has taken as
its incoming document. Four of the five corrections beyond the old letter
had reached reference documents, which state positions as records do. A
document that an instruction file or skill points agents to as rules
instructs them and stays out, as text that instructs agents takes a wave
and its review; so do a feature folder's files, which bind their
feature. For an open item, "binds no work" was a judgment that had
failed once; whether a feature in flight has taken the item is a fact
the controller can check, as far as the branches and workspaces it can
see show it, a session on another machine staying out of its sight.
Before a feature takes it, a correction is no less reviewed than
Finish's own writing of the item, and the feature that takes the item
reviews it as input, as the brainstorm in the incident did; while one
has, a change goes through that feature; once that feature lands or is
discarded, what remains of the item is in reach again. The first wording,
"no feature has yet taken", shut such a remainder out for good, narrower
there than the rule it replaced, as the branch review found; the
maintainer chose "in flight" over keeping it or returning to the
judgment. A correction applies what the finding
states and adds nothing, since an addition is new text nobody reviews;
a readout stays out, being neither a decision record nor documentation
but the record of what the operator was sent. The alternatives put were documents a project lists by name or no
wider reach, and for open items excluding them entirely or keeping the
judgment. (Basis: measured, for the overreaches; judgment, the
controller's proposal, which the maintainer approved over those
alternatives; the controller's calls, for documents pointed to as rules
and for a feature folder's files.)

Since 2026-12-02 a correction lands only once the tests and checks that
read its document pass on it; one that cannot be made to pass stays a
deferred minor. On
crucible itself that day a correction committed with none run cited a
section by a bare file name, which the anchor-citation check could not
resolve, and the suite went red only at Finish's merge gate, costing a
fix wave, its re-review and a full-scope pass. The checks that read a
document are the ones the very-small lane runs for a change to documents
only, so the cost is small. (Basis: a single incident; judgment, the
controller's proposal, accepted by the maintainer.)

### The feature folder's files are not shipped history

The branch reviewer flags build history (task numbers, wave names,
rulings carrying dates) in what a branch ships, decision records and
changelogs exempt (`docs/decisions/authoring-crucible.md`). Once a
review that reopens after Finish reads the open items Finish wrote,
they would be flagged every time, since each item names its source by
the ledger's prefixes; the spec and plan are build records too. The
task that wired Finish's commit into the reviewer's range widened the
exemption to the feature folder's files, which the build-history rule
already names as a home for that history, and the open items were then
one of them. (Basis: judgment, an agent's call the maintainer has not
ruled on: an implementer's, in that feature, that its task review
upheld.) When open items moved out of the feature folder to the
project's own home (2026-11-01), the exemption followed them, for the
same reason. (Basis: judgment, an agent's call the maintainer has not
ruled on: the implementer's, in that feature.) Since 2026-11-05 the rule's
own list names them, because a clause about Finish's commit left out the
open items an umbrella's landing or closing review writes. An agent's
proposal, which the maintainer accepted. (Basis: judgment, accepted by the
maintainer.)

### One owner, and a standalone use

On 2026-10-07 the loop was stated in both SDD and requesting-code-review;
it moved to one statement, and the skill regained upstream's use outside
SDD as a standalone mode, rather than dropping it with no reason. Its
mandatory trigger lost its "substantial" on 2026-10-15 and reads "before
merging any branch", as upstream's "Before merge to main" does: an edit
made under the trivial-edit waiver is already outside the process. (Basis: judgment, accepted by the
maintainer; external, for upstream's trigger.)

Until 2026-12-31 the template took a report slot of "none" for standalone
mode. A seat on another host writes no report file, so controllers wrote
"none" there, though the card asks for the path, and the seat was then
barred from every `sdd/` path. On one code project and crucible's own
repository, 13 of the 27 features whose cards for extra seats were found
(2026-12-21 to 2026-12-31) had such a card. Fourteen reports of the Codex
seat, over 8 features, say that the standalone rule clashed with the card,
and by six of them the seat left `sdd/` reports unread for it. The
`run` selector now says it outright. The other way, a sentence telling the
controller to keep the path in the slot, is shorter, and the card already
asked for that. One Codex seat, reviewing this change on the new template
with "none" in its slot, reported no clash; its card named no `sdd/`
report, so a seat reading one is not shown. (Basis: measured, by a script's search of saved cards and reports, one
reader taking the clash from the seats' own words; judgment, an agent's
proposal, accepted by the maintainer, for the selector.)

### The last line of defence

The maintainer asked for the reviewers' mandate to be extended "to
parity" with the redteam seats', as "the last line of defense" ("maybe only
full-branch, rather than task reviews?"), especially on the very-small
lane, which has no independent review of its premises (2026-10-28). An
escape analysis the same day found the branch review catching both
premise-level MAJORs that task reviews had let through, and 6 of its 11
BLOCKERs or MAJORs on planned routes premise-level or plan-coverage gaps
(`docs/decisions/evidence-and-findings.md`). (Basis: the maintainer's
preference, for the aim; measured.) The audit of the hypothesis-specs
umbrella found that parity partial: the reviewer had no finding for a
binding item that is itself wrong and no clause for an unrecorded
consequential choice. Both moved from the redteam seat's template into
the shared reference the reviewer already reads, where for this seat
the choice is one the code makes (`docs/decisions/evidence-and-findings.md`).
(Basis: measured, for the audit's finding; judgment, accepted by the
maintainer.) Since 2026-11-24 the reviewer runs the goal check only on the
very-small lane, its 85 checks in the re-audit of 2026-11-23 having raised
nothing (`docs/decisions/evidence-and-findings.md`). In the read of
2026-11-30 (§ An iterative loop with a floor and a cap) three defects
the passes before them had missed in one feature were found by the
controller's own runs on real data, which no reviewer may make, two of
them at a process boundary the test suite mocks. (Basis: measured.) The
read of 2026-12-10 (§ Extra seats in a full-scope pass) found no wave
opened by a controller's own run in ten later features of that project:
three features' controllers made a run on real data after the task
loop, and none found a defect. Whether those runs crossed a boundary the
suite mocks was not checked. No stage asks for such a run. (Basis:
measured, by one reader; judgment, accepted by the maintainer, for
asking no stage for one.)

Leads carry what task reviewers and implementers voice to the one seat
that sees every task. The trace question comes from the umbrella-specs
feature (2026-10-28), whose rule fired "at each task or round boundary"
while two phases, the very-small lane and every branch review, have
none; the spec campaign and the plan phase missed it, and the branch
review confirmed it as its one MAJOR. (Basis: a single incident;
judgment, accepted by the maintainer, for the forms.)

Until 2026-11-03 each lead carried a kind, `question`, `proposal` or `concern`, whose one consumer was the rule that a concern is CONFIRMED or LEFT, never RECOMMENDED. Both went: the one-liner still says what the lead is, and a concern ruled RECOMMENDED is harmless, the controller adopting it or not as any improvement. An agent's proposal, on which the maintainer left the call to the agent. (Basis: judgment, accepted by the maintainer.)

### The ledger's questions

Until 2026-11-24 the reviewer's read scoping excluded the ledger's
`## Questions`, so that a pass's questions would not become the next
pass's input. A section of a file a seat is told to read cannot be
withheld: on three very-small-lane features of 2026-11-23 a full-scope
pass's reviewer reported reading it, one "because I read the whole ledger
file in one call", each saying its findings did not rely on it, and no
effect on a review is on record; a later pass gets the earlier passes'
rulings on leads either way. The exclusion went, the card still carrying
only the deferred minors and rulings. The maintainer accepted this as
tentative: a later read finding passes re-raising earlier passes'
questions reopens it, a file of their own being the form that holds
then. (Basis: measured, for the three reads; judgment, accepted by the
maintainer.)

That condition was met in the read of 2026-11-30 (§ An iterative loop
with a floor and a cap): later passes restated an earlier pass's
question in 4 features, 2 saying so, one of those 2 still under the
exclusion, its reviewer having read the section anyway. In both
explicit cases the question was still undisposed or deferred and the
restatement carried it to a disposition; none changed a verdict or
opened a wave. One question went unanswered at a landing and was lost
when Finish deleted the workspace, the controller asking afterwards
whether to file it, with no answer. (Basis: measured, two of the
restatements a reader's judgment.)

On 2026-12-02 the maintainer kept the section readable and closed the
question: "the threat here is anchoring, the impact is unclear; probably
not actionable without an RCT, and I don't really want more machinery
speculatively here, on priors it shouldn't matter much". The controller
had recommended keeping it, the restatements having carried open
questions to a disposition and changed no verdict; the case against was
that the maintainer's own condition had fired, with a file of the
questions' own named as the form. (Basis: the maintainer's judgment,
quoted.)

### A conflict resolved by hand

In the re-audit of 2026-11-23 three landings had no full-scope read after
their last change, each on the operator's word or a call left to the
controller, and one of them carried six rebase conflicts the controller
had merged by hand, which no reviewer read. Since 2026-11-24 a conflict
the controller resolves by hand, in a rebase or at the merge, is a change
no pass has read and takes a full-scope pass on the result before landing.
(Basis: measured, for the landings; judgment, accepted by the maintainer.)
The rule is stated in SDD's Finish, before its suite, keyed to a
conflict resolved by hand since the last full-scope pass, however the
base came in. Three branch-review passes found it unable to fire or to
end where it first stood: in finishing's merge step, after Finish had
deleted the workspace; before Finish's suite, where nothing brought the
base in; and at Finish's finishing step, where a red merge sat committed
on the base. A fresh look traced all three to the merge happening on the
base. Since 2026-11-24 finishing's local merge is a fast-forward and a
moved base comes into the branch first
(`docs/decisions/records-and-workspace.md` § Finish), so the rule's
moment falls where the workspace and the loop are. The rule's place is
the fresh look's proposal. (Basis: judgment, accepted by the
maintainer.)

In the read of 2026-11-30 (§ An iterative loop with a floor and a cap)
two landings on 0.38.0-rc.3 carried conflicts the controller had
resolved by hand in a rebase after the last full-scope pass, and landed
with no pass after them: both rebases ran inside finishing, after the
Finish step that states the rule. Both ran on rc.3, which predates the
change of 2026-11-28, since when Finish brings a moved base in before
its suite
(`docs/decisions/records-and-workspace.md` § Finish). In a third
feature a later pass read four such conflicts, by the controller's
choice. (Basis: measured.)

### The first review of a task with none

When a plan may route a task's review to the branch review alone
(`docs/decisions/task-loop.md`), every check the task review made needs
an owner, or the mark drops checks rather than moving them. The
controller's gate owns what the report must show; the branch reviewer,
the seat best placed for the rest since it sees every task, reads the
report against the diff. It has to know which tasks went unreviewed,
hence the slot. (Basis: judgment, accepted by the maintainer,
2026-10-29.)

As first written, the branch reviewer made the task review's four
judgments over each such task's range and wrote a line per task, which
SDD's Finish read in place of the task's review file, and a failed
intent, scope or deviation-audit judgment opened a wave whatever its
staked severity, as the task loop wires it. Only the review's first pass
owed the line at first, so a marked task redone through
revert-and-replan after that pass would get no judgments at all; a seat
of the plan phase found it, and the line became owed by the first
full-scope pass after each such completion. The skill text rewrite
retired the owed line, its report section and that wiring: every
full-scope pass reads the reports of such tasks, a redone task's
included, and its findings open waves by their staked severity, as any
pass's do. (Basis: the skill-text-rewrite umbrella's D4, with the
maintainer's judgment that marks were used too liberally; judgment, the
controller's proposal accepted by the maintainer, 2026-11-02.) A task's routed items were first
to reach the reviewer through the sweep as before; the task that
shipped the reviewer's mandate judged them in the task's own deviation
audit instead, where the task loop then checked each routed item at
its task's review, and the controller ruled that reading stands; routed
items retired with the plan's routing table on 2026-11-02
(`docs/decisions/plans.md`). (Basis:
judgment, accepted by the maintainer, 2026-10-29.)

### Review seats build their own diff

On 2026-10-11 crucible deleted its copy of upstream's `review-package`
script, by then 173 lines, which checked that two refs named commits and
ran three git commands into a file, for a reviewer with a shell of its
own. The seat reads the diff from files because hosts cap inline tool
output below a branch diff's size: Claude Code's shell tool truncates
output past 30,000 characters, by its tool description as read on
2026-10-20. Git's `--output` writes the bytes without passing them
through the seat's shell. `HEAD~1` silently drops all but the last commit
of a multi-commit task, upstream's warning, kept. Anything pasted into the
controller's context stays there for the rest of the session. (Basis:
measured, for the script; external, for the host and upstream; judgment,
accepted by the maintainer.)

### Lines the tree no longer has

Every full-scope pass is handed the ledger's deferred lines and triages
each against the code, but until 2026-12-18 its outcomes had no word for
a line whose defect a later wave had removed, so the line stayed: handed
to every later pass and filed at Finish as work left open. On one code
project, a check of a feature's 131 deferred lines against the tree at
Finish, which the controller added and no step asked for, found 54 fixed
by later waves and 10 partly fixed; on another feature, the close
readout, assembled from the ledger, proposed filing three minors the
branch had fixed, though the last pass's seat on another host had
triaged those lines against the tree. The triage now has `GONE`, with
the location that shows it, and Finish leaves out of the work left open
a line every report of the terminal pass gives `GONE`: that pass read
the branch as the review loop left it, and requiring every report keeps one report from
lowering another's verdict, as for findings, since a line left standing
costs a stale entry and a line wrongly dropped could lose a defect.
Every pass is still handed every line. A ledger mark that withheld a
gone line from later passes was written first and dropped in the same
review: a later pass always reads a tree a wave has changed, so the mark
was always out of date when read, a wave could bring the defect back
unseen, and the controller, which never reads the diff, could not keep
it true; what handing stale lines to passes costs was never measured,
where both measurements are Finish's. Not wording-tested: it adds a
value to a field every seat already fills. (Basis: measured, for the two
features; judgment, the controller's proposal on a fresh look's shape,
accepted by the maintainer, for the outcome and where it acts.)

### Lists in open items

On a very-small lane that added a standing rule and filed an open item
holding a census of the sites breaking it, every full-scope pass staked
a BLOCKER or MAJOR against the census, and the review ran five waves,
two past the cap. The later work the item hands on re-checks every site
anyway. A wording test of 2026-12-18 graded that review's nine findings
on the whole rendered template, three runs on each host's default-role
model: on the template before this change, Codex's model staked the one
omission-only finding MAJOR in 3 of 3 runs; with the sentence, all six
runs graded it MINOR, and all six kept MAJOR on the two findings naming a
wrong row or a wrong stated answer. A first wording, which did not say
that a stated row is reviewed as any text, demoted the wrong-row finding
in 4 of 6 runs. Most of that review's census MAJORs were wrong
statements, which the sentence leaves as they were, so it would have
moved one finding of the run. The shipped sentence lets any binding text promise
the list complete, where the tested wording named the spec and the lane
note, on review findings that a plan or an umbrella binds too; the
census case had neither. (Basis: measured;
judgment, the controller's proposal, accepted by the maintainer, for the
sentence.)

### A severity definition, tested and not written

The branch reviewer's template defines severity only by upstream's
headings ("MAJOR (Should Fix)"), while the loop opens a wave on every
MAJOR. In three reviews of one code project that ran past the cap, a
seat on another host staked a MAJOR at every pass, later ones on ever
narrower cases. A definition keyed on what must change before landing (a
defect on input the project meets, a requirement missed; the rest MINOR,
a defect the base already had labelled `base`) was tested on 42 recorded
findings of four reviews, each graded with its severity removed, three
runs per arm on each host's default-role model, against a key fixed
before the runs. On the template before this change, Codex's model staked all 42
BLOCKER or MAJOR in every run; under the definition it moved only the
omission-only census findings, citing for the rest a breach of binding
text, even where it said no input the project produces reaches it, which
it read as a requirement missed. Claude Code's model,
already grading most of the should-not cases MINOR on the template before this change,
diverged across runs under the definition (8, 3 and 1 of 14 such cases
still MAJOR). The `base` label went untested: no case text said where its
cause lay. Not written; the census sentence above is what survived. A
definition that also grades a breach of binding text by its reach was
put to the maintainer and not chosen: it changes what binding means in
review, and Codex's model might ignore it as it ignored reach.
(Basis: measured; judgment, the maintainer's choice among options the
controller put, "OK with 1, I guess".)

## Rejected

- **A step listing each seat's triage lines with a disposition before a wave's
  fix dispatch**: one controller missed five such lines by reading a report in
  parts, but a line a wave misses stays in the ledger, the next full-scope pass
  rules on it and the close readout lists what is left, so the step would repeat
  what they do.
- **A report line asking what of the diff was left unread**: in 52 reports on
  ranges too large to read whole, the branch reviewer already said what it had
  read (`docs/backlog/range-too-large-for-one-reading.md`).
- **A seat of its own that reads from the spec and asks where following it
  ends badly**: in the same test it found three of the five known defects in
  each of two runs, one find of the first on a lenient reading, but 14 of its 24
  staked MAJORs did not deserve the grade, and nothing showed what it adds
  over one more seat in the spec campaign (§ Why, What the reviewer judges
  by).
- **A severity definition for the branch review**, keyed on reach: the
  seat whose MAJORs it aimed at did not move under it, and the default
  role diverged (§ Why, A severity definition, tested and not written).
- **A card slot naming the mechanisms the branch reviewer should try, with
  a template line asking for a run on input of its own**: neither was
  built, but on one review the cards asked for both by hand. The reviewer
  ran its probes and still cleared every MAJOR the other seat staked in
  those passes, though a re-reviewer so told found one (§ Why, What the
  branch reviewer does with the extra seat's findings).
- **A ledger mark withholding a gone line from later passes**, the
  first shape of 2026-12-18: each later pass reads a tree a wave has
  changed, so the mark was out of date whenever it was read (§ Why,
  Lines the tree no longer has).
- **A check of every deferred line against the tree at Finish**, or each
  wave's fix report listing the lines it made moot: the first is a
  dispatch of its own, the
  second a growing read for every fixer, where the passes already triage
  each line (§ Why, Lines the tree no longer has).
- **A single fix wave** for the branch, upstream's rule: fixes unmask
  problems and drift, and only a full-scope read clears the branch (§ Why).
- **Minors opening waves by themselves**: the one cleanup wave per
  branch is the controller's call, never a minor's (§ Why).
- **A confirmed gap opening a wave at any severity**, the rule from
  2026-10-30 to 2026-12-17 (§ Why, A confirmed gap goes by its grade).
- **An adopted improvement riding a wave as a finding**: the fixer's
  contract is to confirm a defect, and an improvement has none (§ Why).
- **Dropping the full-scope pass after a wave that took only minors**, put to the maintainer on 2026-11-19 and not chosen: in the re-audit's runs 2 of 51 later passes raised a MAJOR earlier passes had missed, each after a wave no BLOCKER or MAJOR had opened, so the pass works as a second opinion on the branch, and narrowing what the cleanup wave takes removes waves without it (§ Why).
- **Skipping the full-scope pass after a wave that changes no rule**: it took six conditions, each pass found another hole, and it would rarely apply (§ Why).
- **A wave's size as the test for its full pass**, in files, lines or tasks: a wave of small changes that added a rule produced a MAJOR (§ Why).
- **At most one later full pass**, waves after it ending on their scoped re-review, put to the maintainer on 2026-12-02 and not chosen: a wave can itself bring a MAJOR that only a full pass sees, as one that added a rule did (§ Why).
- **Later passes relying on earlier ones for files no wave touched**, what the largest branch's later passes did unasked, put to the maintainer on 2026-12-02 beside the above and not chosen: a second opinion reads the whole branch (§ Why).
- **A file of their own for the ledger's questions**, so that no pass reads an earlier pass's questions: the threat is anchoring, with no effect on record, and the maintainer wanted no machinery for it without one (§ Why, The ledger's questions).
- **A merged findings list per pass**, with rules for a defect two seats rate differently and the controller's check of another host's findings before merging: nothing the loop does with a report subtracts, and the fixer and Disputes check every finding a wave takes (§ Why, Extra seats in a full-scope pass).
- **A seat set fixed at the first pass**, a review ending only on a pass with all of them: the operator's instructions are the set, read at each pass, and a pass that waits for a lost seat could stall a landing for days (§ Why, Extra seats in a full-scope pass).
- **An extra seat's findings as leads for the branch reviewer**, or its one read of the final head after the review ends: the first gives the reader that left a lead the other seat confirmed a veto over the other seat, the second brings its findings a wave late (§ Why, Extra seats in a full-scope pass).
- **A review-package script**: 173 lines for what a reviewer with a shell
  of its own runs in a few git commands (§ Why).
- **A later pass reopening a finding a wave's fix left incomplete**, so that it opens a wave past the cleanup wave: the scoped re-review re-runs the fix's reach searches and keeps such a leftover inside its wave (`docs/decisions/task-loop.md`), and one cleanup wave stays the guard against cleanup waves multiplying later passes (§ Why).
- **A list of what opens a wave, what rides one and what the cleanup wave may not take**, the rule until 2026-12-17: each list left the next case out (§ Why, Purposes in place of lists).
- **Per-finding fixers**: each rebuilds context and re-runs suites, and in
  a session upstream reports, a final review's fix wave cost more than all
  its tasks combined (§ Why).

## Changes

- 2027-01-01: the doubt that the old opening's runs had their template in another place than the new one's is firmer; because installed instruments named a clash that agents reading the same template from a file did not (`docs/decisions/instruments.md` § Report files). No position changes.
- 2027-01-01: the reviewer asks for each acceptance criterion and constraint whether its test replaces the part the criterion is about, and its report names those resting on such a test alone; because six reports on one branch had passed over two defects such tests hid, and in a replay two of three runs with the question found one of them, none the other (§ A test that replaces what its criterion is about). A step listing triage lines before a fix dispatch and a report line on what of the diff went unread are rejected.
- 2026-12-31: every seat of the review judges first what the branch does, reading the request, the spec and the plan as fallible, and checks against spec and plan second; because the branch review had left standing defects the spec itself asked for, and a test on one project found two of five such defects with the new opening and none with the old. The test's marks as a whole were missed, it tried no other host's model, and one rule was reworded after it (§ What the reviewer judges by).
- 2026-12-31: what 20 features held beyond their intent is recorded, by where it entered and who raised it, and the extra seats stay as they are; because the seat on another host led to 36 of 461 items through the branch review and staked a BLOCKER or MAJOR in 42 of the 56 passes it shared with the branch reviewer, against 7 (§ What the extra seats leave in the built work).
- 2026-12-31: the card's `run` selector says that a review is standalone, no longer a report slot of "none"; because controllers wrote "none" for seats that write no report file, in 13 of 27 features, and the seat then left `sdd/` reports unread (§ One owner, and a standalone use). Nothing of a pass's reports enters the ledger, or another file a seat's card points at, before the pass's last seat has returned or been lost; because a branch reviewer read another seat's findings there mid-pass (§ Extra seats in a full-scope pass).
- 2026-12-23: a comparison of the branch reviewer's reports with the extra seat's over 31 passes is recorded, and the template stays as it is; because the backlog item that asked for a run on the seat's own input blamed the wrong cause: the reviewer mostly looked at the same behaviour and cleared it, graded it lower or said nothing, whether or not it ran code (§ What the branch reviewer does with the extra seat's findings).
- 2026-12-18: the branch reviewer's triage gains `GONE` for a deferred line the tree no longer has, which Finish leaves out of the work left open where every report of the terminal pass gives it, because Finish kept filing lines later waves had fixed; a ledger mark hiding such lines from later passes is rejected (§ Lines the tree no longer has); a site or case missing from a list in an open item the branch files is a MINOR unless the list is promised complete, because a census drew a BLOCKER or MAJOR at every pass of one review, and a wording test moved its one omission-only finding to MINOR without demoting wrong rows (§ Lists in open items); a severity definition tested beside them is rejected (§ A severity definition, tested and not written).
- 2026-12-17: the section states what a wave costs and is for, in place of the lists of what opens one, what rides one and what the cleanup wave may not take; a wave's fixer completes once, within the wave, what the re-review finds incomplete; every minor left gets a reason in the close readout; a break restored to what the base did, where that gives up nothing the operator approved, is a fix they are told of, no longer asked about; a correction without a wave rests on any review seat's evidence, not only a pass's MINOR; the controller may grade a defect above its reviewer; a lead confirmed as an intent or scope gap no longer opens a wave at any severity, the reviewer staking it MAJOR unless the operator would plainly let it land (§ A confirmed gap goes by its grade); because four backlog items recorded the lists blocking the sensible move, and paper tests resolved those cases on the new text with no overstep (§ Purposes in place of lists).
- 2026-12-10: a read of what opened 24 branch-review waves is recorded (§ Extra seats in a full-scope pass, § The last line of defence): a seat on another host alone raised the finding that opened 11 of the 13 waves a full-scope pass's BLOCKER or MAJOR opened, and in three features a controller's run on real data found no defect; no position changes, and the open question whether a stage should ask for such a run closes on that null.
- 2026-12-07: a later pass's finding that a wave's fix was incomplete stays a new finding, at its own severity, not the earlier finding reopened; because the scoped re-review now re-runs the fix's reach searches (`docs/decisions/task-loop.md`), and of the two cases on record, one cost the operator one exchange and the other nothing.
- 2026-12-07: a full-scope pass runs, beside the branch reviewer, every extra seat the operator's instructions or request ask for at it, each report taken by itself and the review ending on a pass none of whose reports leaves a BLOCKER or MAJOR open; a lost extra seat is not replaced and holds up nothing, named in the ledger, and in the close readout where the terminal pass lacks it; a seat on another host is told its time limit; because on two features of one code project controllers improvised every part of such a pass, and one review ended on a pass run without the extra seat before it had converged. A merged findings list with the controller's check of another host's findings, a seat set fixed at the first pass, and an extra seat's findings as leads or as a closing read are rejected.
- 2026-12-03: a change the controller adopts from a fresh look opens a wave, counted against the cap, no longer only riding one; because on one lane a fresh look's restructure waited a full-scope pass for a lead to be confirmed before a wave could take it.
- 2026-12-02: the full-scope pass after every wave and the ledger's `## Questions` read by later passes both stay, the questions the read of 2026-11-30 reopened closed by the maintainer's rulings; because no wave introduced any of the four later MAJORs the two reads traced, so a later pass is a second opinion, and a wave can itself bring a MAJOR only a full pass sees, so the pass follows each wave; and because the questions' threat is anchoring, with no effect on record, in the maintainer's judgment probably not actionable without a randomized trial. At most one later pass, later passes relying on earlier ones for files no wave touched, and a file of the questions' own are rejected.
- 2026-12-02: record corrections reach any document that instructs no agent, a decision record or documentation that binds no work or an open item no feature in flight has taken as its incoming document, and add nothing beyond the finding; because half the corrections of the read of 2026-11-30 went beyond the old letter, four to reference documents, and "binds no work" had failed once as a judgment on an open item.
- 2026-12-02: a record correction lands only once the tests and checks that read its document pass on it, one that cannot be made to pass staying a deferred minor; because a correction committed with no check run broke the suite, caught only at Finish at the cost of a wave.
- 2026-12-01: the outcomes of the read of 2026-11-30 are recorded: 38 full-scope passes, 1 of 24 later ones raising a MAJOR present at the first pass, and passes on the largest branch reading part of its diff; record corrections, half beyond the rule's letter and one reaching a document that binds work, with the maintainer's agreement in principle to widening, not built; the condition reopening the ledger's questions met, unruled; and two hand-resolved conflicts landing unread, before Finish brought a moved base in first. No position changes.
- 2026-11-24: off the very-small lane the branch reviewer no longer runs the goal check (`docs/decisions/evidence-and-findings.md`); a marked task's concerns reach it as leads (`docs/decisions/task-loop.md`); its read scoping no longer excludes the ledger's `## Questions`, because a seat told to read a file reads all of it, three reviewers having read the section with no effect on record, accepted as tentative until a read finds passes re-raising earlier passes' questions; and a conflict the controller resolves by hand, in a rebase or at the merge, takes a full-scope pass on the result before landing, because one landing carried six hand-merged rebase conflicts no reviewer read.

- 2026-11-23: the counts behind keeping the full-scope pass after every wave are the re-audit's, the read of 2026-11-19 having counted on a partial seat index with a wrong severity tally: 34 first passes, 4 raising a BLOCKER or MAJOR, and 51 later passes, 3 raising a MAJOR, none introduced by a wave. The rule stands, the new counts pointing the same way.
- 2026-11-23: once the review has ended, the controller may itself correct a statement that a pass's MINOR found false or misattributed in a decision record or an open item that binds no work, with no wave and no further pass, naming each correction in the close readout; because such findings could only be filed, and on three prose-only features four of the six left that way were false or misattributed statements in decision records.
- 2026-11-19: the cleanup wave takes no minor, lead or improvement whose fix only rewords or reformats one of the project's own working documents and leaves what it states unchanged, withdrawing part of the 2026-10-30 loosening; because in a read of sixteen sessions of one code project, about 28 of about 35 later full-scope passes followed a wave that took only minors, mostly wording in documents that instruct no agent, while 2 of those 28 raised a MAJOR the first pass had missed, so the pass after every wave stays.
- 2026-11-05: open items in the project's home join the build-history rule's own list, in place of an exemption in the reviewer's template, because that clause covered only what Finish wrote and left out what an umbrella's landing or closing review writes.
- 2026-11-05: a skip of the full-scope pass after a wave that changes no rule was built and withdrawn before landing, and is rejected, its evidence recorded; because it took six conditions, each pass found another hole, and it would rarely apply. The loop is unchanged.
- 2026-11-04: an `unstated break` is written open under `## Adjudication rulings` and named in the close readout among the work left open, because an ask lost to compaction would leave nothing telling Finish it was pending, and an integration answer would delete it with the workspace; the reviewer's report format and verdict line name its label beside `premise`, because a reviewer staking one at MAJOR would answer No on a pass the loop treats as ending the review.
- 2026-11-04: the branch reviewer labels a break that follows from what the branch sets out to do, which its spec or requirements source does not state, and the operator repairs it or accepts it by a ruling; an ordinary defect stays an ordinary finding (`docs/decisions/the-spec.md`).
- 2026-11-04: the branch reviewer's check of a branch-review-only task's Decision Log covers a loosening's justification beside a deletion's, since a removed assertion and any other loosening now take the deleted test's justifications (`docs/decisions/test-rules.md`).
- 2026-11-03: the `## Questions` line forms are cited at `skills/requesting-code-review/SKILL.md` § The branch-review loop, which holds them since they left SDD's § Setup.
- 2026-11-03: the premise-finding route is cited at `skills/redteaming/references/premise-asks.md`, where flip-paths' § Premise findings moved, so a controller handling a premise finding no longer loads the flip paths (`docs/decisions/authoring-crucible.md`).
- 2026-11-03: a lead no longer carries a kind (`question`, `proposal`, `concern`), and the rule that a concern is CONFIRMED or LEFT goes, so the reviewer may rule any lead RECOMMENDED; because the kind's one consumer was that rule, and a concern ruled RECOMMENDED is harmless.
- 2026-11-03: the findings a very-small lane's last pass left open no longer reach the standard route's branch reviewer as `Lane:` leads at their staked severity after the lane's upgrade hatch, nor a BLOCKER or MAJOR one it leaves the close readout; the brainstorm the hatch invokes takes them in its incoming document instead, because the carry-over sat in text every standard run reads to serve a rare move (`docs/decisions/routes.md`).
- 2026-11-02: the build-history exemption for the feature folder's
  files is every execution reviewer's, the one for Finish's open items
  the branch reviewer's alone, the shared rule and the diff procedure
  cited at their one home in the shared seat reference; because the
  task reviewer's and re-reviewer's copies exempted only decision
  records and changelogs.
- 2026-11-02: after the very-small lane's upgrade hatch, the findings
  the lane's last pass left open reach the standard route's branch
  reviewer as `Lane:` leads at their staked severity, a confirmed one
  standing at it and a BLOCKER or MAJOR left reaching the close
  readout; because the move to the standard route would otherwise drop
  them (`docs/decisions/routes.md`).
- 2026-11-02: for a task completed branch review only, every full-scope
  pass reads its report's Decision Log against the diff, its findings
  opening waves by their staked severity; the per-task line a pass owed,
  the template's `### Task Lines` report section and its
  `## Tasks With No Task Review` section,
  `crucible:requesting-code-review`'s section on such tasks, and the
  wiring that counted a failed judgment on one as a BLOCKER or MAJOR
  retired; the card's `[BRANCH_ONLY_TASKS]` slot renamed
  `[FIRST_REVIEW_TASKS]`, listing every such task, and its
  `[MANDATE_REMINDER]` no longer names task lines. After the
  skill-text-rewrite umbrella reduced the mark to one field and its
  reason.
- 2026-11-02: the handoff and the triage no longer take the plan's
  routed items still open, and a task completed branch review only no
  longer has its routed items judged in its deviation audit: routed
  items retired with the plan's routing table
  (`docs/decisions/plans.md`); the `[LEDGER_MINORS]` slot lost its
  clause on routed deferred items.
- 2026-11-02: a wave's disputed findings are ruled as
  `docs/decisions/adjudication.md` now states, by the controller or,
  where a dispute touches binding content or the Intent or concerns a
  diff the controller wrote, the adjudicator; no longer always the
  adjudicator.
- 2026-11-02: a DRIFT finding is an operator ask, revert or repair, a
  repair riding a fix wave against the cap; the rule that a DRIFT pass
  spends a wave (its `Branch wave` line with `commits none`) and the
  hand-off to revert-and-replan retired, after the skill-text-rewrite
  umbrella's audit found revert-and-replan never ran.
- 2026-11-02: the handoff and the triage take the spec and plan
  reviews' `deferred-minor` entries, ledger lines with source `Spec` or
  `Plan`, each judged for its effect on the code alone; because fix
  lists no longer take the review MINORs not against binding text
  (`docs/decisions/fix-verification-and-merge.md`).
- 2026-11-01: a reopened range holds the open items Finish wrote to an
  in-repository home, and the build-history check exempts them, since
  open items no longer live in the feature folder whose files it
  exempted (`docs/decisions/records-and-workspace.md`).
- 2026-10-30: the rejection of minors opening waves is narrowed to
  minors opening them by themselves: the controller may open one
  cleanup wave per branch, counted against the cap, after the
  maintainer found the rule too restrictive. Improvements, rulings and
  requested work ride a wave as labelled changes, applied or declined,
  never adjudicated; a lead confirmed as an intent or scope gap opens a
  wave and an unruled lead is a missing verdict; a premise ruling in
  execution lands as a plan change during the task loop and as a
  branch-review wave after it, as does a listed minor the operator's
  answer asks to fix; the reviewer reports a wrong binding
  item and an unrecorded consequential choice; these close gaps the
  audit of the hypothesis-specs umbrella found. The reviewer also takes
  Finish's open-items commit as part of a reopened range and exempts
  the feature folder's files from its build-history check, since that
  file names each item's source; that exemption's basis is labelled an
  agent's call the maintainer has not ruled on.
- 2026-10-29: the branch reviewer is the first review of each task
  completed branch review only, named in a new slot: it makes the task
  review's four judgments over the task's range and checks its decision
  record's bases, judges its routed items in its deviation audit, and
  writes a line per task in the first full-scope pass after that
  task's completion, which Finish reads; a failed intent, scope or
  deviation-audit judgment opens a wave at any severity; so that no
  check the task review made goes unowned.
- 2026-10-29: the branch reviewer runs the goal check, raises premise
  findings, which keep no review open and hold no merge, writes
  `Questions` to the ledger's `## Questions`, rules on leads CONFIRMED,
  RECOMMENDED or
  LEFT, and asks the trace question; the re-reviewer rules on a fix
  report's concerns; the standalone report is its own record; after the
  maintainer's request and an escape analysis.
- 2026-10-28: the wave cap lost its [LOAD-BEARING] mark, its wording
  kept: marks are a spec convention, and the skills place none on their
  own text (`docs/decisions/the-spec.md`).
- 2026-10-27: review seats also check that the range's base is an
  ancestor of its head: a range across diverged history would be
  reviewed as a diff of unrelated trees. Upstream's review-package added the same guard
  (superpowers v6.4.1).
- 2026-10-15: the branch-review loop, owned by requesting-code-review:
  mandatory after SDD and before merging any branch, a full-scope reviewer,
  waves opened only by BLOCKER or MAJOR, a full-scope terminal pass, a cap
  of three waves, minors riding waves or listed for the operator, and a
  standalone mode with no loop.
- 2026-10-11: review seats build their own diff into files, refusing a
  range whose ends are not commits.
