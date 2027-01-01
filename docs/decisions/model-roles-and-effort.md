# Model roles and effort

## Decision

**Three roles, named in the skills; models named in the host maps.**
Skills and slot cards name a role, never a model
(`skills/subagent-driven-development/references/dispatch-composition.md`
§ Models and effort):

- **the default role**: the strong model almost every seat runs on, and
  the ceiling of the automatic escalation;
- **the bounded role**: for a clearly bounded task, one step below the
  default role, or the default role's model itself where the host has no
  qualifying tier between; no dispatch goes below it;
- **the alternate role**: the host's other strong model, which no
  escalation reaches.

Each host map's Model roles entry names that host's model for each role
and the floor (`skills/using-crucible/references/claude-code.md`,
`skills/using-crucible/references/codex.md`,
`skills/using-crucible/references/antigravity.md`): never a weak, fast or mini
tier, nor an earlier generation by the host's own labels, and every
model the entry names qualifies. The one
other site naming models is the
agent generator's alias map, `MODELS` in `tools/instrument_agents.py`;
the claude-ism scanner flags model names anywhere else in shipped text.
Every dispatch names its model.

**The seats.** The implementer runs on the default role, and a clearly
bounded task may drop to the bounded role. The task reviewer runs on the
default role, every task it reviews; re-reviewers run on the bounded role or
better, and on the very-small lane on the default role
(`docs/decisions/routes.md` § The very-small lane). The adjudicator, the
redteam panel seats and passes, and the branch reviewer run on the
default role, never lowered to save cost; the blind verifier runs on the
bounded role, never lower; the snapshot-blessing agent runs on the
bounded role or better. The default role is stated once, in the dispatch composition's § Models and effort; an instrument's slot card names only its seat's departure from it, or the branch reviewer's floor, in its Model line, and SDD's Models section the seats SDD composes (`skills/subagent-driven-development/references/dispatch-composition.md` § Models and effort; the seven `*.slots.md` cards; `crucible:subagent-driven-development
§ Models`; `crucible:redteaming § Panels`;
`crucible:requesting-code-review § Dispatch the branch reviewer`).

**The alternate role has exactly four triggers:** round 1's swap, where
in a spec campaign's round 1 with two or more seats on the host the seat
the controller judges most architecture-heavy runs on it, named in the
campaign shape at the campaign gate, with no swap in a one-seat round 1 or
the plan phase, and a round 1 recorded degraded handing on a swap no
returned seat ran (`docs/decisions/spec-campaign.md`); work of a kind the host map lists as a weak spot of its
default role, at an implementer, reviewer or redteam seat, never the
blind verifier; the operator's request, at any seat; and a fresh look,
a seat that challenges the work's assumptions where the work's design or
code, or what it builds on, seems wrong to the controller or the operator
asks for one
(`skills/subagent-driven-development/references/fresh-look.md`). A host map
naming no alternate skips all four.

**Escalation is the tier bump alone.** A BLOCKED reasoning problem goes
to an implementer a tier up where one exists, and at the default role to
the operator, who may name the alternate role; SDD's fix waves escalate
nothing, the operator deciding after the third. Where a host gives
the bounded role the default role's model, escalation from it has no tier
to bump to.

**Effort is the operator's.** No flow sets or raises a dispatch's
reasoning effort on any host; a dispatch sets one only on the
operator's request, `ultra` included. The rule is held lightly, so a
measurement can change it. On Codex a seat whose dispatch names its model
and omits effort runs at `default_subagent_reasoning_effort` in the
`[agents]` table of the operator's Codex config, else at its model's
default; before its first dispatch in a session the controller reads that
config in the Codex home holding the plugin and, if it cannot read it or
the key is absent, tells the operator which and recommends `high`
(`skills/using-crucible/references/codex-dispatch.md`; `docs/codex.md`
§ Install). A seat started from Claude Code through `codex exec` takes
`model_reasoning_effort` from that config instead
(`skills/using-crucible/references/claude-code-dispatch.md`). On the
Antigravity CLI a model's name carries its thinking level, so the host map's
choice of name sets it. There are no per-role levels. A Claude Code seat with effort unset was measured
running at the session's effort on the default role and at `medium` on the
bounded role (§ Why, Effort).

A change to the roles, the seats' assignments or the alternate role's
triggers edits this record. At a model release that keeps them, each role
moves by default to the newest qualifying model of its line, an edit to
the host map alone (`docs/dual-runtime.md` § Model floor and effort
policy). A departure from that default, a model kept or another chosen on
a reason the maintainer finds, adds a `## Changes` line here with its
basis, and no paragraph.

## Why

### Strong models, named by role

