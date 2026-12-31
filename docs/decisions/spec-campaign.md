# Spec campaign

## Decision

**Scope.** Redteaming reviews specs and plans and nothing else: a spec, or a folded spec+plan document, gets the spec campaign, and a plan gets the plan phase (`docs/decisions/plans.md`). Open-ended, project-wide issue-mining is out of its scope, and whole-branch review of implemented code belongs to `crucible:requesting-code-review` (`crucible:redteaming § Overview`).

**Round 0.** Before any panel on every spec campaign, one standalone agent, the campaign's one controller-composed dispatch, a fresh look aside, builds a claim table, checks liveness and runs the artifact's regex and CLI claims rather than reading them. Its fix list lands before round 1 with no verifier of its own, and round 0 consumes no round of the cap (`crucible:redteaming § Round 0 — mechanical pre-pass`).

**Panels.** Panel size tracks the artifact's maturity and size, never a fixed number, its calibration advisory. Every seat reads the whole artifact, its lens only ordering the search, and no seat sees another's report; lenses rotate across rounds and mix per artifact, and outside-the-frame, which asks whether the design solves the problem the request poses, is carried by one seat of a spec campaign's round 1 and no other, a degraded round 1 aside (below; `skills/redteaming/references/panels.md`). Nothing tallies lenses to demote one; the roster changes when the skill does. In a spec campaign's round 1 with two or more seats on this host, the one the controller judges most architecture-heavy runs on the alternate role (`docs/decisions/model-roles-and-effort.md`).

**A seat on another host.** It runs only where the operator's instructions or request ask for one, never on crucible's proposal: an extra seat, read-only, beside the round's seats on this host, which stay complete without it. Its loss costs the round nothing, though the round readout names it; its dispatch tells it the time limit at which it is stopped; and its findings are each checked against the files before they merge (`skills/redteaming/references/panels.md`; `skills/redteaming/references/merge-and-finding-hygiene.md`; `skills/using-crucible/references/claude-code-dispatch.md`).

**The general lens.** Every multi-seat round has at least one general seat, with no box, and a one-seat round is general by default; a one-seat round 1 carries outside-the-frame beside general (`skills/redteaming/references/panels.md` § Panels).

**Right-sizing.** The right-sizing seat's product is scope-cut decisions, and it is judged by them. It sits in round 1 and is re-seated mid-campaign or when the controller judges the artifact has grown far enough to need it; what it attests as right-sized is cut only by a logged ruling (`skills/redteaming/references/panels.md`). A fix that removes machinery outranks one that adds it, all else equal (`crucible:redteaming § Fix application and blind verification`).

**Quorum and degraded rounds.** Every lost or crashed seat is recorded, and a round that lost one, a seat on another host aside, is topped back up or recorded degraded. A degraded round never counts toward convergence or against the cap, a one-seat round that loses its seat is degraded, and two consecutive degraded rounds go to the operator as an infrastructure escalation. A round 1 recorded degraded hands on what no returned seat ran, the goal check, the outside-the-frame lens or the swap, to the next round, a degraded one handing it on the same way (`crucible:redteaming § Panels`; `skills/redteaming/references/panels.md`).

