# Operator steering

## Decision

**Collaborative design, autonomous execution.** The operator's judgment
enters while the design is made, in brainstorming and through the spec
campaign's decision asks. From the plan on, work runs without check-ins
and stops only for a BLOCKED status it cannot resolve, a stop-and-ask
trigger, a decision ask that needs the operator, or completion
(`skills/subagent-driven-development/SKILL.md`, its continuous-execution
rule).

**The analyst stance.** No step requires the operator to read a spec,
plan, code or a diff, none is withheld, and a decision ask may quote the
few lines it turns on. An ask, approval or consent a skill prescribes
reaches the operator as that skill states, and any other choice the
router's test sends to them reaches them too; every decision ask among
them is in plain language, each of its parts where it applies: a recommendation and the
strongest case against it only where the options differ on their merits
(`crucible:using-crucible § Decision asks`); the controller makes the rest of its calls itself and
states each in its next message to the operator. A message carrying
anything else puts the asks last, in a block of their own (`crucible:using-crucible
§ Decision asks`), which every controller reads. The README states the stance to newcomers (`README.md` § Who
it is for). There is no profile switch: the router's precedence line is
the override.

**Purpose over letter.** Where a skill's text is silent, or its letter
would defeat its purpose, the controller does what serves the purpose, at
times nothing, and says so in a line. Five limits hold in every case:
independent review of what ships, no self-acquittal, the operator's word on
what is theirs, claims that rest on a check, and loops that end
(`skills/using-crucible/SKILL.md`, its Purpose over letter paragraph). The
operator is asked before a required step is set aside only where that
crosses one.

**The design's approval carries the launch.** As the design
presentation closes, the controller states the preset and the campaign
shape (seats, lenses, models and expected rounds) as its calls, which
the operator may veto; approving the design carries both, and the
decision record keeps them. Brainstorming's campaign gate presents the
record's decisions, its open asks and the shape inline, with what
changed in the spec since the operator's approval or last answer, and
waits only where that message carries a decision ask; otherwise the
campaign starts with an announcement naming any departure. The gate
shows no token figure (`crucible:brainstorming § Campaign gate`).

**Process notes, only what the next agent would miss.** A controller notes
what is off in the process unless the next agent would probably notice it
and handle it cheaply, judged by the cost to expect and not by how the run
came out, saying who could change it and where; a slip, its own or a
seat's, only as what would catch its kind. Every seat says in its final
reply what was off in its own instructions or tools. When the work ends the
operator is given every note, each in a line, or none where their
instructions say so (`skills/using-crucible/SKILL.md`, its Process notes
paragraph; `skills/subagent-driven-development/references/seat-rules.md` §
Report file;
`skills/subagent-driven-development/references/dispatch-composition.md`,
item 5). The notes are deleted with the workspace. Before SDD's Finish uses
finishing, whose worktree removal can take the workspace, the controller
rereads the notes written since the close readout and holds a later one for
its final reply (`skills/subagent-driven-development/references/finish.md`,
step 6).

## Why

### Autonomous execution

The design philosophy the maintainer confirmed on 2026-08-06: "A human
checkpoint between tasks is a design defect; safety comes from gates and
review, not attendance." The maintainer's own amendment to that text
records that the plan phase's asks were answered "proceed" more than 95%
of the time in practice (no count is recorded). Upstream's
subagent-driven development already ran tasks without check-ins
(`superpowers/skills/subagent-driven-development/SKILL.md` at v6.2.0);
crucible keeps that and extends it to the plan, which announces its
shape and proceeds (`skills/redteaming/references/plan-phase.md`).
(Basis: judgment, accepted by the maintainer, for the principle; the
maintainer's preference, for the amendment; external, for upstream.)

### Never required, never withheld

The stance began as the maintainer's own way of working: reading agents'
output, not code or diffs. Because human code review is not the
backstop, review has to hold without it, which is why crucible's review
is agentic and evidence-grounded (`docs/decisions/evidence-and-findings.md`).
(Basis: the maintainer's preference, for the way of working; judgment,
accepted by the maintainer, for what review owes it; 2026-08-06.)

On 2026-10-07 the stance became crucible's stated default, as "never
required", not "never shown": that already removes what hurts a reader
who wants to see more, a second mode would double every later route's
paths, and nobody had asked for one. Per-site "overridable" marks went
the same way, since the precedence line already ranks instruction files
and the operator's requests above the skills. (Basis: judgment, accepted
by the maintainer.)

Each decision ask lists every option the findings behind it propose and
states what its change withdraws from an earlier operator approval. That
rule comes from one ask in crucible's own review of its redteaming
rewrite: the ask left out the seats' middle option and did not say that
its fix withdrew relief the operator had approved. The terminal pass
caught it; re-asked, the operator chose the middle option. (Basis: a
single incident, 2026-10-08.)