The floor dates from 2026-08-07: implementers on a strong default, never
a weak tier, because plans written for strong models must not be padded
down for weak ones: "we don't want to write for them". On 2026-10-13 the
maintainer kept implementers on the default role: "our implementers kind
of double as reviewers (superpowers basically assumes that specs/plans
are reliable, and we shouldn't), so we indeed want a powerful model for
implementers". (Basis: the maintainer's preference.)

The roles came on 2026-10-13 from the maintainer's account of practice,
one strong model for almost everything and another for exceptional
persistence, difficulty or judgement and for a less correlated second
opinion, and from the maintainer's requirement: "All of this would change
with effectively every model release, so we need ease of updates". An
agent proposed the three roles, named in the skills and mapped to models
only in the host maps and the generator, and the maintainer accepted. On
Codex the bounded role was at first the default role's model: that host
listed no model of the current generation between it and the fast class
(read on codex-cli 0.162.1), and the maintainer preferred the default model to a
fast one: "Luna in my experience tends to be very tasteless, so I'd
rather exclude them. Sol fallback is OK". Codex then listed a
current-generation middle tier, `gpt-6.1-terra` (read on codex-cli
0.164.0, 2026-10-27); an agent proposed moving the bounded role to it,
and the maintainer agreed ("Yes, please"). Its capability against the
default model is unmeasured. The floor is
judged by the host's own generation labels rather than by a list written
in crucible. (Basis: the maintainer's preference, for the requirement and
the exclusion; judgment, accepted by the maintainer, for the structure
and the move to the middle tier.)

On 2026-11-27 Codex's model list (codex-cli 0.172.0) put a 6.2 line
first and described `gpt-6.1-sol` and `gpt-6-astra`, then the default and
alternate roles' models, as previous generation. Both stayed until
2026-12-10, an exception to the floor, on the maintainer's ruling: "6.1
is kept for now with the justification that 6.2 is deemed inadequate for
a review-driven loop on first reports pending further evidence". The
first reports were two: a design-gate check, in which fresh sessions
failed the gate in five of six on `gpt-6.2-sol` and held it in three of
three on `gpt-6.1-sol`, and a public roundup of the new line's users
(`docs/decisions/runtime-adapters.md` § Codex as a host). Neither
measured a review seat, which is what the roles govern in practice: Codex
as a host is unmaintained, a seat started from Claude Code takes the
default role's model
(`skills/using-crucible/references/claude-code-dispatch.md`), and a
session's own model, which the check measured, is its user's setting and
no role's.

On 2026-12-10 both roles moved to the 6.2 line, `gpt-6.2-sol` and
`gpt-6.2-astra` (read on codex-cli 0.174.0), which ends the exception.
The evidence is the round records of one code project's spec campaigns of
2026-11-27 to 2026-12-09, in which its operator had a `gpt-6.2-sol` seat
added. By the controllers' merged finding lists that seat raised 7.6
findings a seat-round over 12 seat-rounds, 3.2 of them alone, and the
`gpt-6.1-sol` seat 1.6 over 8, 0.1 alone; in the four first rounds where
both read one spec revision, 7, 10, 7 and 7 against 1, 2, 1 and 1.
Whether the paired cards matched was not checked. The spec changes that
followed findings only the 6.2 seat raised (36) and findings only Claude
seats raised (33) were each judged by two judges blind to the source: one
vote of 72 called a change of the first group overbuild and none of 66 one
of the second, both judges called 7 changes needed in each group, and
both called 18 of the 36 an added case or guard, against 4 of the 33. The
maintainer ruled on the default, "Given that 6.1 is basically dominated,
I'd replace it right away (usage limits are a thing)", and on the
alternate, which no measurement covers and no seat started from Claude
Code takes: "Sol 6.2/Astra 6 split doesn't make much sense on development
loads anyway". Unmeasured: how much of either line's reports holds
against the files, from one card; `gpt-6.2-astra` as a seat; a Codex session dispatching on either
model; and the default's weak-spots note, written for an earlier default
and carried over. The campaigns read all ran under their operator's standing
caution about the line, so its effect is not separated. The
branch-review passes a `gpt-6.2-sol` seat sat on, unmeasured at the move,
were read by 2026-12-31 (`docs/decisions/branch-review.md` § What the
extra seats leave in the built work). (Basis: measured;
external, for the roundup; the maintainer's preference, for both moves.)

On 2026-12-12 the alternate role moved to `gpt-6.3-astra`, at the
maintainer's request: "Please bump the Astra version to 6.3". Codex's
list (codex-cli 0.177.1) put that model first and described
`gpt-6.2-astra` as previous generation, which the floor excludes. The
list held no 6.3 model of the default's line and labelled neither
`gpt-6.2-sol` nor `gpt-6.1-terra` previous or legacy, so the default and
bounded roles stayed. Unmeasured: `gpt-6.3-astra` in any role. (Basis:
measured, for the list; the maintainer's preference, for the move.)

Those two moves each added a paragraph here and a `## Changes` line,
though `docs/dual-runtime.md` then sent no model release to the records.
On 2026-12-17 the maintainer settled it: "On models, basically we're
bumping by default unless I find reasons not to". A default move records
nothing beyond the host map; a departure takes a `## Changes` line with
its basis and no paragraph, chosen over a paragraph for every move and
over no record at all, so the reason for keeping a model stays findable
without a paragraph per release. (Basis: the maintainer's preference, for
the default move; judgment, accepted by the maintainer, for a Changes line
over a paragraph.)

### The seats

The blind verifier dropped to the bounded role on 2026-09-28, its mandate
unchanged: checking a fix list against a diff is a clearly bounded task,
and a token-cost audit had counted about 91% of verifier dispatches clean.
A recount of the campaign records on 2026-10-12 did not reproduce that
figure: 40% clean in the same window on the audit's own definition, 60
to 64% on the loosest reading. An agent then recommended moving the
verifier back to the default role, and withdrew the recommendation once
the miss count showed no detectable difference in missed defects between
the default role's model of the time and the bounded role's, on a small
sample and a boundary chosen after seeing the data. On 2026-10-13 the
maintainer kept the bounded role: "OK, let's keep Sonnet (5.5 was
probably an upgrade there as well, but the sample size is too small)".
The tier rests on that ruling, not on the audit's clean rate. The other
seats' rows were an agent's recommendation on 2026-10-13, which the
maintainer did not object to: the panel seats, the terminal pass, the
adjudicator and the branch reviewer stay on the default role, the
adjudicator because its dismissals close findings without further
review, and "the bounded role or better" for reviewers replaced "mid-tier
or better", which no host map defined, with no change of meaning.
The snapshot-blessing agent had no row until 2026-10-27, when an agent
proposed the bounded role or better, since like the blind verifier it
checks one stated claim, and the maintainer approved it.
(Basis: the maintainer's preference, for the verifier's tier; measured,
for the recount; judgment, accepted by the maintainer, for the other
rows.)

The task reviewer moved to the default role on 2026-10-29. Its row had
read "the bounded role or better" since the rename above, and before it
"mid-tier or better", from a proposal of 2026-08-07 that measured
nothing; no measurement in crucible's records supports either wording,
and controllers took the floor. A differential probe (2026-10-28)
re-read 10 past task reviews that had approved, 5 on crucible and 5 on
one other project, each by one fresh default-role seat with no rubric,
given a snapshot at the reviewed head, the diff and the plan task. Where
the original reviewer ran on the bounded role (3 crucible samples), the
seat found every defect a later branch review caught that the original
had missed. Where the original ran on the default role over code (4
samples), both saw the same defects, and where a later fix exists, the
original had staked it MINOR and the ledger carried it to the fix. Model
and rubric are confounded in the first group, and the samples are
small. An agent proposed the default role for every task, and the
maintainer agreed, wondering why the lower tier had been chosen in the
first place. The re-reviewer keeps its row, which the probe did not
look at: an agent's proposal, which the maintainer agreed to. (Basis:
measured, on 10 samples; judgment, accepted by the maintainer.)

On 2026-11-03 the seats' rows stopped repeating the default. Every card's Model line, SDD's rows for its three instruments and redteaming's sentence on the verifier restated the default role and the alternate role's triggers, which § Models and effort already holds for every dispatch; the default is now stated there once, each card keeps only its seat's departure (the verifier's bounded role, the re-reviewer's bounded role or better, the implementer's drop for a bounded task, the branch reviewer's floor), and SDD keeps the rows of the seats it composes, which have no card. An agent's proposal, on which the maintainer left the call to the agent. (Basis: judgment, accepted by the maintainer.)

Read from the transcripts on disk on 2026-11-06 (48 sessions, 2,476 seats,
about 3,890 million input-equivalent tokens at the weights of
`docs/decisions/routes.md`), implementers cost 1,298 million, a third of
the whole, and 426 of 457 ran on the default role. On Claude Code the
bounded role's model costs half the default role's (the platform's price
list, read 2026-11-06), so moving half the implementers would save about
8% at equal token use. That runs against the 2026-10-13 ruling above, on
which implementers double as reviewers, and whether quality would hold on
the bounded role is unmeasured; a clearly bounded task can already drop. An agent's
recommendation to record the figure and open no item, which the
maintainer accepted. (Basis: measured, for the cost; judgment, accepted
by the maintainer.)

### A controller one subagent down

Claude Code lets a subagent dispatch its own, and upstream (superpowers
v6.4.1) offers an opt-in: an orchestrator subagent on a mid-tier model
runs SDD end to end, the controller being the costliest seat. A crucible
controller puts decision asks to the operator mid-run, which a nested one
cannot do until it returns. The maintainer, 2026-10-27: "the barrier is
not insurmountable, but I doubt the size of the cost win".

The same transcripts bound the win on Claude Code. The controller is 33% of a run's cost at the record's weights and 29% at
current prices, cache read at 0.05× and every cache write at the 1-hour 2×
(crucible's own 41%, the other project's 31%, at the record's weights; 17
to 74% by session, median 42%, across the 36 sessions with 10 or more
agents). Only part of that could move: while executing, attributed by what
it last dispatched, it is 16% of a run, and a further 6% is unattributed.
At the bounded role's half price and equal token use, that is about 8%, or
about 11% if all the unattributed part moved too, before the outer
controller's overhead. Token use would not be equal, though: about 78% of the
controller's cost at the record's weights is re-read cache, and a nested
controller starting at execution would carry less context, a saving no
script measured. It comes out of the same shares, and seats' costs do not
change, so before overhead the win is about 8% of a run at equal token use
and under 22% however short the context, the top being arithmetic on those
shares, at the record's weights, not a measurement; the overhead is
unmeasured. No nesting or hand-back
protocol was designed, since the barrier to the operator stands either way. The Codex half was never measured and was
dropped with the item. An agent's recommendation, which the maintainer
accepted on a first statement of "at most about 8%" and again on this one.
(Basis: measured, on
tokens, not quality, the other project's runs ending 2026-10-23; external,
for upstream and the host; the maintainer's preference, for the doubt;
judgment, accepted by the maintainer, for closing it.)

### The alternate role

Round 1's swap is the maintainer's: "probably we need an R1 replacement
for the highest-level redteam seat"; of three readings an agent offered,
the maintainer chose the seat the controller judges most
architecture-heavy ("IDK, I'd go after c?"). It is held lightly. The
weak-spot and operator triggers were an agent's proposal the maintainer
did not object to. (Basis: the maintainer's preference, for the swap;
judgment, accepted by the maintainer, for the other two.)

Compared on 2026-11-06 with stage held fixed, in the 28 spec round 1s
holding seats on both models, the alternate role's seat staked 1.54
BLOCKERs and MAJORs against 2.26 per default-role seat; the default role's
was higher in 18, the alternate's in 6, and 4 tied. Across spec round 1s,
its median seat used 0.56 million input-equivalent tokens against 0.86,
at 2.5 times the base
price on Claude Code (the platform's price list, read 2026-11-06). The
seat is chosen as the most architecture-heavy, not at random, and these
are staked counts, not whether a finding held or only that seat raised
it, so the swap stands on the maintainer's ruling. (Basis: measured, on
thin data.) In the re-audit of 2026-11-23 (its scope and limits in
`docs/decisions/fix-verification-and-merge.md` § Blind verification), in 22
spec round 1s, the alternate-role seat was the only origin of 0.50 merged
MAJORs per seat, against 0.51 for the 45 default-role seats beside it;
lenses were often combined on one seat, so this compares seats, not lenses.
(Basis: measured, on thin data.)

On 2026-10-07 an operator exception naming a model above the default was
deleted as "overly strong"; on 2026-10-13 that model returned as Claude
Code's alternate role, reached by the three triggers rather than by the
operator's authorization alone, with that history shown to the
maintainer. Nothing escalates a stuck seat to it. The maintainer: "Late
waves are generally not stuck, just slowly mining the residual issues.
We'll probably introduce a stuck trigger later." None was added then, the
question left to the re-audit. A seat
is stuck when the same finding fails its re-review on successive fix
attempts. Script counts over the transcripts on disk (2026-11-06; about
120 features with a re-review, on this repository and one other project
whose runs ended by 2026-10-23), none read by eye and little of it real
code under the current rules, point both ways.
11 of 740 parsed re-review verdicts failed (19 of 785 by a looser parse),
though about a third of the re-reviewers wrote no report file and may be
undercounted, and among the 11 at most one feature failed at two separate
re-reviews. Text matching linked none of the 11 to a later verdict, 3 having
none to link to, so it shows no repeat without ruling one out. Of 496
implementers, 6 reported BLOCKED in an explicit status line, all on first
runs, though a status was readable on only 188; none ran on the alternate
role, so nothing shows that role would unstick a seat. Of the 70 tasks
whose fix-wave lines the script captured, none reached a third wave, but
16 of 173 re-review chains reached wave 3 or later, one lane reaching
wave 6. Pointing the other way, repeat wording among BLOCKER or MAJOR
findings rises from round 1 to later rounds on this repository (6.3% to
8.9%, 7 of 111 and 7 of 79), though it falls on the other project (7.1%
to 5.3%, 25 of 354 and 8 of 151). On that project, later-round findings
of any severity closely similar by title to an earlier round's also rise
by round (9%, 30%, 32%), on a noisy measure that shows none on this
repository. Repeat wording appears in more branch reports after the first
pass (37%) than on it (28%). Rounds 2 to 4 kept raising about 2 to 4
BLOCKER or MAJOR findings of any wording per campaign, among those that
reached them. Both caps on fix waves, a task's and a branch review's, end
in an operator ask, and the operator may name the alternate role. (Basis:
measured, for the counts; judgment, accepted by the maintainer, for adding
none then.)

The re-audit of 2026-11-23 (above) found no stuck seat: no finding failed
its re-review twice, in 146 tasks or 58 branch waves. No task reached a second fix wave, and 2 of 93 re-reviews left
a finding open, one cleared by the next wave and one, on the order tests had
been written in, beyond any wave's reach. What recurred was a class of
finding across passes, in two features, each re-review passing its own wave
while it or the next full read found a further case. In one, a fresh look
replaced the hand-set list behind the class, and one more case surfaced at
a later read; the other ran a fourth wave past the cap on the operator's
word and filed its last two minors. So the stuck trigger is closed as not
needed: what recurs is the fresh look's ground (§ A fresh look). The case
against, as put to the maintainer: one project, its implementers on the
default role. An agent's recommendation, which the maintainer accepted.
(Basis: measured; judgment, accepted by the maintainer, 2026-11-23.)

SDD's fresh implementer a tier up at fix waves 4–5 went on 2026-11-02 with
the five-wave loop
(`docs/decisions/task-loop.md`). (Basis: the maintainer's
preference; judgment, accepted by the maintainer, for the return.)

### A fresh look

The maintainer proposed it on 2026-11-07, as the formal form of something
done ad hoc "successfully a few times": a seat on the alternate role to mine
new ideas and challenge assumptions whenever the design or code "seems too
overfitted, fragile, finicky, jagged, inelegant or otherwise problematic to
continue", and, added at the answer, on the operator's request. (Basis: the
maintainer's preference.) An agent dropped "to continue", which sets the bar
at being unable to go on; those words also scoped the trigger to work being
continued, which nobody noticed until a branch review's literal-reading finding,
so a fresh adjudicator's wording restores that scope without the bar: "the
work's design or code, or what it builds on". The bare "the work's" would lose
an existing module the work must extend. The proposal came as a return to the stuck trigger;
an agent read it as a different mechanism (§ Rejected): that one escalates a
failing seat on a count, a question then left to the re-audit, while this
replaces no seat, on judgment, so it did not wait for those runs. (Basis:
judgment, accepted by the maintainer.)

Script counts over the Claude Code transcripts on disk (2026-11-07), matching
prompts by keyword with none read by eye, found 57 dispatches on the alternate
model outside crucible's instruments, 44 of them worded as reviews. Seven
matched idea wording strongly, at least four of those straight after a
maintainer's message naming the model, and a narrower phrase found one more,
the only run a controller seems to have started itself. Only the last message
before a dispatch was checked, and these are matches, not whether a run
helped, which rests on the maintainer's report. Every run was both a fresh
seat and a different model, so nothing separates the two, and the comparison
under § The alternate role counts staked findings, not ideas. (Basis:
measured, on thin data.)

An agent proposed the rest, and the maintainer accepted it. Since such runs
look operator-started and a bare "seems" may rarely fire, the trigger names
signs beside the judgment, over judgment alone or a hard trigger on a repeat
hit; the case against, that a list becomes a checklist and a late wave's second
patch may be ordinary, was put to the maintainer. The rule sits in the router,
the one text every controller holds at every phase, with its procedure in a
reference and no instrument of its own. A second look at the same problem goes
to the operator, since the seat costs 2.5 times the base price on Claude Code.
No wording test ran, the one on the around-the-diff rule (2026-11-06) having
cost about 2.1 million tokens by the controller's tally. (Basis: judgment,
accepted by the maintainer.)