**Stop rule and cap.** The campaign stops after the first numbered panel round once overturning a major mechanism after code is no longer reasonably expected: the overturn question (`skills/subagent-driven-development/references/review-terms.md` § The arrangement questions, § An umbrella's overturn question). The call is the controller's judgment, not put to the operator to confirm, over the round's records, the seats' forecasts included, never conversation memory; finding counts and finding provenance are not signals, and severity is not the trigger. A round whose own fix wave adds, removes or re-shapes a major mechanism is never the stop round, at least one numbered panel round runs once a campaign is chosen, and the terminal pass always follows and checks the stop's basis (`docs/decisions/terminal-pass.md`). In a spec campaign every panel seat's verdict forecasts the answer (`skills/redteaming/seat-prompt.md`), and every numbered round's readout answers each forecast overturn by the mechanism it names (`skills/redteaming/references/round-readout.md`). The cap is 4 rounds, degraded rounds excluded, counted from the records: the campaign's guarantee that it ends, bounding rounds, not spend. An overturn still reasonably expected at the cap, a cap round whose own wave re-shapes a major mechanism, or any BLOCKER or MAJOR still open there goes to the operator as a decision ask (`crucible:redteaming § Stop rule and terminal pass`). Before dispatching the terminal pass the controller waits for an answer, a deferral included, to each decision ask the readouts carry whose answer it judges could change the artifact, a premise ask aside (same section). A premise finding (`docs/decisions/evidence-and-findings.md`) is merged `parked` as a decision ask and is never an open finding here: it opens no fix wave, holds no cap and no stop, and at the cap is put to the operator alone; a ruling that upholds it changes the artifact by the path any ruling's change takes (`skills/redteaming/references/round-readout.md`), and one still open at the close is carried in the close readout (`skills/redteaming/references/merge-and-finding-hygiene.md`; `skills/redteaming/references/premise-asks.md` § Premise findings; `docs/decisions/umbrellas.md`).

**Focused checks.** Panel seats, the round-0 pre-pass, the blind verifier and the terminal pass run a focused check where a claim needs one, never a package-wide suite, and recommend heavier validation in their reports (`skills/subagent-driven-development/references/review-terms.md` § Suite bound). The task reviewer and re-reviewer are held to focused checks as well; the implementer is the one seat its template sends to the full suite, save a change touching only documents, files the product neither runs nor loads, for which it runs the project's tests and checks that read them and says so (`skills/subagent-driven-development/implementer-prompt.md` § Tests: Test-First, Evidence Before Done). The controller on the very-small lane runs its gates the same way (`skills/subagent-driven-development/references/very-small-lane.md`), and SDD's Finish still runs the full suite, or the project's merge gate, on the branch's head (`skills/subagent-driven-development/references/finish.md`).

**Operating stance.** Redteaming assumes a baseline error rate in controller-authored text and budgets blind verification and the terminal pass for it; errors, the controller's own included, are reported in the flat register of any other finding. It makes shading a record, not erring in it, the only reportable failure of the reporting duty, and forbids citing the stance to skip, soften or summarize any reporting duty (`crucible:redteaming § Operating stance`).

## Why

### Where the campaign comes from

Upstream reviews a spec through the author's inline self-review and the
user's read of the written file; a spec-document reviewer prompt ships
beside the skill, and no skill text at v6.2.0 dispatches it
(`superpowers/skills/brainstorming/SKILL.md`,
`superpowers/skills/brainstorming/spec-document-reviewer-prompt.md`).
Crucible's campaign grew instead from the maintainer's own redteaming
skill, rebuilt on two studies of how that skill had run on another
project (2026-08-05): one over its git history (474 campaigns, about
1,028 fix commits, February to August 2026), one over session
transcripts (10 multi-agent rounds, 37 seat reports, about 360 raw
findings). (Basis: external, for upstream; measured, for the studies.)

### Scope

The maintainer reported that the skill had been borrowed for
project-wide audits and that this use was never intended; such an audit
needs its own framing (2026-08-06). (Basis: the maintainer's
preference.)

### Round 0

In a classified sample of 141 findings from the git-history study, 14%
were the artifact claiming something false about existing code:
mechanically checkable, and concentrated in early rounds. The liveness
class, a mechanism something reads that nothing writes, surfaced as late
as round 16 in one campaign. A non-adversarial pass catches both before a
panel pays for them, and its fixes need no verifier because the next
dispatch is a full-scope panel (crucible's first design, 2026-08-06).
When templated seats became generated instruments (2026-09-30), the
pre-pass, one per campaign, stayed controller-composed. (Basis:
measured, for the classes; judgment, accepted by the maintainer, for the
pass.)

Until 2026-11-02 an artifact with no code baseline got no round-0 agent,
one round-1 seat checking its claims against its inputs first, and the
folded lane gave a code baseline as its reason for always running round
0. The skill text rewrite made round 0 one rule for every spec
campaign: its audit counted round 0 among the reads that catch real
defects, an artifact with no code baseline is rare, and one rule
replaces two. Its prompt stakes severities since then too, because
severity now decides whether a fix list takes a finding. (Basis:
judgment, accepted by the maintainer, for the rule; judgment, an agent's
call the maintainer has not ruled on: round 0 stakes severities.)

A read of 2026-12-03 took every spec round-0 pre-pass in both re-audits of
one code project, 36 of them (crucible 0.33.1 and the 0.38 pre-releases;
standard and folded routes; one to four rounds), and their 118 BLOCKER or
MAJOR findings, each judged by one of five readers. Had round 0 not run,
round 1's panel would have met 103 (26 observed, a round-1 seat raising
the same defect anyway; 77 judged, an upper bound, since round 1 read the
corrected artifact), a later round or the terminal pass 2 and nobody in
the campaign 7; 6 were undetermined. Had the whole campaign been skipped:
the implementer 48, the task reviewer 2, the branch reviewer plausibly 11,
the plan phase 7, nobody 41 (22 with a cost by the readers' own cost
column, 19 reasons or attributions no code reads), undetermined 9. Round
1 met round 0's unverified fixes: three readers found 7 of 17, 9 of 19
and 10 of 18 later wrong, incomplete or drifted, a fourth named 6 of 28,
and in one campaign 7 of round 1's 10 MAJORs sat on text round 0 had
added. The 36 pre-passes took 2.37 million seat output tokens, about 66
thousand each. The in-campaign verdicts had no second reading; one reader
re-judging an earlier read's five campaigns (`docs/decisions/routes.md`)
blind agreed on 13 of 17 after-code verdicts. (Basis: measured, each
verdict a reader's judgment.)

A replay the same day took four campaigns rich in round-0 findings. Each
one's round-1 panel on the controller's host (14 seats in all; same
models; the current seat template; lenses cut back where they carried
round-0 knowledge; no seat on the other host) read the artifact as it
stood before round 0, against the code of that date, and two scorers
compared the reports with round 0's and with the round 1 that ran. Of
round 0's 31 MAJORs the panels raised 28 as the same defect, 17 at MAJOR
and 11 at MINOR only, 2 more in part, and missed 1; the 28 drew 62 seat
mentions, about 2.2 each. BLOCKER and MAJOR findings of round 0's classes
came to 34 mentions over 19 defects, against 15 over 13 in the round
that ran; design findings to 20 over 14, against 24 over 16, though the
round that ran also judged round 0's fixes. Seat output matched the round
that ran, and the replay raised two factual MAJORs on claims round 0 had
marked true. (Basis: measured, on one project.)

So panels would meet nearly every round-0 MAJOR, mostly several seats at
once: the pass saves duplicate work at the merge more than it finds what
panels miss. That is the maintainer's reading of its purpose: without it,
round-1 seats would raise the same false factual claims, a correlated
load to deduplicate that could crowd out their attention to the design.
Whether it does is untested: at about 2.5 design MAJORs a seat, detecting
a fall of half needs about 20 seats per arm, a fall of a fifth about 140.
Round 0 stays as it is, and no such test is scheduled. (Basis: the
maintainer's preference, for the purpose; judgment, accepted by the
maintainer on 2026-12-03, for closing the question unchanged.)

### Panels and lenses

From the transcript study: in a round, the third to fifth seats
typically added 2–6 unique BLOCKER or MAJOR findings each and none was
fully redundant, while yield fell with the round number, to 1–2 unique
substantive findings from a third seat in a late confirmation round.
About 60% of BLOCKER-class defects were found independently by two or
more seats, minors mostly by one: the full-scope mandate is what buys
that confirmation. Correctness seats had the highest substantive
density. The general seat varied most and produced the sample's
highest-value report, attacking measurement validity, which no named
lens owned; that is why
every multi-seat round keeps one and why evidence-and-inference became a
lens of its own. The 4–5 calibration is that sample's number, fixed on
2026-08-07; the data is thin, so it stays advisory. (Basis: measured;
judgment, accepted by the maintainer, for the roster and calibration.)
Two reads of one code project's runs (2026-11-23 and 2026-11-30) found
round 1 seating two seats in 10 of the first read's 23 campaigns and
four or five in 10, and two to five on this host in the second read's
13: what controllers chose, never what serves, and only
controlled runs, which the maintainer judges too expensive, would
re-derive the number. On 2026-12-03 the maintainer ruled that it stays
as it is, advisory and one project's. (Basis: measured, for the choices;
judgment, accepted by the maintainer, for keeping it.)

The abstraction-level lens counters mechanism creeping into a spec's
binding sections, which is how specs grow (`docs/decisions/the-spec.md`;
judgment, accepted by the maintainer, 2026-08-05). Rotation and custom
lenses were in the maintainer's earlier skill, were lost in crucible's
rewrite with no recorded reason, and returned on 2026-10-13. (Basis:
judgment, accepted by the maintainer.) Per-lens tallies were built to
inform demotion and retired when no decision ever used one
(`docs/decisions/rejected-machinery.md`); demotion was ruled the
maintainer's call, never the controller's, on 2026-08-07. (Basis:
judgment, accepted by the maintainer.)

The outside-the-frame lens came on 2026-11-02 with the skill text
rewrite, beside premise findings kept without their holds. The
rewrite's audit of recorded runs found real catches coming from first
reads of a design, the first panel round among them, and the lens sits
in round 1 alone. (Basis: measured, for where catches come from;
judgment, an agent's proposal accepted by the maintainer, for the lens
and its seat.) In the re-audit of 2026-11-23 (its scope and limits in
`docs/decisions/fix-verification-and-merge.md` § Blind verification), 8
round-1 seats carrying that lens alone were the only origin of 5 merged
MAJORs, 3 of them premise findings: 0.63 per seat, against 0.32 for the 25
other seats beside them. (Basis: measured, on thin data.)

Unless the operator asks otherwise, every panel runs on one host's
model family. A model judging outputs
can favour its own: "Self-Preference Bias in LLM-as-a-Judge" found a
significant degree of it in GPT-4 (https://arxiv.org/abs/2410.21819).
In "Replacing Judges with Juries", a panel of smaller judges from
disjoint model families outperformed a single large judge, with less
intra-model bias, at over seven times lower cost
(https://arxiv.org/abs/2404.18796). That self-preference risk was
accepted on 2026-08-07, to be revisited once a second runtime worked.
(Basis: external; judgment, accepted by the maintainer, for accepting
the risk.)

The revisit came on 2026-11-04: a seat on another host runs only where
the operator asks, and the risk stays accepted for a panel with none.
The recorded yield was thin and uncounted at the time: one BLOCKER, a
fatal flaw in the option Claude had picked; one MAJOR another seat also
raised, backed by an executed probe; one clean return after a short
read; one audit with nothing the others missed and about half its
claims holding only partly, mostly on attribution; one large review
with nothing beyond the losses already accepted; and the run on the
lane that added it, with no findings where that lane's branch review
found a binding line left uncorrected. That does not justify
proposing the seat to everyone, and the audit is why each finding is
checked before it merges. It is an extra seat so that a usage limit, an
expected trade-off on the other host, costs the round nothing. It
follows the read-only rule every seat follows, under the same status
check (`docs/decisions/shared-tree.md`); its sandbox and approvals are
whatever the operator's Codex config sets. Its dispatch once forced a
read-only sandbox, stricter than that rule, since it also refused the
scratch probes other seats run, and the sandbox did not hold: under a
Codex config with the automatic approvals reviewer, sessions on
codex-cli 0.172.0 requested escalation and had their writes approved.
Pinning the approval policy would have held it; the maintainer chose
the rule every seat follows, expecting few problems in practice. The
readout names a lost seat so that a broken setup cannot silently turn
the operator's instruction into nothing. The README's recommendation is
the maintainer's own and is labelled anecdotal. (Basis: measured, on
thin data, for the yield; judgment, an agent's proposal accepted by the
maintainer, for the form; measured, for the sandbox's bypass; the
maintainer's preference, for the recommendation and the seat's
sandbox.)

The run on that lane, from Claude Code with crucible enabled on Codex,
took about 2 minutes and 101k tokens. Its session recorded medium, the
operator's `model_reasoning_effort` and below the `high` `docs/codex.md`
recommends, which qualifies its place in the yield. Its commands read its
template first and no router, the whole basis for the README's "needs
no switch". A run still going after 30 minutes counts as lost: the
figure is a judgment, generous beside that run, and the one hung run on
record was under a fresh Codex home on Windows. (Basis: measured, one
run; judgment, an agent's call the maintainer has not ruled on, for the
figure.)

A count on 2026-11-06, with stage held fixed: of 179 Codex session logs,
24 named a round and had findings that could be parsed, and 23 had seats
on this host in the same feature, phase and round. In a spec's round 1
(14 pairs) the Codex seat staked 1.36 BLOCKERs and MAJORs against its
peers' mean of 1.94, and 4.29 MINORs against 5.61; it staked more
BLOCKERs and MAJORs in 3 pairs, fewer in 9 and as many in 2. In round 2 (5
pairs) it staked 1.00 against 0.50, and 0.40 MINORs against 5.60. Other
cells hold 2 pairs or fewer. These count staked severities, not whether
a finding held or only that seat raised it, which is what the seat is
for, so they neither support nor settle its place. (Basis: measured, on
thin data.) In the re-audit (§ Panels and lenses), 21 such seats beside
round-1 panels were the only origin of 2 merged MAJORs and one of several
origins of 21, against 0.46 unique MAJORs per seat for the panels' own
seats. (Basis: measured, on thin data.)

### Right-sizing

From the git-history study: 77% of rounds grew the artifact, later
rounds grew it more, specs ended 1.4 to 3.4 times their drafted size,
and a simplification lens lost consistently; in the transcript study its
seats filed the round's correctness blockers instead, and the study
suggested folding it into another seat. The maintainer reframed the seat
on 2026-08-05: its product is cutting overdesign, not document size. On
2026-08-06 the maintainer made growth a soft signal, a design that
genuinely explodes being one to split anyway, and on 2026-08-07 kept the
seat against the folding suggestion, seated in round 1 and periodically
after. (Basis: measured; the maintainer's preference, for the seat and
the soft gate.) A mechanical token count once drove the re-seat; it ran
116 times, and one re-seat it tripped found three over-subtraction
MAJORs in an amendment just applied. It went on 2026-10-10 with the
script that parsed the records, and git's line counts took its place,
moving into the round record's trace on 2026-10-13. (Basis: measured;
judgment, accepted by the maintainer.) On 2026-11-02 the skill text
rewrite retired the counts, among the campaign mechanisms its audit
found catching little or never running, and the re-seat became the
controller's judgment on how far the artifact has grown. (Basis:
judgment, an agent's proposal accepted by the maintainer.)

### Quorum and degraded rounds

A crashed seat's silence is not a clean pass, and a round missing a seat
reads less than its panel was sized to, so it neither counts toward
convergence nor spends the cap; a quota or infrastructure stall pauses
the campaign rather than wedging it, and repeated loss is the
operator's to fix (crucible's first design, 2026-08-06). The top-up gate
is the seat-replacement rule execution uses
(`docs/decisions/shared-tree.md`), applied to campaign seats on
2026-08-16: a timeout or a missing reply does not prove the first seat
stopped, a replacement beside a live original makes two writers, and a
fresh report path keeps a late return from overwriting its successor.
(Basis: judgment, accepted by the maintainer.) The skill text rewrite
reduced it to one line on 2026-11-02, the ambiguous-liveness BLOCKED
entry in the quorum block going (`docs/decisions/shared-tree.md`).