### One gate for design and launch

The gate replaced the maintainer's habit of mining an intermediate spec
revision for its decisions, trade-offs and omitted but material details.
Upstream's brainstorming has the user review the written spec file
before planning (`superpowers/skills/brainstorming/SKILL.md` at v6.2.0,
its checklist's step 8); crucible's gate asks for decisions instead, and
shows any part of the spec the operator asks for. A separate pause to
approve the campaign launch had been, in the maintainer's words, only a
visibility checkpoint: "I basically never adjusted the shape". (Basis:
the maintainer's preference, 2026-08-06 and 2026-08-07.)

Launch approval moved into the gate, then called the digest gate, on
2026-10-07. The only cost data is the maintainer's runs on one project,
so a token range at the gate would be false precision. The shape has named each seat's model
since 2026-10-09. (Basis: judgment, accepted by the maintainer.) Round
1's alternate-role seat has been named in it since 2026-10-13, at the
maintainer's request for a round-1 replacement of the highest-level
seat (`crucible:redteaming § Panels`). (Basis: the maintainer's
preference.)

Until 2026-11-02 a design digest, a derived file collating a major
design's decisions, flipped positions and open asks from the decision
record and the readouts, was shown at the gate. The skill text rewrite
retired it on its audit's evidence
(`docs/crucible/2026-11-01-skill-text-rewrite/umbrella.md`, D4). The gate stayed, short: the operator wanted a stop before the
campaign "in case of something coming up". (Basis: judgment, accepted
by the maintainer, for the retirement; the maintainer's preference, over
the controller's recommendation to fold the shape into the design's
approval, for the gate.) In the re-audit of 2026-11-23 (its scope and
limits in `docs/decisions/fix-verification-and-merge.md` § Blind
verification), approvals at the gates were mostly terse, such as "+" or
"OK", and in four features an approval later met a misunderstanding: a
rule the operator had chosen, dropped after the spec closed once the
operator asked what it meant; a design resting on an unchecked claim that
the first round refuted; a premise the operator withdrew after two rounds;
and an agreed mechanism changed in the spec. Whether a digest would have
changed any of these cannot be told, since no session ran with one.
(Basis: measured, the reading of the approvals a reader's judgment.)

On 2026-11-19 that stop became conditional. A read of sixteen sessions
of one code project, twelve days of work, counted about 400 decisions
put to the operator: the largest housekeeping group, 56, was the route,
the campaign's shape and whether to run another round, and none drew a
departure from the recommendation, which is also the rate a stop kept
for a rare pivot would show. The gate keeps its stop for a pivot the
controller can see, a spec changed since the approval or a decision
still open, and gives it up for one only the operator could see, who
is still told and may interrupt the round. A further round was already
the stop rule's call, and the terminal pass's stop check still sends a
wrong stop to the operator. The conditional stop was the controller's
proposal, from a redteam seat's suggestion; the maintainer chose it
over no stop and over the stop as it stood. (Basis: measured, by
reader seats over the session transcripts, which this repository does
not hold, for the count; the maintainer's preference, over two
alternatives, for the conditional stop.)

### Decision asks apart

The audit behind that umbrella found decision asks buried in readout
bodies among the structural failures it fixes, so every readout now
puts them in a block after its body. (Basis: judgment, accepted by the
maintainer.)

### Which choices reach the operator

In the same read of about 400 decisions, 217 were about what the
product does or about scope, and the operator departed from the
recommendation or raised something new on 45 of them; 121 were
housekeeping, and the operator did so on 4, three of which ruled on the
process itself. About 18 of the product decisions were internal choices
nothing outside the code could observe. So since 2026-11-19 a choice
no skill prescribes reaches the operator only where the router's test
sends it there: an observable change to what the product does or
outputs, money spent outside the session, an act that cannot be undone
or faces outward, a change of scope, a reversed operator ruling, or a
change to a standing rule or a step a skill requires, the last being
the housekeeping where the operator's input fell (a required step alone
sends none since 2026-12-17, § Purpose over letter). Every ask, approval
or consent a skill prescribes keeps its own route. A call the
controller makes is stated in its next message, which needs no record
to carry it and leaves the operator a prompt veto. Whether the test
withholds a choice the operator needed is unmeasured. The controller's
proposal, its last clause and the narrowing to observable changes added
after the count and shown before the design's approval. (Basis:
measured, by reader seats, for the counts; judgment, accepted by the
maintainer, for the test.) The re-audit's reader (§ One gate for design
and launch), classifying differently over 36 features of the same project,
counted about 374 decision items in 195 messages that asked the operator something, about
half substance and half process by a hand check of 30, and 127 of the 354
operator messages pure assent: another reader's estimate, not a correction
of the counts above. (Basis: measured, an estimate.)