In the re-audit of 2026-11-23 (§ The alternate role) six fresh looks ran,
all on the alternate role, all on the controller's judgment and none at the
operator's request, each given symptoms only. Three were adopted in full and
one in part; one fed a stop recommendation that the operator overrode by
widening the work, and one was not adopted, the operator then dropping the
design it had endorsed. No later read in those features reopened a design a
fresh look had reshaped, though the reads stop at each landing. Four fired
at a passage's third patch, a round after the router's sign of a second; in
three other places the sign was named and none ran, the controller putting
the choice to the operator or patching again. (Basis: measured.) The
timing stays a matter of the router's signs, not a trigger (2026-11-24):
the signs sit beside the controller's judgment, chosen over a hard
trigger on a repeat hit (above). (Basis: judgment, accepted by the
maintainer.) In the read of 2026-11-30 (its scope and limits in
`docs/decisions/fix-verification-and-merge.md` § Blind verification) 9
fresh looks ran on the code project, all on the alternate role, 8 in a
campaign or at its close and 1 during execution, each on a named
passage, and three re-shaped a design. Controllers' own notes recorded
the fresh look coming one or two hits after its sign, a second patch to
one passage, in four code features and one of crucible's own. (Basis:
measured; the notes the controllers' own.)

The look's brief names, among the symptoms, each mechanism the shape
rests on that exists only as text, and its mandate builds and runs a
stand-in of such a step (2026-12-19). The brainstorm measures a step no
run has shown (`docs/decisions/the-spec.md` § Why, The premise), but a
mechanism a round's fix adds or re-shapes never meets that step. In one
code project's campaigns, rounds raised majors against the text the round
before had written for such a mechanism, a process-kill routine in one
and a new reading of a text in another, until a fresh look built a toy or
prototype and ran it; the process-kill toy settled that mechanism's
design, not its time bound. The look that built the first toy had been
invited to by the controller's own brief, which `fresh-look.md` did not
ask for. A wording test rebuilt those two campaigns at round 2's merge,
where the repeat stood: each run one fresh agent on one host's default
model, playing the controller from the records, the artifact and the
project's code at that revision, five runs per case and variant, scored
by hand against a key written before the first run returned. A hit put a
stand-in run of the mechanism the findings hit before the artifact's next
review, in the controller's own steps or a seat's brief. On the
process-kill routine the earlier text scored 2 of 5, both probing one
link of their own fix, and the mandate sentence alone 5 of 5. On the
reading the earlier text scored 0 of 5, every run sending a fresh look
with no run in its brief; the mandate sentence alone 1 of 5, three runs
pointing at the mandate without naming a run; with the symptoms clause
as well 4 of 5, the fifth aiming its look at another passage. The limits:
one project; the runs judge the brief, not whether the seat then builds
the stand-in; one reader, not blind; each run had the records laid out,
which a controller under load must find; and the symptoms clause was not
run on the process-kill case. A check firing at a round's merge without
the controller noticing the repeat, which the backlog item on paper
rounds that this change resolved also asked for, was not weighed apart: when a fresh look fires stays with the
router's signs (above, 2026-11-24). The stand-in's agents run on the
model the step's real run takes, which the controller names, since a
stand-in on the seat's own model can show a step working that the real
one would not. The seat's own agents are delegation its
assignment grants (`docs/decisions/instruments.md` § No delegation);
whether a seat on Codex can start them is unverified. (Basis: measured,
2026-12-19, 25 runs; judgment, for shipping both clauses, the
controller's proposal accepted by the maintainer, 2026-12-19, and for
the stand-in's model, a branch reviewer's finding whose fix the
maintainer approved, 2026-12-19.)