The goal check, the outside-the-frame lens and the swap were tied to
round 1 by its number, so one recorded degraded could drop all three for
the campaign, as a closing review found on 2026-11-03. A degraded round
never counts toward convergence, so a next round always follows and can
run them; only what no returned seat ran moves, since a returned seat's
goal check or lens was read. A further degraded round hands it on the
same way. (Basis: judgment, an agent's proposal accepted by the
maintainer; judgment, accepted by the maintainer, who left the call to
the agent, for the further round.)

### Stop rule and cap

Finding counts do not decay: across 89 campaigns of the git-history study
with three or more parseable rounds, first rounds averaged 4.91 findings
and last rounds 5.18. Convergence is information exhaustion, never
validation. (Basis: measured; judgment, accepted by the maintainer,
2026-08-05.)

The share of findings introduced by earlier fix waves left the stop rule
on 2026-08-17, with the per-merge attribution that computed it, and the
structural conjunct then carried the rule: in the spec campaign for
crucible's Codex support, the zero-BLOCKER half held from round 2 while
structural findings ran on to round 4. The cap fell from 6 to 4,
calibrated on that feature's spec and plan campaigns, both of which ran
five rounds; the one round on record past the trigger, the plan
campaign's fifth, returned no BLOCKER, one MAJOR and five MINORs, a cost
the terminal pass's full-scope re-read mitigates. (Basis: measured, on
thin data; judgment, accepted by the maintainer.)