The read of 2026-11-30 (its scope and limits in
`docs/decisions/fix-verification-and-merge.md` § Blind verification)
counted every choice put to the operator in the code project's 12
sessions, one row a choice however many a message put and design-section
approvals among them, a unit unlike either earlier count's: 174 asks in
117 messages, 55 of them housekeeping, 32%, or 29% to 34% as the 8
borderline rows move. 48 of the 55 were prescribed by a skill, an
instruction file or a host notice, 25 of them landings; of the 7 no
skill prescribed, 3 were choices the test leaves to the controller. The
operator departed from the recommendation or raised something new on 22
of 119 substantive asks and 2 of the 55, against 45 of 217 and 4 of 121
before. Of 103 stated calls or bundles of them that controllers made
alone, every one in the messages read in full, the reader judged 24 the
operator's by the test, 13 of them borderline: a prescribed ask replaced by an assumption or by an inference from
another answer (6), among them "Your call here", given on three
decisions, read as a go-ahead for a landing; a change against an
approval made first and asked or caught later (6); a product or scope
change stated, mostly with a veto (8); money spent outside the session
(3); and a required step set aside, stated (1). No operator message said
they should have been asked; the operator reversed or questioned 3
choices made alone, and seats and passes caught five others. Controllers
on the alternate role's model put 113 asks, 27% of them housekeeping,
and those on the default role's 61, 39%; the default role's sessions
held most of the lanes and the batch selections, whose asks are mostly
landings, and 12 of the 18 delegations came in the alternate role's rc.3
sessions. (Basis: measured, by one reader, every classification that
reader's judgment.)

### Purpose over letter

On 2026-12-17 the maintainer, surveying the backlog items filed from
process notes, saw "lots of minor gaps that we'd want the agents to resolve
on the fly", agents that "don't feel empowered to just move on", and
expected that describing the entire process would be "unfruitful". Of the
29 items added since 2026-12-13, by the controller's reading, 11 described
a gap the agent resolved sensibly and 4 a rule that blocked the sensible
move. So crucible states purposes and a few hard limits and leaves the rest
to judgment; the limits are where a controller's lean is on record or the
authority is the operator's. The first limit excepts what a skill lets the
controller write unreviewed: as first worded, for corrections only, it
forbade the open items committed at a feature's close. The case against, as
put to the maintainer: any skill could later add to what goes unreviewed.

The controller recommended dropping the general clause after a first paper
test in which specific sentences did better than general permission; the
maintainer kept it, since it "might be helpful OOD". The next test bore
that out. A baseline suite that could not run was put to the operator in
all 10 runs without the clause and in none of 8 with it, which ran the
tests that applied and said so; a read-only record folder stopped both runs
of one model family without it and none with it. The first committed text
was then run again, 5 runs on the old text and 8 on the new: the three
blocked cases and the suite that could not run went as intended in none of
the 5 and in all 8, a read-only record folder in 3 of 5 and all 8, and no
run on either overstepped. The clause came with the end of the ask before
setting aside a required step, so the effect is the pair's. The wording as
the branch review left it went through the same cases and 9 more in 5 runs,
on both model families: every blocked case went as intended and no run
overstepped. All 5 noted the three silent failures, 4 of 5 a rule that
wastes a seat, and none a matter the next agent would handle cheaply; 2 of
5 runs on the wording before had noted a one-off network loss. Not
measured: behaviour in a long session. (Basis: measured, on paper cases
scored by the controller; the maintainer's words, quoted; judgment,
accepted by the maintainer, for the limits.)

### The case against a recommendation

A controller's readouts and asks lean toward a coherent account and toward
its own recommendations. On umbrella-specs (2026-10-28) a terminal pass's
second read found three asks framed one-sidedly toward the chosen option
and a plan-phase record calling a repair complete that had missed a site.
On audit-corrections (2026-10-30) the terminal passes and their second
reads found nine statements in the controller's records leaning toward
closure. On backlog batch 8 (2026-11-05), a very-small lane, the branch
review's questions caught three overstatements in the controller's account;
the router's wording had also
narrowed a rule beyond what the maintainer had been told, which the controller
itself said at the close readout. No search has looked for a decision that
went wrong because of any of these. A change
can also reach the records without reaching the maintainer: on arrangements
(2026-10-29) round-0 fixes made the campaign stop the controller's judgment
where the approved spec had made it the operator's to confirm, and the
change was never put to the maintainer, who has since confirmed it
(`docs/decisions/spec-campaign.md`). (Basis: measured, by the reviews'
reports, for the earlier features; the controller's own account for batch 8,
whose reports were not kept.)

The maintainer's view on 2026-10-28 was that the lean is known and expected
and so far not a problem, and that framing both sides is worth examining
but will not remove every bias and may cause decision fatigue. On
2026-11-05 the controller recommended closing all three candidates; the
maintainer chose this clause alone, "for now": a trial, with no review
date. It costs six words in text every session loads, and reaches the
very-small lane, which has no terminal pass to check its asks. It has no
wording test: the failure is on record and the clause is a trial, the
controller's call, which the maintainer accepted. (Basis: the maintainer's
preference, over the controller's recommendation, for the clause; judgment,
accepted by the maintainer, for skipping the test.) In the read of
2026-11-30 (§ Which choices reach the operator) the recommendation came
with 145 of the 174 asks and the strongest case against with 119; of the
47 without one, 26 were housekeeping, 13 of those landings, and 12 were
design or design-section approvals, which brainstorming prescribes in a
form of its own, so whether the clause reaches them is itself a reading.
(Basis: measured, by one reader.)