### Effort

The rule is the maintainer's, from the 2026-10-13 campaign: "if we want
effort escalation, then it needs to be relative to a controller. Probably
shouldn't automate it, though, sneaky Fable Max would be really draining.
I'd guess we'd better leave it out as a main flow and go with 'when
things aren't right, talk to the user'?" Asked at the close whether that
was final: "that was an expression of uncertainty". Hence the light
hold. (Basis: the maintainer's preference.)

On Codex the ruling's premise, that an unset effort follows the
controller, turned out false when the model is named. In the August and
September sessions, 52 of 52 spawns that named their model and omitted
effort ran at that model's default (codex-cli 0.146.1 to 0.153.4), and a
probe on 0.162.1 (2026-10-14), under a `medium` parent, gave the child
`low` without the config key and `high` with it. Asked whether effort
could be "properly user-configurable", an agent proposed the host's own
key, which the operator sets once and a plugin upgrade leaves alone, with
`high` recommended, and the maintainer agreed. The controller reads the
config from the Codex home found through the plugin root's path, because
a Windows sandbox maps `~` and `CODEX_HOME` to its own account (seen on
codex-cli 0.149.0). Codex has one key for every spawned agent, so
per-role levels are not available. (Basis: measured; the maintainer's
preference, for user configuration; judgment, accepted by the
maintainer, for the mechanism.)

Claude Code's agent-dispatch tool takes an effort setting (its schema,
read 2026-10-13 and again 2026-10-20), used only on the operator's
request. (Basis: external.)