A recount of the campaign records (2026-10-12) supported neither raising
nor lowering the cap, nor changing the trigger: no fresh-panel round past
a valid trigger is on record, so stopping later is as untested as
stopping earlier. At least 7 of 75 stop calls were overturned, reopened
or flagged `CONCLUSION-CHANGING`, the structural half the contested one,
so from 2026-10-13 a BLOCKER-free round's readout stated its structural
basis for the operator. (Basis: measured; judgment, accepted by the
maintainer.)

Under that trigger, a round spent repairing the drift of the last
round's fixes kept the campaign going: on one project, 60–90% of the
findings of rounds 2 and later had been introduced by the previous
round's fix waves. The maintainer judged that reasoning about code is
easier than about a planned design, and proposed the criterion "do we
reasonably expect major mechanisms to be overturned further down the
line?", additions and smaller corrections not counting (2026-10-28).
(Basis: measured, for the drift share; the maintainer's preference, for
the criterion, approved as a hypothesis with no demonstrated accuracy.)
The hypothesis-specs effort applied it to its own campaigns before it
was written into the skills, stopping three times, after one, one and
two panel rounds; nothing found later overturned a major mechanism, and
the post-stop MAJORs that could be traced were drift from recent fixes
(`docs/decisions/routes.md` gives the figures and their limits). On
2026-10-29 the question became the trigger, replacing severity and the
structural judgment rather than joining them, and the cap stayed as the
termination guarantee, stated as a bound on rounds, not on spend. The
alternatives offered were the controller's judgment alone, with no
forecasts, and both tests together. (Basis: measured, for the stops;
judgment, accepted by the maintainer, for the rule's form.)

The seats' forecasts and the re-shape rule answer one weakness of the
probe: in each of those stops the controller made the call and wrote the
readout justifying it. A forecast line from every seat gives the stop a
record the controller did not write, and the terminal pass checks the
stated basis against it (`docs/decisions/terminal-pass.md`). In the
campaign that wrote these rules, piloting the forecast lines, its
terminal pass flagged `CONCLUSION-CHANGING` a round-2 stop resting on
the controller's reading of one seat's forecast, and the operator ran a
third round. (Basis: judgment, accepted by the
maintainer; a single incident, 2026-10-29.) The two reads of real runs
saw campaigns reach the cap in one of 23 and two of 13, and on
2026-12-03 the maintainer ruled that the cap stays at four rounds, the
reads recording what controllers chose rather than what serves. (Basis:
measured, for the counts; judgment, accepted by the maintainer, for
keeping it.) Rounds past a stop were run and scored later (below).

Whether a multi-round campaign is net-positive was read from the
transcripts on disk on 2026-11-06: 48 sessions and 2,476 seats, 6 of the
sessions crucible's own and 42 one other project's, and 65 features with
a spec campaign, 19 of them crucible's own. It is not shown net-positive,
and this design cannot show it either way. The severities are what seats
staked, never adjudicated, and all of that project's feature work on
crucible predates the overturn question (its last such session ended
2026-10-23), so the stop trigger's accuracy on real code stays untested.

Over rounds 1 to 4, that project's MAJORs per seat were 2.14, 1.44, 1.18
and 1.38, and crucible's own stayed flat at 2.10, 2.15, 2.10 and 2.50.
Across 44 features with a branch review, the first full-scope pass raised
a mean of 0.57 BLOCKER or MAJOR after 1 or 2 panel rounds (23 features)
and 0.19 after 3 or more (21); the bootstrap 95% interval of the
difference runs from −0.07 to 0.95. Crucible's own runs carry almost all
of the gap, 1.00 against 0.14; on the other project it was 0.29 against
0.21. Median campaign cost in seats, in input-equivalent tokens at the weights of
`docs/decisions/routes.md`, was 2.6, 4.2, 8.6, 9.8 and 15.2 million for 1
to 5 panel rounds (5 being one feature), while a fix wave after the first pass cost 1.04
million in seats at the median and 2.00 at the mean, the controller's
share on top of both. So in branch-review cost alone, rounds 3 and up, at about 5
to 6 million more, do not repay about 0.4 fewer serious findings, nor the
interval's top of 0.95 at a mean wave. That is not a counterfactual:
rounds were not assigned, and
longer campaigns ran on bigger specs drawing more first-round findings
(median 23k to 52k characters, BLOCKERs and MAJORs per seat 1.37, 1.34,
1.48, 2.75 and 5.40 by eventual rounds, the top of each one feature), though
under the earlier trigger those same severities also kept campaigns going.
Nor does wave cost price what a catch
before code is worth.

As a proxy for an overturn after code, git shows which features committed
to their spec with an author date after their first implementer started,
author date since a rebase resets the committer's. Of 60 features, 42
could be located: 10 had such commits, and at least 7 of those touched
Decisions or Intent, at every round count from 1 to 4 and with no trend.
Those are added lines, each hunk filed where it starts, so deletions barely
count and the 15 lines in Decisions, the most seen, is no ceiling; one
feature's single 884-line commit falls wholly under the preamble, unread.
This sees only changes written back into the spec and cannot tell a
rewording from an overturn without reading the edit. Deferral markers showed no association with later rounds' yield
(1.41, 1.23 and 1.39 BLOCKERs and MAJORs per seat with none, 1 to 3 and 4
or more markers), and fix altitude could not be measured by script. Told
this, the maintainer accepted an agent's recommendation to change neither
the rule nor the cap, to drop the question of drift reducers and to add no
outcome record. (Basis: measured, on staked counts and with
selection; judgment, accepted by the maintainer.)

The re-audit (§ Panels and lenses) read the first campaigns on real code
under the question: 23, of which 20 stopped on it, 2 ended with the
operator withdrawing or redirecting the work, and one was reopened and
closed at the cap. The terminal pass flagged the stop basis
`CONCLUSION-CHANGING` in 4 of the 21 stops it read, each where the stop
round's wave had added, removed or re-shaped a major mechanism; in 3 of
the 4 every seat of the stop round had forecast no overturn, and in the
fourth the controller had stopped against both seats' forecasts. Whether
any stop was overturned after code was read later (below). Among campaigns
reaching each round, round 1 merged about 3.7 MAJORs per campaign, round 2
about 2.2 and round 3 about 1.4. (Basis: measured.)

The read of 2026-11-30 (its scope and limits in
`docs/decisions/fix-verification-and-merge.md` § Blind verification)
followed 13 spec-stage campaigns: 8 stopped on the question, 2 closed at
the cap after the terminal pass showed their round-3 stop resting on a
wrong judgment, each fourth round finding one MAJOR, and the operator
superseded or redirected 3. They ran one round in 1, two in 4, three in
6 and four in 2, against 8, 10, 4 and 1 of the re-audit's 23. The pass
flagged the stop basis `CONCLUSION-CHANGING` in 3 of the 10 stops it
read, against 4 of 21; in all three every seat of the stop round had
forecast no overturn, and what was wrong was the controller's judgment
that the stop round's wave, or the rulings applied after it, re-shaped
nothing. No stop was called against a seat's forecast of an overturn. No
overturn after code was found in the task reviews or in the amendments
its records listed as made during execution, all ruled contained by the
controller;
the branch reviews were read later (below). Merged MAJORs, premise findings
counted among them, came to about 6.2 per campaign in round 1, 3.2 in
round 2, 1.6 in round 3 and 1.0 in round 4, among the rounds merged. A
seat on another host sat in round 1 of all 13, beside 2 to 5
seats on this host. Answering a controller's process notes, the
operator wrote: "yep, I believe normally the process converges in two
rounds". (Basis: measured.)

A read on 2026-12-03, one reader for each of those two reads, took up
what both left open: every change or serious finding after the close of
the 31 of their campaigns that went to code, from spec commits, ledger
amendments and rulings, implementer and task reviews, branch reviews and
their waves, and the operator's later messages, classified under the
overturn question's definition. After code began one overturned a major
mechanism, borderline: a decision the campaign had carried open to the
operator, settled by a run's evidence. Two stayed undetermined: a rule
left to the first real run, and an umbrella's phrase a child's spec
narrowed, an overturn only on one reading of the phrase, in an umbrella
that lets its children flip its decisions. Between the close and the
first code three overturned one: two settled questions the campaign had
carried open to the operator, and the terminal pass found the third from
the spec, closed by a scoped amendment. So three of the four overturns
resolved a decision the close had left open, all three in the first
read's runs, before the controller waited for such answers ahead of the
terminal pass (below); the seats' forecasts judge the spec as written, and
do not price an open ask. Of the rest, 112 added to or corrected the
design, leaving a mechanism's shape standing, and 51 were defects in the
code alone; in the second read's branch reviews the one MAJOR aimed at
the design corrected a rule's stated reason, the rule standing. In the
readers' judgment a further panel round was unlikely to catch the
after-code overturn, which a run settled; of the undetermined cases, one
was left to a run, and a fresh look in a child's campaign raised the
umbrella case, which a further umbrella round could plausibly, but not
likely, have caught. A further round plausibly would have caught several of the 10 corrections marked borderline, most by
checking a claim against the code, and four of the first read's six
re-patched a rule after the close
(`docs/decisions/fix-verification-and-merge.md` § Repeat hits). So
on that project no stop the rule accepted is shown overturned after code
by a defect its panels could have seen; whether stopping later pays was
tested later (below). The first
read took task and branch findings as the controller relayed them, so a
finding it never relayed that changed no file is missed; the second took
the rulings of seven partly rebuilt ledgers from the transcripts. (Basis:
measured, one reader per read, each class a reader's judgment.)

Three rounds past a stop, run at the operator's request (read on
2026-12-10), had merged 3, 1 and 4 major findings, never scored against
the code. The test the maintainer chose on 2026-12-03 scored such rounds:
on 20 features of one code project,
2026-12-11 to 2026-12-31, one more fresh panel read the spec after the
campaign had closed, its reports to stay unread until the branch review
ended, and a fresh agent then scored each finding against the finished
branch and its trail. The campaigns had stopped after one round in 2, two
in 12 and three in 6. Two panels were a seat short. In 2 of the 20 the
controller saw one report each early, and in one of them used one finding
of it; a further run was ended unscored after two of its reports had
reached the controller. Of 224 findings, 73 of them staked MAJOR or
higher, 118 still stood in the branch, 90 had been dealt with on the way,
11 had been built right with nobody noticing and 5 did not hold or had
been overtaken by a later change. The scorers
graded 9 of the 118 MAJOR, in 8 of the 20 features, and the rest MINOR.
None of the 9 was dismissed when its feature's controller checked it: 8
were fixed, in 7 fix waves, 4 of them past the cap of three, and the
operator accepted one as it was. The plan, the build and the branch review
had left all 9 standing, at least two of them after a seat or the plan had
named the matter. Of the 90, about 24 had cost something after the plan
phase, rework, a share of a fix wave or an ask, by one reader's
classification; a recount by another landed between 22 and 29.

At 1.5 to 3 million input-equivalent tokens a round, an estimate from
recorded round costs and not measured on these, the 20 rounds cost 30 to
60 million, some 3 to 7 million per confirmed MAJOR. The 7 waves alone
come to 7 to 14 million at the wave costs above; the passes and further
waves they led to, the late cost of the 24 and the controller's share were
not priced. So a further round finds real defects, and is not shown to
repay itself in review cost; what a MAJOR that lands costs is not priced
either. There was no comparison arm: in 3 of the features the passes that
followed the late waves raised MAJORs unrelated to the panel's, so another
fresh reading elsewhere may find as much, while in 3, two of them the
same, they raised ones that followed from the panel's findings or their
fixes. On this the stop
rule stays. The cap stays too, but not by this test: none of the 20 had
stopped at it. (Basis: measured, one scorer per feature, the scorers'
grades taken as given; judgment, an agent's proposal accepted by the
maintainer, 2026-12-31, for changing nothing.)

In one of the 20, stopped after a single round, a seat of the extra panel
forecast an overturn, and the branch review then re-shaped that mechanism
twice. The flaw came in after that round, with a ruling applied at the
terminal pass and an amendment made after the close, neither read by a
numbered round; so the case speaks to changes made after the last round
more than to the judgment to stop. (Basis: a single incident.)

The hypothesis-specs umbrella asked that a seat be able to say the spec,
or the goal behind it, is wrong without costing a fix wave, so a premise
finding reaches the operator as a decision ask rather than as an open
BLOCKER or MAJOR that a gate would wait on. The readouts carry it until
it is ruled, and each close passes it to the next phase's record: an
agent's proposal, which the maintainer accepted. (Basis: judgment,
accepted by the maintainer, 2026-10-29.)