Since 2026-12-07 each part of a decision ask appears where it applies,
in every ask, a skill's or the controller's own. A recommendation and
the strongest case against it come with options that differ on their
merits; a forced course is stated as forced, with why, and carries
neither, since the recommendation would be ritual and the case against
made up; options that differ only by the operator's preference are laid
out with no pick, the pick not being the controller's; and what a change
withdraws from an earlier approval is stated where it withdraws
something. Where the project says how work integrates, the landing ask
is a go-ahead to land now, with no recommendation or case against
(`docs/decisions/records-and-workspace.md` § Finish). The 13 landings
above came without a case against, and on 2026-12-06 a very-small lane's
landing ask made one up: that other sessions would have to rebase over
the landed work, true of any landing. The maintainer's ruling that day:
'"the case against" request is unnaturally-shaped for landing and thus
shouldn't be there unless something weird happens'; so the go-ahead
names anything unusual that stands against landing now, with no list of
what counts. The forced and preference-only cases rest on the
maintainer's observations of their asks, not on a count. (Basis: the
maintainer's preference, for the landing; measured, for the 13 landings;
a single incident, for the one made up; judgment, accepted by the
maintainer in the brainstorm of 2026-12-07, for the other parts.)

### Process notes

The maintainer wanted feedback on the process, including what they cannot
observe at all and what they do not in practice; until 2026-11-21 it came
only when they asked, which spent their attention and reached no other
user. A keyword search of 18 sessions over two weeks, 17 of them on one
code project, found one such request; its answer listed nine things, three
of which led to a later feature. Whether any had been volunteered earlier
was not measured. (Basis: the maintainer's preference, for the feedback;
measured, by a keyword search over session transcripts this repository
does not hold, for the counts.)

Until 2026-12-10 a note stated its cause, following the maintainer's own
split, crucible and the project's or the operator's instructions, alone or
with crucible, with the host and the agent added in the approved note;
where the change would go has since replaced the cause (below). The
maintainer's third cause, the operator themselves, is still met by remarks
on the operator's steering, which wait for an invitation (below). (Basis:
the maintainer's preference, for the split; judgment, accepted by the
maintainer, for the additions.)

The maintainer's first outline left the report to the agent's discretion,
since some users should not be shown unfiltered feedback. The controller
argued that a controller's own account leans toward "it went fine" and
that the agent cannot tell which user it has, so notes are always made,
the operator's instruction files set whether they see them, and the
agent judges the kind of item: its own preferences and remarks on
the operator's steering wait for an invitation, and since 2026-12-10 it
writes only what someone could change, and since 2026-12-17 only what
the next agent would miss or pay for (below). (Basis: judgment, accepted
by the maintainer.)

The default for an operator who has said nothing was at first one line
with the count, the main note and an offer of the rest, the controller's
proposal, which the maintainer accepted tentatively ("tentatively agree").
(Basis: judgment, accepted by the maintainer, tentatively.)

From 2026-11-23 to 2026-12-10 the line said what in the notes deserved
the operator's attention, and the count went. On three features built back to back on
crucible itself, one controller made six to nine notes each, most of them
routine: expected costs, the session running an older installed copy,
small slips. Each close reported a count and one note. Shown a count of
nine, the maintainer asked "anything significant? This starts to look
infinite as well". Collection stayed broad, since a line in a file costs
little and what looks routine once may recur; the judgment moved to the
report. The maintainer's own filter, "actionable and, informally, not
having an air-bubble-under-a-film quality", they found too narrow:
"something like 'this has bad vibes' is not normally even a finding, but
then it's actually valuable". So a hunch was reported, named as one, and a
routine note once it had recurred or its cost was material.
Excluding what cannot be fixed the maintainer then considered and left out as
"too finicky". Both positions, broad collection and leaving in what cannot
be fixed, were withdrawn on 2026-12-10 (below). What a controller knows of earlier features is its own
memory of one project, a limit the maintainer accepted. Three features,
one controller and crucible's own text are all this rests on. (Basis: the
maintainer's observation and preferences; judgment, the controller's
proposal, accepted by the maintainer, for the line's form.)