What a seat runs at with it unset was read on 2026-11-05 from the host's own
records, the `effort` field in the transcripts of one session's 325 subagents,
none of its 327 dispatches setting one (Claude Code 2.1.316 to 2.1.318). Under
a session at `high`, 169 Opus and 5 Fable subagents ran at `high`; under
`xhigh`, 86 Opus ones ran at `xhigh`; all 65 Sonnet ones, 9 of them under
`xhigh`, ran at `medium`. So the default role's seats followed the session,
which the tool's description ("its usual effort") does not suggest, and the
bounded role's did not. The alternate role's ran at the one level seen, which
cannot tell following the session from a default of `high`. Only those two
session levels were seen, and why Sonnet stays at `medium` was not
established. Told this, the maintainer accepted an agent's recommendation to
leave the rule as it is: no defect from it has been noticed, though nothing
searched for one, and setting `high` on the re-reviewer and the verifier
would cost more with no evidence for it.
(Basis: measured; judgment, accepted by the maintainer.)

## Rejected

- **Model names in the skills**: every model release would touch every
  skill that names a seat's model.
- **A stuck trigger for the alternate role**: closed on 2026-11-23 as not
  needed, since in the re-audit's runs no finding failed its re-review
  twice and what recurred was a class of finding across passes, the fresh
  look's ground (§ Why). A fresh look replaces no seat and is not a stuck
  trigger (§ A fresh look).