A sentence written when the stop keyed on open BLOCKERs exempted a
pending premise ask from the stop judgment altogether, so a campaign
could stop while an ask whose upholding would re-shape a mechanism
waited on the operator (the audit, `docs/decisions/evidence-and-findings.md`).
From 2026-10-30 such an ask held the stop: the campaign paused at the
round's close until the operator ruled. On 2026-11-02 the hold went,
among the campaign mechanisms the skill text rewrite retired: a pending
ask's failure is loud, since it still reaches the operator and a ruling
that upholds it after the stop still reaches the artifact, by the path
any ruling's change takes (`skills/redteaming/references/round-readout.md`).
The label and its
routes stayed, since without the label each place a doubt arises would
need a rule of its own, as that feature's campaign found. (Basis:
measured, for the finding; judgment, an agent's proposal accepted by the
maintainer, for the hold and for its retirement; judgment, accepted by
the maintainer, for keeping the label, a call the maintainer left to the
agent.)

Since 2026-11-20 the controller waits before dispatching the terminal
pass for an answer to each decision ask the readouts carry whose answer
it judges could change the artifact, an earlier round's included; an
answer that defers the decision ends the wait for that ask, which stays
open. A pass that runs before the answer reads text about to change.
Three campaigns are known to have met a ruling after their last numbered
round, two on one code project and one on crucible's own, a lower
bound, and each controller found its own way into the artifact
(`docs/crucible/2026-11-20-controller-process-gaps/folded.md`;
`docs/decisions/fix-verification-and-merge.md`). The wait adds back a
pause of the kind retired on 2026-11-02, which the maintainer was told
before accepting it again: that hold could last as long as the
maintainer took over the premise of the work, while this one holds one
dispatch, for an ordinary ask, and any answer ends it. A premise ask
still holds nothing, and neither does a carried question. (Basis:
measured, for the cases; judgment, the controller's proposal accepted
by the maintainer, who chose it over never waiting; the controller's
calls in the spec campaign, told to the maintainer in a round readout,
for its reach to an earlier round's asks and the end on a deferring
answer.)