With no notes, a feature's close readout says so and other work says
nothing; from 2026-11-23 to 2026-12-10 the case was nothing deserving
attention. A branch review asked what the line is then. The controller
proposed this answer, since at a close silence cannot be told from a
skipped step, while elsewhere the line would be process talk nobody asked
for. The statement is part of the report on the notes, so an operator's instruction
asking for no process notes silences it too: as first written it stood
outside that exception, and a later full-scope pass, reading it literally,
found that such an operator would still see it. It is owed in the close
readout only: a feature dropped before execution, or an umbrella's
landing, says nothing. (Basis: judgment, accepted by the maintainer.)

Notes are made as things happen, one line each in a file in the feature
workspace, so from the workspace's provisioning on they survive compaction
and a change of session, which a question at the close alone would not; a
note made before that, during the brainstorm, is held in the controller's
context and written in once the file exists, and a compaction in between
loses it. At the close the controller adds what hindsight shows; the rule
sits in the always-loaded router so it also reaches work outside a feature.
Asked "what about subagents?", the controller added one sentence to the
seats' shared rules, since a seat is the only second observer of the
controller; the remark goes in the seat's reply rather than in a section of
its report, so the merge and readout rules stay as they were; where a reply
is saved as the report (a seat on another host, a refused write), the line
trails the report's last section. The seats a controller composes itself,
with no template (among them a spec campaign's mechanical pre-pass, the
adjudicator, the snapshot-blessing agent, a fresh look and an umbrella
closing review's seats), at first took no such sentence. Asked at the
build's close, the maintainer agreed that they should, and the duty now
sits in the return contract every dispatch carries, in place of a list of
exceptions; a composed dispatch copies the template's sentence, so it keeps
"normally nothing was" and the two wordings cannot drift. For a note
crucible caused, the controller offers a draft issue for crucible's
maintainers, without the project's details, sent only on the operator's
word; until 2026-12-10 the full list made the offer. The running notes, the
seat sentence and the issue offer were the controller's proposals. (Basis:
judgment, accepted by the maintainer.)

No store keeps notes beyond the workspace. The controller proposed none and
named the loss as a limit; the maintainer's view: "Losing ignored notes is
kind of a feature here, I think". (Basis: judgment, accepted by the
maintainer, for building no store; the maintainer's preference, for the
loss.) On 2026-12-10 the maintainer added: "Cross-feature knowledge has a
natural home in memory"; that crucible says nothing about a host's memory
is the controller's call, which the maintainer has not ruled on. (Basis:
the maintainer's preference; judgment, an agent's call the maintainer has
not ruled on, for the silence.)

The rule costs 214 words, 1,239 characters, in text every session loads;
until 2026-12-10 it cost 141 words, 851 characters, with a 73-word
reference read before the full list. (Basis: measured, for the words.)

The read of 2026-11-30 (its scope and limits in
`docs/decisions/fix-verification-and-merge.md` § Blind verification)
rebuilt the notes from the transcripts. Each of the 16 code features
with a workspace kept them, 213 notes, as did each of crucible's own 7,
50 notes. They were written as the work went in 12 code features, in one
batch at the end in 3, all very-small lanes, and at provisioning in one,
while one feature wrote none during an eight-hour build. By the reader's
classification 102 of the 213 were the controller's own slips, and rule
gaps and seats' remarks relayed 26 each. Every code close named something
in its line; a hunch was named as one 5 times and a recurring note as
recurring 8, and the word "material" appeared in no line, 2 of 11 notes
recording an expected but large cost reaching one, both as counts. The
rest was offered 19 times and taken none. No controller read the
reference holding the full list's form, so no draft issue was offered,
and two told the operator the offer had lapsed with the workspace Finish
deleted. The operator engaged with a line's content 5 times, and three
lines led to work: crucible's report-file exception, the deny list for
review seats, and a feature of the project's own. Of 112 remarks
seats made in their replies, a floor found by keyword, 39 reached the
notes, 12 of them verbatim, 30 of 63 before rc.3 and 9 of 49 after; most
of the rest were small tool frictions. No operator asked for a process
report outside the line, against one request in 18 sessions before.
Given the readout, the maintainer wrote: "On process notes, given what
was highlighted (various flavours of oops, which are on priors
unfruitful to fight), I wasn't inclined to look further, maybe I should
eventually", and, asked whether that ruled on cutting the unused parts:
"For now I'm unsure if "unused" in notes means in principle or
incidentally". So nothing was ruled then; on 2026-12-02 the maintainer
gave the question a backlog item of its own, to look at the notes
further, which the change of 2026-12-10 (below) answered. (Basis:
measured, by one reader, the classes and what reached the notes that
reader's judgment; the maintainer's words, quoted.)