- **A claim check of its own on text adopted from a fresh look**: in one
  spec campaign (2026-12-19) the round after an adoption raised majors where
  the new rule met code nobody had checked it against. Two checks already
  applied, of the wave's new claims about code and of what each new rule
  touches (`skills/redteaming/references/fix-application.md`), and the
  round's fix list shows no sign of the second. Another check would save no
  round, since a fix that re-shapes a major mechanism gets another panel,
  or at the cap a decision ask whose answers include another round. The
  case against, put to the maintainer: that panel would read cleaner text,
  which matters most in the last round allowed. (Basis: a single incident;
  judgment, the controller's proposal accepted by the maintainer,
  2027-01-01.)
- **Automatic effort, or a flow choosing `ultra`**: the maintainer's
  ruling, held lightly; on Codex `ultra` also carries automatic task
  delegation (`docs/decisions/instruments.md`).
- **An operator exception naming a model above the default**: "overly
  strong"; the alternate role reaches that model by its triggers instead.
- **Per-role effort levels set on each Codex dispatch**, the maintainer's
  tentative first answer: one host key covers every seat and survives
  upgrades.
- **Reading the Codex controller's own effort from its rollout file**:
  the format is undocumented, sandbox access and freshness are untested,
  and seats would follow a controller set to `xhigh`.