In the read of 2026-11-30 (above), 6 of the 10 campaigns that reached a
terminal pass waited, 31 hours in all: four waits ran 3 to 10 hours with
the operator absent, two of them across a session's exit, and the
shortest under five
minutes, the operator present. The answers were three delegations, two
acceptances of the recommendation and one choice, and two of the six
changed nothing in the artifact. The other four campaigns held no ask
and dispatched within seconds; six times the pass went out 5 to 10
seconds before the readout it follows was delivered, no ask pending. No
figure from before the wait exists. (Basis: measured.)

On 2026-12-02 the maintainer kept the wait, closing the question that read
reopened. The case for keeping it: four of the six answers changed the
artifact, so four passes would otherwise have read text about to change,
and before the wait three campaigns each found their own way to bring a
late ruling in. The case against: the 31 hours fell mostly while the
operator was away, who came back to the work stopped short of the plan,
and five of the six answers took the controller's recommendation or left
the call to it. The alternative put was dispatching the pass at once, a
later answer reaching the artifact by the path any ruling after a close
takes. (Basis: measured, for the figures; judgment, the controller's
proposal, accepted by the maintainer.)

The arrangements spec, as approved at its digest gate, made the stop a
downshift for the operator to confirm, never the controller's alone;
that feature's round-0 fixes made the stop the controller's judgment,
and the change was never put to the maintainer. The audit found it, and
the maintainer then confirmed the stop as the controller's call
("Agreed with the recommendations"); only this record changed. An
agent's proposal, which the maintainer accepted. (Basis: judgment,
accepted by the maintainer.)

### Focused checks

A round-0 pre-pass once started a package-wide suite run of over 30
minutes beside other sessions' suites, on a tree that changed only
documentation. The implementer stays the exception: it is the seat whose
reported test output reviewers take as given
(`docs/decisions/evidence-and-findings.md`). (Basis: a single incident,
2026-10-09.)

Since 2026-11-19 the implementer's full suite, and the very-small lane's
gates, narrow for a change touching only documents to the tests and checks
that read them. Running the full suite after documentation-only commits
generalized a rule written for code; in a read of sixteen sessions of one
code project on crucible 0.33.x, reader seats noted full-suite runs of
about nine minutes, a cost the read did not total. Finish's run on the
commit that lands is unchanged, so the landing still gets the whole suite.
(Basis: judgment, the controller's proposal, approved by the maintainer
with the design, who had agreed that full-suite runs after
documentation-only commits were an improper generalization; its condition
and its reach to the lane's controller the controller's, in the spec
campaign.)

### Operating stance

In one session's retrospective (2026-08-16), the controller's readouts
prosecuted its own error rate while its subagents' reports did not, and
the errors it disclosed leaned in the flattering direction, which shame
rewards. The stance makes a caught error the loop working, so disclosure
stays cheap; the clause on disclosure keeps it from being read as a
licence to soften records.
On 2026-10-13 the block lost four
sentences on the recommendation of the controller, its reader, keeping
that paragraph unchanged; on 2026-10-28 the paragraph lost its
[LOAD-BEARING] mark, its wording kept, when marks became a spec
convention (`docs/decisions/the-spec.md`); on 2026-11-02 the block lost
its sentence pointing to the directional-bias statement, which folded
into the bias line; on 2026-11-03 it became one sentence, the disclosure
paragraph a clause of it. (Basis: a single incident, for
the motive; judgment, accepted by the maintainer, for the stance and the
trim.)

The terminal pass reports a breach of the stance through the corrections
it still reports, a decision misattributed or recorded at the wrong
firmness among them, and through its line on a record materially
misleading as a whole. From 2026-11-19 it expects the lean toward the
controller's recommendation and no longer reports it as a pattern: in a
read of sixteen sessions of one code project, reporting every mismatch
with a line naming the corrections' shared direction had not reduced the
lean, and a recount found corrections visibly changing what happened next
in 5 of 21 campaigns, each carrying a flagged one
(`docs/decisions/terminal-pass.md`, which gives both reads' limits). (Basis:
measured, for the figures; the maintainer's proposal, for reporting
only what would change a conclusion and expecting the lean; the
controller's, accepted by the maintainer, for keeping the misattributed
decision; the controller's calls in the spec campaign, told to the
maintainer in its round readouts, for the question kind and the line.)