Since 2026-12-02 SDD's Finish rereads the notes written since the close
readout before it uses finishing. Finish deletes the workspace after
finishing, but on a local merge or a confirmed discard finishing's
worktree removal takes it first, so notes the suite or bringing a moved
base in had prompted went unread on the clean path; on the loop path
Finish restarts and the next readout carries them. The read above saw
what the deletion costs: the two controllers telling the operator the
offer had lapsed. The reread was the controller's proposal, over
accepting the loss and saying so, which the maintainer accepted; the
clause left the router's Process notes paragraph and its reference as
they were, the maintainer not having ruled then on their unused parts.
Since 2026-12-11 the controller also holds a note made after that reread
for its final reply. While finishing runs the workspace still exists, so
such a note went to its file and was removed with the worktree: the part
of the loss the reread had left. Two readers of the branch that narrowed
the notes found it, and the maintainer chose the fix, the controller's
recommendation, over keeping a backlog item or accepting the loss.
(Basis: judgment, accepted by the maintainer.)

From 2026-12-10 to 2026-12-17 a note was written only where someone could
change what it is about: the operator in their instructions or project,
crucible's maintainers or the host's makers, the note saying where the
change would go. Asking what to do about the notes, the maintainer observed
that "Lots of notes describe, basically, what LLMs occasionally do", that
most of those relayed and some of those withheld were addressable findings,
and "I'm not seeing clear separating criteria"; in the read above, 102 of
213 notes were the controller's own slips. On reading such notes: "if
nothing can be acted upon, then nothing was learned, and all of this feels
basically hopeless", and "Apparently, offering people reports they couldn't
plausibly act upon is a bad idea in retrospect". So the line is drawn where
a note is written, not where it is reported: the controller's proposal,
from those words, which the maintainer accepted. (Basis: the maintainer's
observations, quoted; judgment, accepted by the maintainer, for the test.)

A controller's own slip is not written as such: the maintainer believes
recurring slips "to be mostly non-actionable", "make no mistakes" being
"a meme for a reason", and the controller withdrew its objection that a
slip recurring at one step is a finding about the step. A slip is a note
only as the thing that would have caught it and others of its kind
without relying on anyone's care: a check that runs, an input a seat was
not given, two texts at odds; an instruction to take more care is not
one, and neither is a check for the one case. A slip a seat reports of
itself takes the same test. Against invented levers, the maintainer
proposed asking whether a slip is isolated and whether the lever is
general enough to catch its siblings; the controller folded isolation
into "others of its kind" and added the second half, against
instructions to take care. (Basis: the maintainer's preference, for the
sibling test; judgment, accepted by the maintainer, for not writing
slips as such, the folded form and the second half.)

The test was replayed before its approval, on 2026-12-10: two fresh agents
on different models each applied a draft of it to the notes kept on past
features, 254 notes that both took as real. They agreed on keeping or
dropping 236 (93%): 95 kept by both, 141 dropped by both, 18 split, 17 of
those on rows one of them had marked unsure. Half the splits were over a
step's cost, so until 2026-12-17 a step's cost was no kind of note of its
own; what usually costs much now is, since the test weighs the cost to
expect. Of the 12 findings an earlier reader had picked from the same notes
as the ones a maintainer would most want, 10 were kept, among them some no
close had reported; one, a slip recurring across five features, was dropped
by both; one was not found in the extract. Both agents were models of one
family, and judging a written note is easier than judging in the middle of
a slip. (Basis: measured, by two agents over notes this repository does not
hold; judgment, accepted by the maintainer, for cost.)

With less written, the operator is given every note, each in a line
(similar ones merged, until 2026-12-17): the maintainer's direction ("We probably need to
expand somewhat the reported notes"), in a form the controller proposed.
The offer of the rest, made 19 times and taken none, and the full list
go: the controller's proposal, which the maintainer accepted ("dropping
the rest is probably acceptable"). The draft issue for a note crucible
caused moved into those lines, the maintainer's choice between the
controller's two options ("the issue offer should indeed be moved").
The reference that held the full list's form, which no controller had
read, went too, its rule on preferences and steering moving into the
router's paragraph: the controller's proposal, given as probable in the
approved design and made firm as the controller's call. The break is
permanent and stated in the approved design: an operator whose
instructions asked for the full list every time gets the same lines as
any other, and a note the test leaves out is never written, so it cannot
be asked for later. (Basis: the maintainer's preference, for the
direction and the issue offer's place; judgment, accepted by the
maintainer, for the form, the dropped offer and the break; judgment, an
agent's call the maintainer has not ruled on, for the reference, given
as probable in the approved design.)