- **A controller one subagent down on a cheaper model**: it cannot reach
  the operator mid-run, and the saving before an unmeasured overhead is
  about 8% of a run at equal token use and under 22% however short its
  context (§ A controller one subagent down).

## What a project may change

The operator's instruction files and direct requests outrank the skills
(`skills/using-crucible/SKILL.md`, the precedence line). They may name a
model, the alternate role's included, or an effort level for any seat;
the operator's request is one of the alternate role's triggers and the
one way a dispatch gets an effort. On Codex the seats' effort is the
operator's config key.

## Changes

- 2027-01-01: a claim check of its own on text adopted from a fresh look is listed as rejected; because two checks already reach such text and another would save no round. No position changes.
- 2026-12-31: the branch-review passes a `gpt-6.2-sol` seat sat on are no longer listed as unmeasured, their read recorded in `docs/decisions/branch-review.md`; no position changes.
- 2026-12-23: the Antigravity CLI's roles: default `Gemini Neon (High)`, the model the runs were made on; alternate `Gemini Carbon (High)`, unmeasured; bounded the default's, since agy presents the rest as fast tiers. Google's posts call Carbon its strongest for long-horizon engineering, and a third-party index of late November puts Neon level with it or ahead, at unequal thinking levels, so which is the better default is open. Naming a model there sets its effort, which no flow otherwise does.
- 2026-12-19: a fresh look's brief names, among the symptoms, each mechanism the shape rests on that exists only as text, and its mandate builds and runs a stand-in of such a step, a toy or fresh agents of its own on the model the real step takes, writing only in its scratch directory, outside the suite bound, reporting a step it could not run; because campaign rounds argued on paper over mechanisms a round's fix had re-shaped until a fresh look ran one, and under test the two clauses moved controllers' briefs to a stand-in run where the earlier text did not (§ A fresh look).
- 2026-12-17: at a model release each role moves by default to the newest qualifying model of its line, an edit to the host map alone, and a departure from that default, a model kept included, adds a `## Changes` line with its basis, no paragraph; because the maintainer ruled the default, and the two moves before it had each taken a paragraph against `docs/dual-runtime.md` (§ Strong models, named by role).
- 2026-12-12: Codex's alternate role moves to `gpt-6.3-astra`, at the maintainer's request; because Codex's list now puts that model first and labels `gpt-6.2-astra` previous generation, which the floor excludes.
- 2026-12-10: Codex's default and alternate roles move to `gpt-6.2-sol` and `gpt-6.2-astra`, which ends the floor's exception, on the maintainer's rulings; because in one code project's campaigns the 6.2 seat raised several times the 6.1 seat's findings, blind judges found the changes its lone findings led to no more overbuilt than the Claude seats', and the gate check of 2026-11-27 measured a session's own model, which no role sets.
- 2026-12-02: the very-small lane's re-reviewer runs on the default role, its reasons recorded in `docs/decisions/routes.md`; because on the lane it checks the controller's own fix.
- 2026-12-01: the outcome of the read of 2026-11-30 for fresh looks is recorded: 9 ran, three re-shaping a design, and controllers' notes found them late after their sign in five features. No position changes.
- 2026-11-27: Codex's roles stay for now on the models read on codex-cli 0.164.0, an exception to the floor now that Codex labels two of them previous generation; because the maintainer deems the line that replaced them inadequate for a review-driven loop on the first reports, pending further evidence, and a seat started from Claude Code takes the default role's model.
- 2026-11-24: fresh looks firing at a passage's third patch, a round after the router's sign of a second, stay a matter of the router's signs, not a trigger, its reason recorded; no position changes.
- 2026-11-23: the stuck trigger is closed as not needed, no longer waiting on the re-audit, on an agent's recommendation the maintainer accepted; because in 146 tasks and 58 branch waves of one code project no finding failed its re-review twice, and what recurred was a class of finding across passes, which a fresh look addresses. What those runs' six fresh looks did, and the alternate-role seat's unique merged MAJORs in round 1, are recorded.
- 2026-11-07: a fresh look joins the alternate role's triggers as a fourth, on the maintainer's proposal, scoped to the work's design or code or what it builds on, with signs beside the judgment and a second look going to the operator; because rethinks done ad hoc helped and came mostly from the operator asking. The automatic stuck trigger stays declined, since this replaces no seat.
- 2026-11-06: a stuck trigger stays out for now and its question moves to the re-audit, no longer open in the backlog; because a read of late waves and rounds points both ways, its limits in § Why, and both caps on fix waves already reach the operator.
- 2026-11-06: a controller one subagent down is rejected, since it cannot reach the operator and its saving at equal token use is small, the shorter context's saving and the Codex half unmeasured; the implementers' cost share and a comparison of the alternate role's seats in the same round are recorded, and neither changes a row.
- 2026-11-05: what a Claude Code seat runs at with effort unset is measured from host records; the operator-only rule stays, since no defect from the difference on the bounded role has been noticed.
- 2026-11-04: a round 1 recorded degraded hands on a swap no returned seat ran to the next round (`docs/decisions/spec-campaign.md`).
- 2026-11-04: a seat started through `codex exec` names no effort either, and takes the key that run reads from the operator's Codex config, so effort stays the operator's on this route too.
- 2026-11-03: the default role is stated once, in the dispatch composition's § Models and effort; the slot cards' Model lines keep only a seat's departure from it, SDD's Models section drops the implementer's, task reviewer's and re-reviewer's rows, and redteaming drops its sentence on the verifier's role; because each restated what every dispatch already shares.
- 2026-11-02: SDD's escalation row for fix waves 4–5 and its fresh
  implementer a tier up retired with the five-wave loop; the tier bump
  stays for a BLOCKED reasoning problem (`docs/decisions/task-loop.md`).