## Rejected

- **Offering a seat on another host at the campaign gate**: it adds
  detection, and a question for people who never asked (§ Why).
- **Finding counts as a stop signal**: they stay flat deep into long
  campaigns (§ Why).
- **Dispatching the terminal pass without waiting for the open asks**,
  a late ruling always applied after it: offered beside the wait and
  declined, and declined again on 2026-12-02 after the wait's first
  measured use (§ Why).
- **Severity and the structural judgment as the stop trigger**, alone
  or beside the overturn question: a round repairing its predecessor's
  drift kept the campaign going (§ Why).
- **The stop as a downshift the operator confirms**: the form the
  arrangements spec was approved with, replaced in its round 0 and the
  replacement confirmed by the maintainer afterwards (§ Why).
- **A verifier for round 0's fixes**: the next dispatch is a full-scope
  panel (§ Why).
- **Dropping round 0 for round 1's panel to meet its findings**: the
  panel would meet nearly all of them, several seats each, the load at
  the merge the pass exists to take off it (§ Why).
- **A round-1 seat in place of round 0 where there is no code
  baseline**: two rules where one serves (§ Why).
- **A mechanical growth gate**, a token counter or a hard cap on
  growth: the re-seat stays the controller's judgment on growth
  (§ Why).
- **A package-wide suite run from a campaign seat** (§ Why).
- **An outcome record for stopped campaigns**, a line at each finish on
  whether a mechanism was overturned after code: git's author dates find
  some candidates on demand, missing what was never written back into the
  spec, a limit the maintainer accepted rather than add a step to every
  feature (§ Why).

## Changes

- 2026-12-31: the test of a round past a stop is recorded: on 20 features it found 9 confirmed MAJORs that the plan, the build and the branch review had left standing, and is not shown to repay itself in review cost. No position changes.
- 2026-12-07: the seat on another host is told in its dispatch the time limit at which it is stopped, a clause the branch review's extra seats brought into the one dispatch entry both phases share; because a seat not told reads at its own pace and is cut off with no report (`docs/decisions/branch-review.md` § Why, Extra seats in a full-scope pass). The 30-minute figure stays the unruled judgment of § Why.
- 2026-12-03: the round-1 panel calibration and the cap of four rounds stay as they are by the maintainer's ruling, advisory and one project's, since the reads of real runs record what controllers chose, never what serves, and controlled runs to re-derive them cost too much; the cap's one approved test stays in the early-stop backlog item.
- 2026-12-03: what round 0 buys is recorded, from a read of all 36 spec round-0 pre-passes in both re-audits and a replay of round 1 without it: panels would meet nearly every round-0 MAJOR, so the pass saves duplicate work at the merge, and whether that load crowds out design findings is left untested; dropping round 0 joins Rejected. No position changes; the backlog item that held these figures is closed.
- 2026-12-03: whether any stop of the two reads on real code was overturned after code is recorded: of 31 campaigns that went to code, one borderline overturn after code began, a carried decision a run settled, two undetermined, and three overturns between the close and the code, three of the four resolving a decision the close had left open, and a further round judged unlikely to have caught the after-code overturn. No position changes.
- 2026-12-02: the seat on another host follows the read-only rule and status check every seat does, its sandbox and approvals left to the operator's Codex config, no longer a forced read-only sandbox; because that sandbox did not hold under a config with the automatic approvals reviewer, and was stricter than the rule, refusing the scratch probes other seats run.
- 2026-12-02: the terminal pass's wait stays, the question the read of 2026-11-30 reopened closed by the maintainer's ruling; because four of the six answers it waited for changed the artifact, so four passes would otherwise have read text about to change.
- 2026-12-01: the outcomes of the read of 2026-11-30 are recorded: 13 campaigns on real code, their rounds and seats, the terminal pass flagging 3 of 10 stop bases, each a controller's judgment that the stop round re-shaped nothing where every seat forecast no overturn, and no overturn after code found; and the terminal pass's wait, held in 6 of 10 campaigns for 31 hours, two of its answers changing nothing. No position changes.
- 2026-11-23: the first campaigns on real code under the overturn question are recorded, the terminal pass flagging 4 of 21 stop bases and whether any stop was overturned after code undetermined, with the round-1 yield of the outside-the-frame lens and of a seat on another host; the operating stance's figure is the recount's (`docs/decisions/terminal-pass.md`). No position changes.
- 2026-11-20: before dispatching the terminal pass the controller waits for an answer, a deferral included, to each decision ask whose answer it judges could change the artifact, a premise ask aside, and a premise ruling's change takes the path any ruling's takes (`skills/redteaming/references/round-readout.md`); because a pass run before the answer reads text about to change, and three controllers met a ruling after the last numbered round with no stated path (`docs/decisions/fix-verification-and-merge.md`).
- 2026-11-19: the terminal pass reports a breach of the operating stance through the kinds of correction it still reports and its line on a record materially misleading as a whole, no longer through the bias line, since in a read of sixteen sessions of one code project reporting every mismatch had not reduced the lean toward the controller's recommendation and, of about 24 readouts reporting corrections, two visibly changed what happened next (`docs/decisions/terminal-pass.md`).
- 2026-11-19: an implementer whose change touches only documents, files the product neither runs nor loads, runs the tests and checks that read them in place of the full suite and says so, and the controller runs the very-small lane's gates the same way; because full-suite runs after documentation-only commits, about nine minutes each in a read of sixteen sessions of one code project, generalized a rule written for code; Finish's run before the landing is unchanged.
- 2026-11-06: the rule and the cap stay after a read of the transcripts on disk that did not show multi-round campaigns net-positive and cannot show the opposite; only what would settle the cap stays open; an outcome record is rejected; the seat on another host gains a count with stage held fixed.
- 2026-11-04: a round 1 recorded degraded hands on what no returned seat ran, the goal check, the outside-the-frame lens or the swap, to the next round, a degraded one handing it on the same way, since all three were tied to round 1 by its number.
- 2026-11-04: the measured run's effort is stated, since its miss would otherwise read as one at the recommended level.
- 2026-11-04: the 30 minutes' basis says the maintainer has not ruled on the figure, since the plain label reads as the maintainer's acceptance.
- 2026-11-04: the round readout names a lost seat on another host, a run counts as lost after 30 minutes, and the record keeps what the one measured run showed, which would otherwise leave with its workspace.
- 2026-11-04: the quorum rule excepts a seat on another host and required lenses stay on this host's seats, so losing it costs the round nothing; the yield gains that lane's own run.
- 2026-11-04: a seat on another host, opt-in and written down, settling the single-family revisit: the maintainer's ruling on a thin recorded yield, and the risk stays accepted for a panel with none.
- 2026-11-03: the operating stance is recorded as the one sentence the compaction made it, its disclosure paragraph now a clause.
- 2026-11-03: the over-subtraction guard reaches the right-sizing seat as lens text from `skills/redteaming/references/panels.md`, and the seat card's `right-sizing` selector goes; because every redteam seat's agent carried the guard for the one seat that takes it (`docs/decisions/instruments.md`).
- 2026-11-03: the premise-finding route is cited at `skills/redteaming/references/premise-asks.md`, where flip-paths' § Premise findings moved, so a controller handling a premise finding no longer loads the flip paths (`docs/decisions/authoring-crucible.md`).
- 2026-11-03: a premise ask open at the campaign's close is seeded into the ledger at SDD's Setup, the ledger's only seeding writer, not at the plan phase's or the folded campaign's close (`docs/decisions/records-and-workspace.md`).
- 2026-11-03: the overturn question's reading for an umbrella's campaign is cited at its own section, split from § The arrangement questions so the seats that never review an umbrella's campaign stop receiving it.
- 2026-11-03: the arrangement questions' citation follows their move from the shared seat reference to `skills/subagent-driven-development/references/review-terms.md`, a reference of their own, so a controller that applies them no longer loads the seat rules.
- 2026-11-02: the shared seat reference's citations follow its rename
  to `seat-rules.md`.