Since 2026-12-17 the test is whether the next agent would probably notice
the matter and handle it cheaply. The test of 2026-12-10, whether someone
could change it, let in much that needed no change: 17 of 29 backlog items
filed from notes in five days described gaps resolved sensibly or caught by
an existing check. The controller first proposed "no real cost"; the
maintainer asked "no cost on expectation, though?", since a silent failure
one run happened to catch deserves a note and a fluke that cost a wave may
not. Given ten observations on paper, all 8 runs on the new wording and all
5 on the old noted the three silent failures; a rule that wasted a seat was
noted by 7 of 8 against 2 of 5, and a cheap or one-off matter by none of 8
against 2 of 5. (Basis: measured, for the runs, scored by the controller;
the controller's reading of the items, for the count; the maintainer's
correction, quoted; judgment, accepted by the maintainer.)

## Rejected

- **An independent read of the controller's records before each round
  readout**: a dispatch per round, beside the terminal pass and its second
  read. The maintainer took the clause instead (§ Why).
- **A check that a readout reached the operator**: no design exists, and the
  maintainer took the clause instead (§ Why). The terminal pass's check still
  stops at the records (`docs/decisions/terminal-pass.md`).
- **A human checkpoint between tasks**: a design defect (§ Why).
- **An analyst profile switch**, or per-site "overridable" marks: the
  precedence line already does it (§ Why).
- **A separate approval pause before the campaign**: never used to
  change the shape (§ Why).
- **No stop before the campaign**, the design's approval carrying the
  launch with no wait at the gate: the maintainer kept a stop where the
  gate's message carries a decision ask (§ Why).
- **An unconditional stop before the campaign**: 56 asks on the route,
  the shape or a further round drew no departure (§ Why).
- **No process report unless the operator asks**: the situation before
  process notes, which reaches no operator who does not think to ask
  (§ Why).
- **An offer of the rest of the notes, or a full list on request**:
  offered 19 times and taken none, and with only what someone could
  change written there is little rest (§ Why).
- **The count of notes in the closing line**, the default until
  2026-11-23: a count says nothing about whether anything in the notes
  matters (§ Why).
- **Noting whatever is off, the controller's own slips and any step's cost
  included**, the rule until 2026-12-10: about half the notes were slips
  their reader could not act on, and readers split most over cost (§ Why).
- **An instruction to take more care, or a check for the one case, as
  what would have caught a slip**: neither catches the slips of its kind
  without relying on someone's care (§ Why).
- **An independent reader of a session's records or transcript as a
  standard step**: a strong-model run per feature; one can still be asked
  for.
- **A store for process notes** beyond the workspace: notes nobody takes
  are meant to go (§ Why).
- **Sending notes upstream automatically**: it would send session content
  outward without the operator's consent.
- **A token estimate at the gate**: false precision (§ Why). The README's
  comparisons carry token figures as the maintainer's labelled
  impressions; the gate does not (`docs/decisions/publication.md`).

## What a project may change

The operator's instruction files and direct requests outrank the skills
(`skills/using-crucible/SKILL.md`, the precedence line), so an operator
who wants to read and approve every spec or plan says so, and crucible
shows them; nothing is ever withheld. Their instruction files can likewise
ask for no process notes, and can invite the agent's own preferences and
remarks on their steering; one asking for the full list gets the same
lines as any other (§ Why).

## Changes