- 2026-11-02: round 1's swap is named at the campaign gate, the digest
  gate's new name, the design digest being retired
  (`docs/decisions/operator-steering.md`).
- 2026-10-29: the task reviewer's row reads "every task it reviews", a
  plan's task marked branch review only having no task review
  (`docs/decisions/task-loop.md`).
- 2026-10-29: the task reviewer runs on the default role, every task,
  after a differential probe of past task reviews; the re-reviewer keeps
  the bounded role or better.
- 2026-10-27: no dispatch reference states the no-tier-bump case any
  more, since Codex's dropped it; the escalation paragraph states the
  case host-neutrally.
- 2026-10-27: on Codex the bounded role moves from the default role's
  model to `gpt-6.1-terra`, since that host now lists a
  current-generation middle tier.
- 2026-10-27: the snapshot-blessing agent gets a row, the bounded role
  or better, since it had none.
- 2026-10-14: effort the operator's on both hosts, set on a dispatch only
  on request and held lightly; on Codex the seats' effort from the
  operator's config key, checked before the first dispatch, `high`
  recommended; no per-role levels.
- 2026-10-13: three roles named in the skills, models only in the host
  maps and the generator's alias map; the floor by the host's own labels;
  the seats' rows; the alternate role's three triggers; escalation the
  tier bump alone.