- 2026-11-02: the top-up gate is the one-line replacement rule: the
  host's confirmation that the lost seat has stopped, an unconfirmable
  seat a stop-and-ask; the ambiguous-liveness BLOCKED entry in the
  quorum block removed, because the skill text rewrite reduced seat
  replacement to its line (`docs/decisions/shared-tree.md`).
- 2026-11-02: the right-sizing re-seat is the controller's judgment on
  how far the artifact has grown, and the round record's trace loses its
  line for the wave's line counts; because the skill text rewrite
  retired the counts among the campaign mechanisms its audit found
  catching little or never running
  (`docs/decisions/fix-verification-and-merge.md`).
- 2026-11-02: round 0 runs on every spec campaign, with no code
  baseline checking the artifact's claims against its inputs and
  liveness, and its prompt stakes each finding's severity; the seat
  `worksheet` selector's `ordered-first` value and its round-1 hunt are
  removed, `pre-pass` kept; the folded lane's stated reason for round 0
  (a code baseline) goes; because one rule replaces two and the skill
  text rewrite's audit counted round 0 among the reads that catch real
  defects, and round 0 stakes severities because severity now decides
  whether a fix list takes a finding.
- 2026-11-02: a premise ask open at the campaign's close is carried in
  the close readout alone, the design digest and its `## Open judgments`
  being retired, and the round readout drops its digest-update item
  (`docs/decisions/operator-steering.md`).
- 2026-11-02: the operating stance drops its sentence pointing to the
  terminal pass's directional-bias statement, which became the report's
  one bias line (`docs/decisions/terminal-pass.md`); the heading stays,
  since another skill cites it.
- 2026-11-02: round 0's and the stop round's fix lists take only what
  any fix list takes, BLOCKER, MAJOR and binding-text MINOR findings,
  the stop round's no longer every open finding of any severity; the
  other MINORs take `deferred-minor` or an earlier disposition; because
  the skill text rewrite's audit found fix waves the main source of
  process-introduced defects
  (`docs/decisions/fix-verification-and-merge.md`).
- 2026-11-02: the operating stance no longer budgets the conservation
  check, retired with `conserve.py` because the skill text rewrite's
  audit found about one trivial catch in about 73 runs
  (`docs/decisions/fix-verification-and-merge.md`).
- 2026-11-02: the hold a pending premise ask put on the stop is
  retired, the `premise` label and its routes kept; the lens roster
  adds `outside-the-frame`, one seat of a spec campaign's round 1 only,
  beside general in a one-seat round 1; because the skill text rewrite
  retired the holds, whose failure is loud, and added the round-1 lens.
- 2026-10-30: the stop trigger asks whether an overturn is still
  reasonably expected, the maintainer's words; a pending premise ask
  whose upholding would re-shape a major mechanism holds the stop until
  ruled, replacing the exemption of premise asks from the stop
  judgment; the stop as the controller's call, made in the arrangements
  campaign's round 0 without an ask, recorded as confirmed by the
  maintainer; after an audit of the hypothesis-specs umbrella.
- 2026-10-29: the stop trigger is the overturn question, replacing
  "zero BLOCKERs and no structural finding": every spec-campaign seat
  forecasts it, every numbered round's readout answers the forecasts,
  a round whose wave re-shapes a major mechanism is never the stop
  round, at least one panel round runs, and the stop round's open
  findings of any severity take its fix wave; the cap of 4 stays, a
  bound on rounds, not spend, and a cap round whose wave re-shapes a
  major mechanism takes the cap ask; the late-round panel calibration
  reads a re-shaping wave's result; after the maintainer's proposed criterion
  and this effort's own stops under it.
- 2026-10-29: a premise finding is a decision ask, outside the stop
  rule's count and the cap asks, carried across the campaign's close
  until ruled, so a seat can say the spec or its goal is wrong without
  costing a fix wave.
- 2026-10-28: the operating stance's paragraph on disclosure lost its
  [LOAD-BEARING] mark, its wording kept: marks are a spec convention.
- 2026-10-13: panels sized by the artifact's maturity and size, every
  seat full-scope with its lens only ordering the search, and lenses
  rotating, mixing per artifact and added with a one-line description.
- 2026-10-13: right-sizing judged by its scope cuts, guarded against
  over-subtraction, and re-seated by a soft judgment on git's line counts
  held in the round record's trace.
- 2026-10-13: the stop trigger and the cap of 4 kept after a recount; a
  BLOCKER-free round's readout states whether it drove structural change.
- 2026-10-13: the operating stance trimmed to the error-rate premise, the
  flat register, the [LOAD-BEARING] paragraph and the pointer to the
  directional-bias statement.
- 2026-10-09: campaign seats run focused checks, never a package-wide
  suite.
- 2026-09-30: round 0: a controller-composed pre-pass checking claims and
  liveness before any panel.
- 2026-08-16: quorum: a lost seat is topped up only on the host's
  confirmation that it is terminal, absent or interrupted, or the round
  is recorded degraded and spends no round of the cap.
- 2026-08-06: the general lens: an unscoped seat on every multi-seat
  round, and a one-seat round general by default.
- 2026-08-06: redteaming reviews specs and plans only, never project-wide
  audits.