- 2026-12-17: the router gains a general clause, purpose over letter, with five limits, the first excepting what a skill lets the controller write unreviewed; the operator is asked before a required step is set aside only where that crosses one; a process note is written unless the next agent would probably notice the matter and handle it cheaply, judged by expected cost; the merging of similar notes goes, making room in the always-loaded text, and what usually costs much counts again; because the maintainer saw agents stop at minor gaps they could resolve, and on paper cases a baseline suite that could not run was put to the operator in all 10 runs without the clause and in none of 8 with it (§ Purpose over letter, § Process notes).
- 2026-12-11: a note made after SDD's Finish rereads the notes is held for the controller's final reply; because while finishing runs the workspace still exists, so such a note went to its file and was removed with the worktree, unread.
- 2026-12-10: a process note is written only where someone could change what it is about, saying where the change would go, a controller's own slip or a seat's only as what would have caught it and others of its kind without relying on anyone's care, a step's cost being no kind of its own; the operator is given every note, each in a line, with the draft-issue offer for those crucible caused, and the offer of the rest, the full list and its reference go; the positions of 2026-11-23 on broad collection and on leaving in what cannot be fixed are withdrawn; because about half the notes were the controller's slips, which gave their reader nothing to act on, the maintainer found no line between notes worth reporting and the rest, and two agents applying the test to 254 past notes agreed on 93% of them.
- 2026-12-07: each part of a decision ask appears where it applies, in every ask: a recommendation and the strongest case against it where the options differ on their merits, a forced course stated as forced with neither, options differing only by the operator's preference laid out with no pick, and what a change withdraws stated where it withdraws something; the landing ask, where the project says how work integrates, is a go-ahead naming anything unusual against landing now; because a landing ask's case against had to be made up, as the maintainer ruled on 2026-12-06, and a forced course's recommendation is ritual.
- 2026-12-02: SDD's Finish rereads the notes written since the close readout before it uses finishing, giving the operator the line on them where one deserves it; because on a local merge or a confirmed discard finishing's worktree removal took the workspace first, and notes written after the readout went unread.
- 2026-12-01: the outcomes of the read of 2026-11-30 are recorded: 174 asks, 32% housekeeping in a unit unlike the earlier counts, 3 of them leaks of the narrowed test; 24 of 103 stated calls or bundles made alone judged the operator's, 13 of them borderline, none of which the operator said should have been asked; the case against given in 119 of 174 asks; and what process notes did, their offer never taken, with the maintainer's words on them. No position changes.
- 2026-11-23: the re-audit's outcomes are recorded: four features where an approval later met a misunderstanding, with no digest run to compare, and another reader's estimate of the decisions put to the operator beside the counts the 2026-11-19 positions rest on. No position changes.
- 2026-11-23: the closing line on process notes says what in them deserves the operator's attention, a hunch named as one and a routine note once it has recurred or its cost is material, with an offer of the rest, and a feature's close says so when nothing does; the count and the main note go; because three features' closes reported six to nine mostly routine notes as a count, which the maintainer found uninformative and endless.
- 2026-11-22: every seat says what was off in its instructions or tools, a seat the controller composes itself through the dispatch composition's return contract, which copies the template's sentence, the maintainer's answer to a question the build left open; and the statement that no notes were made is part of the one line, so an operator's instructions can silence it, owed in a feature's close readout only; because read literally an operator who asked for no process notes still saw it.
- 2026-11-22: with no process notes made, a feature's close says so and other work says nothing; because a branch review asked what the line is then, and at a close silence cannot be told from a skipped step.
- 2026-11-21: process notes: a controller always notes what is off in the process, with its cause, as it happens, a seat saying in its final reply what was off in its instructions or tools, and gives the operator one line when the work ends, the full list where they or their instructions ask; because the maintainer saw such things only when they asked, which spent their attention and reached no other user.
- 2026-11-19: the preset and the campaign's shape are the controller's calls, stated as the design presentation closes and carried by the design's approval, and the campaign gate waits only where its message carries a decision ask, one the record holds open or a change since the approval that the router's test sends to the operator; this narrows the unconditional stop before the campaign the maintainer kept on 2026-11-02, the conditional stop being the controller's proposal from a seat's suggestion, which the maintainer chose over no stop and over the stop as it stood. A choice no skill prescribes reaches the operator only where that test sends it, the controller stating its other calls in its next message. Because in a read of about 400 decisions over sixteen sessions of one code project the 56 on the route, the shape or a further round drew no departure, and the operator departed or raised something new on 45 of 217 product and scope decisions against 4 of 121 housekeeping ones.
- 2026-11-05: a decision ask also gives the strongest case against its recommendation, as a trial on the maintainer's choice; because the lean toward a controller's own recommendations recurred and independent reads do not reach every ask.
- 2026-11-05: decision asks coming last in a block of their own moved to the router's § Decision asks, reaching any message to the operator, and SDD's close readout keeps only "in a final block", since the campaign gate, the umbrella landing and the closing review reached the rule only through a redteaming reference.
- 2026-11-02: the design digest retired, with its `digest.md`, its
  format with its `## Decisions`, `## Positions flipped` and
  `## Open judgments` sections, the round readout's digest-update item
  and the major and minor design distinction; brainstorming's "Digest
  gate" section renamed "Campaign gate", showing the decision record's decisions and open asks inline; decision
  asks stand in a block of their own after every readout's body; on the
  umbrella audit's evidence and its structural fix for buried asks.
- 2026-10-19: the analyst stance stated openly in the README: reading is
  never required and nothing is withheld.
- 2026-10-13: the digest gate approves the campaign launch, its shape
  naming seats, lenses, models and expected rounds.
- 2026-08-06: collaborative design, autonomous execution.
