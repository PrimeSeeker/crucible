# Fix verification and merge

## Decision

**Merge from the indexes.** Every seat report carries `## Index`, one
line per finding: id, severity, a one-sentence claim, an evidence
pointer. The controller merges from the indexes and opens a finding's
body only to author its fix, to rule on a contested finding or a
collision between seats, or where the line is not enough; a seat on
another host's findings are each opened and checked against the files
(`docs/decisions/spec-campaign.md`); questions are read in full. Every raw seat finding is merged into an entry or closed
as a duplicate of one, and each merged entry names the per-seat finding
ids it absorbs in an `origins:` element, which the terminal pass reads
to find the findings behind each decision ask
(`skills/redteaming/references/round-record.md` § Round record format).
Every seat question takes a disposition. Nothing mechanical checks the
merge.

**Dispositions and rulings.** Each merged entry takes one disposition:
applied, partly-applied, parked, rejected, deferred-to-implementation or
deferred-minor. Every partly-applied, parked or rejected entry carries a
ruling, a partly-applied one naming the part not acted on; nothing is
silently discarded. When the controller opens a finding's body to author
its fix, it checks each sub-point against the fix item, for a BLOCKER or
MAJOR the body of every origin. An entry whose fix reverses an earlier
round's applied fix names that round and entry.

**The controller applies the fixes.** It writes the fix list into the
round record and applies it to the spec or plan itself; no agent applies
a fix wave (`crucible:redteaming § Fix application and blind
verification`).

**Small fix lists.** Every fix list (round 0's, a numbered round's, the
plan phase's, the spec terminal pass's follow-up wave's) and a
plan-phase repair take, of the findings, BLOCKER and MAJOR ones,
MINORs against binding text, those whose fix changes the artifact's own
binding content (in a spec what
`skills/subagent-driven-development/references/review-terms.md` § What binds in a spec states binds, in a plan its
inter-task contracts and a task's Contract and Acceptance), and MINORs
whose fix corrects or deletes a statement of fact their evidence shows
false, wherever it sits; a
child's fix list changes no umbrella content but what
`skills/brainstorming/references/umbrella-children.md` § Edits lets ride
its branch (`docs/decisions/umbrellas.md`). Deferral markers,
adopted improvements, operator rulings and contained amendments ride it
as before. Any other MINOR the controller accepts lands in Interfaces &
boundaries where it names missing non-local mechanism, else takes
deferred-to-implementation where its resolution needs local mechanism,
else parked where it is a design judgment for the operator, else
deferred-minor: it is not fixed in the artifact, and SDD's Setup
seeds it into the ledger under `## Deferred minors` with source
`Spec` or `Plan`, for the branch reviewer's triage against the code
(`docs/decisions/branch-review.md`); an umbrella's campaign sends it to
its landing's open-items step. A repeat of one closes as its duplicate.
A MINOR the controller finds wrong or outside the finding scope stays
rejected (`crucible:redteaming § Merge and finding hygiene`).

**Repeat hits.** A finding that hits a passage an earlier round of the
campaign already fixed takes a rewrite or removal of the passage, not
another clause, adding no capability beyond what the finding requires
(`skills/redteaming/references/fix-application.md`). A scoped amendment to
a passage that an earlier amendment or a round's fix list changed is
written the same way (`skills/redteaming/references/flip-paths.md`).

**Blind verification after every wave.** After every apply but round 0's, MINOR-only
waves included, the blind verifier receives the fix list and the diff,
either as a file where too long to paste, and a pointer to the project's
rules for every seat, never the rationale, the seat reports, the readout or the artifact's
binding content. It verdicts every item landed, not landed or partly
landed, traces every diff hunk to an item, and checks the wave's new
claims about code: TRUE or FALSE with evidence, running each claim's
check against the tracked files it names, or not checked with the
reason. The controller checks each claim reported not checked and
records the outcome. The verifier runs on the bounded role
(`skills/redteaming/verifier-prompt.md`;
`docs/decisions/model-roles-and-effort.md`). In both phases an item not
landed or partly landed, and a delta claim found FALSE, takes one scoped
repair edit and a re-check of it alone by whoever gave the failing
verdict, the verifier or the controller. Text still failing is a decision
ask where a decision, constraint or acceptance criterion rests on it or
cutting it would leave its finding unanswered; otherwise the controller
deletes it, or cuts it to what the evidence shows, and records why nothing
rests on it. Where that re-check is the second read, which no full read
follows, what it leaves open goes as the close says
(`crucible:redteaming` § Stop rule and terminal pass). A FALSE claim a
decision rests on is an ask without a repair. The
verifier's re-check is a fresh seat given the repairs alone, writing
`verifier-recheck.md`. A hunk the verifier traces
to no item is reverted by the same repair or, where an item needs it,
named under that item. The round record's verifier block records each
repair and each such hunk, the spec terminal pass's follow-up wave
keeping one in the terminal-pass record
(`skills/redteaming/references/fix-application.md`;
`skills/redteaming/references/round-record.md`).

**A ruling after the last round.** In a spec campaign, rulings in hand
once the last numbered round's fix list has frozen, that round has
closed and the wait before the terminal pass has ended ride one more
fix list of that round, its rulings list, applied and blind-verified as
that round's own fix wave, its verifier writing `verifier-rulings.md`
and a re-check `verifier-rulings-recheck.md`. A later ruling that no
numbered round's fix list can then take waits for the campaign's close,
whose readout names it, and is made before the handoff as a change after
the close. In the plan phase, any ruling arriving after its round closed
takes that path to the phase's close, the phase keeping its one fix wave
and no wait
(`skills/redteaming/references/round-readout.md`).

**Readout coverage and the trace.** The delivered readout names every
rejected, parked or partly-applied BLOCKER or MAJOR with its ruling, in
words; the controller checks that coverage against the merged list
before recording the readout, and nothing checks it afterwards. Beyond its
quoted questions and verdict lines, the delivered readout carries no merged-list,
seat-finding or question id. A readout carrying a decision ask quotes,
before its asks, the first line of each of the round's reporting seats' verdicts,
a phase's close quoting none (§ Readouts and the trace).
Ids go in the record-only trace after it: in a numbered round record
and the plan record, each decision ask's merged-list ids, which the
terminal pass reads (`skills/redteaming/references/round-record.md` § Round
record format, field 8). The operator receives the recorded readout word
for word, less its trace, after compaction too, and a close only once a
second read's corrections are recorded in it
(`crucible:redteaming § Round readout`, § Inputs and state, § Stop rule and terminal pass).

## Why

### Merging from indexes

In a 2026-09-27 audit of crucible's token costs, the feature workspace's
records were 23% of the characters the controller read. An index line
lets the controller rule on most findings without opening their bodies
(2026-09-28). Nothing has held an index to its findings since the
conservation check stopped parsing reports (2026-10-10), an accepted
gap. (Basis: measured; judgment, accepted by the maintainer.)

### Conservation, retired

Merge conservation began as a reconciliation the controller did by hand,
and it failed once, silently, costing a forced extra fix wave; on
2026-08-21 it became a check in the workspace script, which also
assembled a committed feature summary. Both parsed agent-written
markdown, and the script grew a case each time a review found a shape it
misread: from 720 lines on 2026-08-07, before the check joined it, to
3,014 by 2026-10-10. Measured on 2026-10-10 over 193 rounds in 66
features: the check exited 1 seven times, three or four of them parser
false positives, two bookkeeping misses whose substance had been merged
and one left unresolved, with at most one real catch of a dropped
finding; it exited 2 nine times, each a seat-report format problem
costing a repair cycle. Checking token presence kept the cheap part and
gave up the rest: a mistyped id, a mention counted as accounted and an
index that disagreed with its findings all went unchecked. An independent
re-run in the terminal pass was designed and grew, under review, into
contract changes across four files, so the controller's own run stayed
the only one. (Basis: measured; judgment, accepted by the maintainer.)

The check moved to `conserve.py` under its own name on 2026-10-11. The
trade accepted there: a host with bash but no usable Python learned of
the missing interpreter only at the first `conserve.py` run, where the
controller stopped and told the operator. Unique seat ids kept a mention
of one round's id from accounting for another round's finding; the
plan phase's `p0` exception was the controller's call, delegated by the
maintainer (2026-10-10). (Basis: judgment, accepted by the maintainer.)

On 2026-11-02 the skill text rewrite retired the check, `conserve.py`
and the round record's `conservation:` line. Its audit of recorded runs
(`docs/crucible/2026-11-01-skill-text-rewrite/umbrella.md`) counted
about one trivial catch in about 73 runs of the script. The merge
keeps its `origins:` elements and question dispositions, and seat ids
stay unique because the stop check reads each seat's forecast lines by
id across rounds. (Basis: measured, for the catches; judgment, an
agent's proposal accepted by the maintainer, for the retirement.)

The re-audit of 2026-11-23 (§ Blind verification) saw no loss of the kind
conservation guarded against. All 547 seat-finding ids of the 42 rounds
whose records hold a merged list appear in it, 2 merged at a lower severity,
each with a recorded reason, and a side-by-side read of 60 seat findings in
6 rounds found none lost or softened; 5 rounds could not be checked, their
merged lists written by shell. The terminal passes reported no seat finding
missing from a merge, though they read seat findings only behind asks, and
caught five merged entries whose disposition did not match the seat's
finding, all before execution. The id check is the retired token check, so
it shows only that no id went missing. (Basis: measured.)

On 2026-11-03 that uniqueness went too: the stop check answers each forecast by the mechanism it names, never by seat id, and a replacement seat takes a fresh id (`crucible:redteaming § Panels`); an id may now recur across rounds, a minor loss under the maintainer's compaction mandate. An agent's proposal, on which the maintainer left the call to the agent. (Basis: judgment, accepted by the maintainer.)

### Dispositions and the sub-point check

Twice in one feature a fix narrower than its finding was recorded
`applied`, and both times only the terminal pass caught it; the
partly-applied disposition and the sub-point check were adopted on
2026-10-07. A recount of the campaign records (2026-10-12) found three
more recorded cases, and the check stayed: it is the one control, at
fix authoring, for a fix narrower than its finding, which the blind
verifier cannot see from its inputs. (Basis: measured; judgment,
accepted by the maintainer.)

### The controller applies the fixes

Measured on 2026-09-30 over 147 fix waves, priced by how long each
touched span stayed in the controller's context: a wave's spec and plan
edits, reads and shell touches cost the controller at most about 0.22
million input-equivalent tokens, about 0.10 million for the edits
alone. A blind verifier, a fresh agent that reads less than an applier
would, cost a median 0.37 to 0.55 million. An applier would cost
roughly 2 to 4 times what it removes, and an agent placing fixes without
seeing the findings risks extra rounds. The maintainer declined it on
2026-09-30. It would be reconsidered if the controller's model came to
be priced well above the model an applier would run on, or a measured
per-wave controller cost rose above a blind verifier's median. (Basis:
measured; judgment, accepted by the maintainer.)

### Small fix lists

The skill text rewrite's audit (2026-11-01) found fix waves the main
source of the defects the process itself introduces: late-round
findings often corrected earlier waves' text, at least six campaign
MAJORs in one set of runs and six of ten correctness clusters of one
after-the-fact audit in another. A MINOR fixed in a campaign buys
little and risks such a defect, so fix lists keep what must be
right before code: BLOCKER and MAJOR findings, and MINORs against
binding text, which no later stage may edit silently. Other MINORs go
to the branch review, whose triage judges each against the code that
was built, rather than to the close readout, where nobody would check
them against code. (Basis: measured, for the audit; judgment, accepted
by the maintainer, for the rule and the destination, and for the
carve-out for binding text, a call the maintainer left to the agent.)

The re-audit of 2026-11-23 (§ Blind verification) found fix waves still the
main source. By a line proxy, no merged MAJOR of rounds 2 and 3 sat mostly
on the draft's own text and 37 sat on text written since, while by then a
median of about 65% of an artifact's lines were post-draft; 11 of the 24
spec terminal-pass findings were in fix-wave text, by the pass's statement
or git, 4 in original text and 9 undetermined. At least 9 campaigns
deferred a MINOR as `deferred-minor`, 4 more not determinable from their
records; one deferral never reached the ledger, the terminal pass catching
it, and in the 8 others every one seeded reached the branch review's
triage. (Basis: measured; the drift counts are a line proxy, not
adjudicated.)

The read of 2026-11-30 (§ Blind verification) again found most later
rounds' findings in text a fix wave had written, by another method. Of
the 48 accepted BLOCKER or MAJOR findings of rounds 2 to 4 in 13
campaigns, a reader classified 39 as introduced by a fix wave, 5 as
present at round 1 and missed, 1 as a ruling in flight and 3 as
undetermined, from the records' own words and, for 8, from the artifact
at its round-1 revision in git; in four campaigns a later round reversed
an earlier round's fix. (Basis: measured, the classes a reader's
judgment.)

Since 2026-12-10 a fix list also takes a MINOR whose fix corrects or
deletes a statement of fact the finding's evidence shows false, wherever
the statement sits. On one code project two features' controllers, in
the same week, took such MINORs into a fix list as a departure written
into the record: ten corrections in one feature's round 0, five fix-list
items in the other's. Their recorded reasons: every seat of the next
panel finds a false sentence again, and the operator's approval reads
the premise. The triage the other MINORs go to cannot serve these: it
judges a deferred MINOR by its effect on the code
(`docs/decisions/branch-review.md`), a false sentence in a spec's
premise has none, and a shipped spec is not edited, so the sentence
would stay. By a script's count over twelve of that project's campaigns'
merged lists, 247 of 265 MINORs were applied; how many were against
binding text was not separated, so the count does not say how often the
rule was departed from. The read of 2026-12-03 (§ What a fix adds) found
no later BLOCKER or MAJOR on the 27 items with no design content;
whether a correction of a sentence behaves as those did is an inference.
The cost: such a MINOR raised by a terminal pass takes that pass's one
further fix wave, with its verifier and second read, where before it was
deferred; how often a pass raises one and nothing else a fix list takes
was not measured. A MINOR against a plan's file census or a task's Files
that shows an omission and no false statement is still deferred. (Basis: measured,
for the two records and the count; judgment, accepted by the maintainer,
for the rule; judgment, an agent's call the maintainer has not ruled on,
for the rule holding at the terminal pass.)

### Repeat hits

The maintainer saw campaigns generate special cases round after round,
leaving rules jagged (2026-11-06). The committed specs show it. One rule
on where open items go took new cases in rounds 0 and 1 and was
restructured only at round 2, on the maintainer's ruling. Another, on what
counts as a finding, gained an exception in a terminal pass's wave and two
more at a later read. That is a reading by eye of 9 of 14 sampled
paragraphs, out of the 55 in specs and plans revised three or more times,
and gives no rate. Campaign records are deleted at Finish, so whether such
clauses start with the seats or the controller could not be told. The rule
sits at fix authoring because the controller writes every fix, whoever
suggested it.

A wording test (2026-11-06) ran 25 samples on the default role, each given
`fix-application.md`, a passage as it stood mid-campaign, a summary of what
earlier rounds' fix lists did to it and a reconstructed finding. On the
finding rule, of five samples on today's reference three wrote one general
rule, one kept the split but pointed to the general rule, and one added
exceptions as the real controller had; all five with the rule wrote one
general rule, nearly the same sentence. On the open-items rule, four of
five on today's reference added a hold on integration and kept the cases
apart, and one added a new fallback; all five with the rule rewrote it,
four reaching the same hold and one a design close to the maintainer's
ruling. Median passage length, before the fix, then on today's reference
and with the rule: 235, 259 and 291 words on the open-items rule; 152, 146
and 158 on the finding rule. So the rule shortened neither. Five samples with
the rule, on a passage a small correction would fix, came to a median of 68
words from 62, four of them folding a phrase list into a more general search;
that case had no control. The prompts and replies are in
`docs/crucible/2026-11-06-repeat-hits/microtest/`.

How often today's reference fails depends on the count. A sample that
added an exception or a new fallback is the narrow count, 2 of 10. Counting
too a sample that added its fix as a further clause with the cases kept
apart gives 6 or 7 of 10, against none with the rule. Yet four of the five
samples with the rule on the open-items rule reached the same hold as those
patches, in more text, so there the rule changed the passage's shape more
than its substance.

The samples saw a passage's earlier fixes laid out, with one finding to
handle. A controller under load has to look those up, so today's text may
fare worse in use. For the same reason nothing tested whether a controller
notices a repeat: the samples were handed it, and a missed one falls back to
today's behaviour without a signal. The findings were reconstructed from what
the next revision changed, the small correction's invented.

The wording shipped is not the wording tested, which said the item "replaces
the passage, stated from what it is for" and "adds no capability the artifact
does not already have". Three changes came after the test and are untested,
each on the maintainer's approval. The result must still do what the earlier
fixes required: one feature's history has a commit restoring four clauses a
round's wave dropped, and the verifier does not see why an earlier fix was
made. A finding may overturn those fixes, and the outcome may be removal: the
branch review found the rule otherwise bound a finding showing an earlier fix
wrong, which late rounds often do, and passed over fix-by-deletion. "Beyond
what the finding requires" replaced "the artifact does not already have" once
the branch review found the literal reading forbade a fix a finding needed.

The trigger is the repeat, not the first hit: one counterexample can fairly
take a point fix, and a general instruction to prefer the general fix
resembles a clause the maintainer called weak on 2026-10-29. Rewriting a
passage does not conflict with building only what is needed, since it
states the cases already there and adds only what the finding requires. The
cost accepted: fix waves are the main source of the defects the process
introduces (§ Small fix lists), and this asks for larger edits late in a
campaign; a rewrite that re-shapes a mechanism meets the stop rule as any
such wave does. `crucible:writing-skills`' fix sentence widened the same day
(`docs/decisions/authoring-crucible.md`).
(Basis: measured, for the test; judgment, accepted by the maintainer, for
the rule.)

In the re-audit of 2026-11-23 (§ Blind verification) controllers handled 9
hits as repeats in 7 campaigns, 6 by rewriting the passage, two of those
after a fresh look, 2 by a further patch, and one by the operator
redirecting the design. A line proxy put up to 270 merged findings on
wave-written text, an upper bound that does not show repeats missed.
(Basis: measured.)

Since 2026-12-03 a scoped amendment follows the rule. A read of that day
found four of the six corrections after a campaign's close that it marked
borderline patching a rule again, one at its fifth edit, where the close
had flagged the rule as patched four times and offered to simplify it;
mostly a fact of the code or a run, not the spec, set the patch off (the
read: `docs/decisions/spec-campaign.md` § Stop rule and cap). Nothing
kept an amendment from adding one more clause. The controller can see the
repeat: the passage carries an amendment marker, or a round record's fix
list names it, and the workspace keeps those records until Finish. The
wording is the campaign rule's, which the test of 2026-11-06 covered on
spec passages with their earlier fixes laid out. Nothing tested it on an
amendment, which no blind verifier checks, so a rewrite there is checked
by its controller and by the reviews that read the amended spec. The
containment test is unchanged: a rewrite that redefines a mechanism is
still a supersede (`skills/redteaming/references/flip-paths.md`). (Basis:
measured, for the read; judgment, an agent's proposal the maintainer
accepted, 2026-12-03, for the rule.)

The same day the rule was tested for branch-review fix waves and not
written. There the fixer is a fresh implementer who cannot know what
earlier waves changed, so the design had the controller mark a finding on
what an earlier wave of the review changed as a repeat, the mark carrying
the rule. The ground was two features of the re-audit of 2026-11-23 and
one lane on crucible itself, where each wave's special case met a further
case at the next read (`docs/backlog/tension-closing.md`).

The test ran 20 samples on the default role, each a single fix implementer
that could run nothing, given the rendered implementer template, the lane
note, a module as it stood before one of the real waves and two findings
open at that point of the review, in the first case one of them a minor
the previous wave's re-review had left deferred. The two cases came from one lane of a private code
project, a check fixed in four successive waves. Each ran in two arms of
five: today's dispatch, and the same with the repeat mark, the rule and
the diffs of the earlier commits the mark named. A third arm, the mark
without the rule, was built and not run.

- In the first case the real fix had written a hand-set list, and the
  next re-review found a member missing. All ten samples derived the set
  from a general property, and all ten, run on a probe for the missing
  member, refused it.
- In the second the real fix had corrected one of two sites comparing the
  same values, and the next re-review found the other. All five samples on
  today's dispatch covered both sites. One of the five with the rule did;
  the other four named the second site as a sibling and left it open.
  None of the ten replaced the comparisons with one.

So today's dispatch reproduced neither failure, and the rule moved no fix
toward a rewrite. The second case's difference is a direction on five
samples an arm, not a rate, and no reply says the rule's capability clause
caused it. A blind scorer on the default role scored the replies' code
from a rubric; the controller ran the first case's probes, read the
changed functions of every second-case reply and corrected two of the
scorer's 20 rows, which it had swapped. The limits: one project and one lane; samples that ran
no test; two findings a sample, not a wave's whole list; and each finding
came with a remedy, which named the general property in the first case
and the special case in the second. The real fixes were the lane
controller's, written mid-run, which no sample reproduces: what recurred
there may owe more to who wrote the fix than to a missing rule, which is
unmeasured (`docs/backlog/tension-closing.md`). The samples and the scorer
cost about 2.1 million tokens by the controller's tally; the prompts and
replies hold the project's code and are not committed. (Basis: measured,
for the test; judgment, for writing no rule, on the condition the
maintainer approved beforehand, 2026-12-03: the sentence "is not written
if the control does not add a case or the sentence does not move it". In
the second case the samples on today's dispatch did add a special case,
one covering both sites, so there the condition's second half decides.)

### What a fix adds

No read so far had said what kind of fix wrote the text later rounds found
fault with. A read of 2026-12-03 took the 39 findings the read of 2026-11-30
had classed as introduced by a fix wave (§ Small fix lists) and traced each
to the fix-list item that wrote the passage it hit: 32 distinct items. Two
readers worked apart from one brief, one on the default role and one on the
alternate.

The reader on the alternate role classed every item those campaigns' fix
lists applied from round 1 on, each campaign's last list aside, 249. A later
round staked a BLOCKER or MAJOR on the text of 15 of the 37 items that added
a mechanism, 11 of the 127 that patched an existing rule, 5 of the 46 that
rewrote a passage, 1 of the 11 removals and none of the 27 with no design
content; no item naming a single site drew one, of 47. The other reader, on
every third item, found the same direction, by differences it judged within
the noise of a sample that size: adding a mechanism was 11 of the 32
introducing items against 18 of the 76 sampled items with design content, a
patch 15 against 37, a rewrite 6 against 19. The readers gave the
introducing item the same class for 24 of the 39 findings, and agreed for 34
on whether it was a patch, for 37 where the class of the reader on the
alternate role is that of the text hit and not of the whole item. Six of the
15 they classed apart turn on a fix that replaced one mechanism with
another, a shape the brief's classes did not place and the reader on the
alternate role found behind 10 findings; counted as rewrites, the count over
the 249 becomes 9 of 30 for an added mechanism, 11 of 53 for a rewrite and
11 of 127 for a patch.

Each reader classed 18 of the 39 later findings, 15 of them the same, as the
fix's text contradicting or breaking something else in the artifact or the
code. A further case of the same kind that the fix had left uncovered was 6
by one reader and 9 by the other, which counted as such two fixes that added
a duty and left a part of it undefined, classed apart by the first, and one
the first classed with the contradictions; 3 were on patched text by each.
By the readers' judgement the smallest change answering the original finding
would plausibly have avoided the later one in 11 and 19 of the 39, naming
the same finding 8 times; a rule covering both cases was available when the
fix was written, and would have avoided it, in 6 and 9, the same finding
twice. The introducing item followed a remedy a seat had suggested in 20 and
25 of the 39, and the text hit was the controller's own addition or wording
in 17 and 15. Each reader traced eight chains of repeated fixes to one
passage, not the same eight, and they put three to five as ending on a
removal or a rewrite from the passage's purpose with nothing above MINOR
staked after, two or three on patches in the last round, and one or two with
the operator. Two campaigns adopted a fresh look's re-shape between rounds,
and the next round staked two MAJORs on each.

So in those campaigns a fix that added a mechanism drew a later BLOCKER or
MAJOR more often than a fix of any other shape; by the readers' judgement a
narrower fix would have avoided most of the later findings each could
decide, 11 of 18 and 19 of 34; and a patch seldom left the next case
uncovered. The read covers one code project's 13 campaigns on the release
candidates of one version, and counts only a BLOCKER or MAJOR of rounds 2 to
4, so what a jagged rule costs after its campaign is not in it
(`docs/backlog/tension-closing.md`). An item adding a mechanism usually
answers a larger finding and writes more text than a patch, and the counts
do not separate shape from size; items of a late round had fewer rounds to
be caught in. The readers worked from round records the earlier read had
recovered from transcripts. (Basis: measured, each class and each
counterfactual a reader's judgment.)

A wording test the same day tried a bound where the controller writes the
fix: "an item is the smallest change that answers its finding: a removal or
correction where one answers it, an added rule or mechanism only where none
does. A seat's suggested remedy is one candidate for that change", in place
of the fix-by-deletion sentence and Repeat hits' capability clause. It took
three of the read's cases in which both readers judged a narrower fix would
have avoided the later finding. Each sample was one fresh agent on the
default role, given `fix-application.md` as it stands or with the sentence,
the artifact as the panel read it, the merged finding and its findings from
the seats on this host, and writing the fix-list item and the text it
changes: five samples for each case and reference, 30 in all. A separate
seat scored them without knowing which reference a sample had, and the
controller checked seven of its rows against the samples.

In the case whose finding carried a rule a seat had suggested, which one
reader judged the fix to have followed and the other to have generalised,
all five samples on today's reference and all five with the sentence wrote a
rule of that kind, the kind the later finding hit. In the two cases whose
later finding hit the controller's own addition, no sample wrote that
addition, under either reference; in one of the two the scorer marked five
of the ten samples close calls, for a fallback or an order inside the one
rule the sample wrote that another reader could count as a second rule. The
changed text was shorter with the sentence in one case, a median of 778
words (752 to 966) against 1,105 (944 to 1,222), and little shorter in the
other two, 918 against 988 and 510 against 562. So no rule was written:
where today's reference does not show a failure a rule has nothing to fix
(`crucible:writing-skills` § Micro-test wording first), and the sentence did
not move the one case that showed it. Each sample saw one finding in a clean
context, where the three campaigns' controllers wrote 13 to 15 items in the
same wave, so the test does not show how those additions arose; it had three
cases, one model and five samples to an arm. Its prompts and replies hold
the project's content and are not committed. (Basis: measured, for the test;
judgment, accepted by the maintainer, 2026-12-03, for writing no rule: an
agent's call, the maintainer having approved beforehand writing none where
today's reference did not over-build, which held for two of the three
cases.)

### Redesigning where special cases gather

On one code project the special cases a feature ends up holding gather on a
few mechanisms (`docs/backlog/tension-closing.md`). The proposal was to
answer a finding on such a mechanism by redesigning it from its purpose, in
place of one more case. It was tested on 2026-12-31 and 2027-01-01 and not
written. Each of the first seven took mechanisms of that project at a
commit its branch review had still to pass over. Most of their agents
worked from the findings known at that commit, on the default role but for three of the
fresh checkers, and what they built was scored against findings the later
passes really made, which no agent was shown but the seventh test's, each
given one. A scorer who was not told the arms ruled by reading the code. Six of
the seven below had a bar fixed before they ran, and each missed it; the
fifth is a run of the project's own tests, with no bar.

- **One redesign against today's fix dispatch**, on three mechanisms, two
  redesigns and one fix each. The bar asked the redesigns to handle half of
  the later findings, and 25 points more than the fix. They handled 10 of
  32 and the fixes 1 of 16, the lead clear on one mechanism only: the
  redesigners stated a general rule and then changed the places the known
  findings pointed at. The fixes left the scorers' rule counts where they
  were, 20 to 21, 38 to 37 and 66 to 68.
- **A redesign that then checked every place against its rule and restated
  it**, up to three rounds, against a fix given the same check and rounds,
  on three other mechanisms, the same bar. The redesigns handled 24 of 34
  and the fixes 10 of 17, a lead of 12 points. The redesigns' code as
  saved before their first check already handled 22 of the 24, so the check
  and its rounds added 2; the fix's first round was not scored, and an
  agent that knows a check follows may do less before it. The redesigns
  ended with 20 to 39% fewer rules on two mechanisms and more on the third;
  the fixes, with the check, ended with 17 to 35% more.
- **A fresh checker given the purpose and the code**, on those six
  redesigns, to find the 10 later findings they still missed; the bar was
  5. It found 4, matched by the controller, who knew the ten, among 65
  findings whose truth was not checked, in 4 to 10 minutes a redesign.
- **Fewer rules as the redesign's goal**, a fifth at the least, on three
  further mechanisms, against a fix with its siblings, both told to check
  every place the mechanism acts against its purpose. A fresh reader
  compared each redesign with the old code for lost protections, and its
  author repaired once. The bar: a fifth fewer rules on two of the three
  mechanisms, the later findings handled as often as by the fixes, and no
  protection lost. By the scorer's count the redesigns ended 21, 14 and 3%
  below the start and the fixes 15 to 17% above it. Both handled 42% of the
  later findings, 20 of 48 and 10 of 24. Five of the six redesigns still
  lacked a protection the old code gave, and so did two of the three
  fixes; all but one of the losses were minor. The goal and the repair each
  did harm: one author, by its own account, removed four guards only to
  reach the number, one of them a serious loss by the reader's ruling, and
  the one serious loss left at the end came in with a repair nobody read
  afterwards.
- **The project's own tests on that test's nine versions**, some 2,400,
  7,900 and 17,100 tests touching the three mechanisms. They newly failed
  12 times: six checks of code layout or lint, three for an option a
  redesign had removed, and three of behaviour, their causes not traced.
  None is the serious loss, and one of the three is not ruled out as a
  minor loss a reader had found. Eight of the 17 losses sat on the
  mechanism most of whose own tests skip on the host, so for those the
  tests could not speak.
- **The mechanism's rules written as tests over generated situations**, by
  two authors on each of two of those mechanisms, changing no code. The bar
  asked them to show more of the 8 later findings than the fixes had
  handled, and to catch the known losses. On the code as it stood they
  showed 3 and 3 on one mechanism and 1 and 0 on the other, where the
  three versions had handled 3, 3 and 3, and 3, 3 and 2. On the six final
  versions they newly failed once, and on none of the nine known losses.
  Two scorers ruled 2 of the failures' 31 causes false alarms, a cause
  both authors hit counting twice, which met a third bar, and 14 distinct
  flaws outside the later findings real, by reading only. A test that
  fails on the code as it stands cannot show a later loss in the same
  place, and several tests made a later finding's situation and passed,
  asserting less than the review had asked.
- **The cost of a later change once its finding is known**, on a redesign
  and on the fix of two of those mechanisms: eight implementers, each
  given one later finding every version had missed, and saying first which
  places they expected to change. The bar asked the redesign's changes to
  be right more often, or as often with a quarter less changed or fewer
  needed places unforeseen, and to break no more. All eight were right by
  a blind scorer's reading, none newly failed a project test, and every
  needed place, one in seven cases and two in the eighth, was named
  beforehand. The rule tests of the test before newly failed, or would
  no longer load, on three of the eight: on two for a loss the scorer also
  found, on one because they had pinned the finding's own flaw. On the
  three findings where the code differed the redesigns' implementers
  changed 7, 14 and 17 functions against 4, 9 and 6; a pair
  starting from the same code differed 5 against 2, so this shows no gain
  and not a loss.

So the redesigns lowered rule counts on most mechanisms, and no gain that
should follow from that was shown. Against a fix given the same check
they handled as large a share of the later findings in one test and a
larger one in another, by less than the bar; a later change was no
cheaper on them; and they usually lost a protection, which readers and
tests caught only in part. Nor did any test make the cost of gathered
cases itself visible: once a later finding was known, it was fixed rightly
in 3 to 10 minutes on each of the four versions tried. The tests have one
project, mechanisms picked by the controller for their known later
findings, rulings by reading and not by running, and one or
two samples a cell; rule counts compare only within one reader, five
readers having counted 113 to 230 rules in the same code. (Basis:
measured; judgment, accepted by the maintainer on 2027-01-01 after the
ninth test below, for writing no rule and for stopping the tests.)

An eighth test (2027-01-01) asked what a fix's search for the same flaw
elsewhere finds, adds and breaks. The seventh test's fixes had been told
to make the mechanism do what the finding asks "wherever the same flaw
sits", a search through the whole mechanism and so wider than the sibling
instances a fix report owes today
(`skills/subagent-driven-development/references/task-loop.md` § 5. The fix
loop). Sixteen further fixes were made from the same starting points and
findings: eight told to change only what the finding's situation needs and
to look no further, eight told the same and then to search the mechanism
for the same flaw and list each place, changing none. Four fresh scorers,
one a starting point, ruled on all 24, the wide fixes among them a second
time.

- All 24 handled their finding, and none newly failed a project test.
- Losses, all minor: 4 in the wide fixes, 3 in the narrow ones and 3 in
  those that listed. The narrow fixes lost as much through the route the
  fix took, such as refusing damaged stored data whole where the old code
  had still shown what it held. The seventh test's reading, that its
  losses came with the widening, did not hold.
- The wide fixes changed 26 further places the scorers ruled the same
  flaw, 22 of them rightly and 4 in part, and 23 more ruled no flaw, mostly
  text and code supporting the change; the narrow fixes and those that
  listed changed 7 such places each. The fixes that listed named 39
  same-flaw places, one flaw of another kind and 5 places ruled no flaw. A
  scorer counted a place, or a situation at a place, as it saw fit.
- Of the seven other later findings of each mechanism, the searches
  reached one, on one mechanism: from one of its two given findings they
  reached the other. What they found was otherwise nothing a later review
  had raised.
- Conditions added, by the scorers' count: 45 in the wide fixes, 15 in the
  narrow, 16 in those that listed; on one mechanism 32 against 5 and 7, on
  the other 13 against 10 and 9. Functions changed: 64, 21 and 22.
- Cost: a mean of 236k and 239k tokens for the two kinds that searched,
  181k for the narrow one.

The bar for listing in place of changing asked four things: at most half
the wide fixes' losses, three quarters of the flaws they reached, at most
a third of the listed places no flaw, and the finding handled as often.
The first was missed and the other three met. So a fix that lists keeps
what the search finds and adds a third of the conditions, and is not shown
to break less; what becomes of the list (a change for each place, one rule
for all, or none) it leaves to a ruling nobody made here. Limits: the wide
fixes were run some hours earlier and reused; one run a cell; two starting
points share each finding, so the eight cells are fewer than eight cases;
every flaw is a reader's ruling; and one mechanism's findings concern
stored data that only damage leaves. (Basis: measured. No rule follows.)

A ninth test (2027-01-01) took a candidate for the missing measurement: a
change in that project's history that looked to have gone badly because of
gathered cases. It was a feature whose two shapes each drew MAJOR findings
in a spec campaign, on a mechanism of about 15,000 lines and 200 commits,
and which its controller then took out of that spec. The first stage asked
whether the mechanism as it stood could take the feature; a redesign from
its purpose was to follow only if it could not. Three implementers given
the feature's outcomes each built it in 33 to 36 minutes, adding 644 to 764
lines and, by the scorers' count, 43 to 67 conditions, with no new failing
test of the mechanism's. Two scorers reading the code found one of round
1's eight MAJOR-or-above flaws at MAJOR in each of two builds and none in
the third. So the test stopped there, the candidate not shown to be such a
case. A small model the original run's controller ran against the
mechanism's code, the night of the campaign, had pointed the same way:
several of the campaign's flaws came from one device of the two shapes, and
some stood; it was one run, and no review checked its results. Limits: one
feature, and nothing run on real input. (Basis: measured. No rule follows.)

### Blind verification

A study of the maintainer's earlier redteaming on another project
(2026-08-05) found the dominant late-round failure to be partial or
drifting application of the previous round's fixes: in one campaign, 5
of a round's 8 new findings traced to the prior rounds' cleanup
wording, and 41 commits recorded a defect a prior round's fix had
caused. A check shown the draft tends to repeat the draft's errors: in
"Chain-of-Verification Reduces Hallucination in Large Language Models",
verification questions answered in prompts that leave out the draft
response (the factored variant) did better than the joint variant,
which answers them beside the draft, on every task the paper reports
(https://arxiv.org/abs/2309.11495). Newer models show the same pull
from a prior judgment: in "Anchoring Bias in LLM-as-a-Judge Systems",
judges shown a prior wrong label corrected about half as many errors as
judges shown none (11.3% against 21.6%) and moved a tenth of correct
judgments to the label shown; a warning to disregard the label reduced
those moves without removing them, and asking for step-by-step reasoning
did not help (https://arxiv.org/abs/2608.25869). Its anchor is a label
on a rating task, not a rationale beside a diff; as of 2026-10-26 no
study found compares a verifier given the rationale with one given the
diff alone. Hence the fix list and the diff, never the rationale.
(Basis: measured; external.)

Skipping the verifier on MINOR-only waves was rejected on 2026-09-28,
because the catches it made were real; the same day it moved to the
bounded role, checking a fix list against a diff being a bounded task. A
recount (2026-10-12) found no detectable difference in misses between
verifiers on the default role's model and on the bounded role's (Fisher
exact p = 1.0, on a boundary chosen after seeing the data and per-day
model mixes), and the maintainer kept the bounded role, judging the
sample too small to show a difference. The same recount found half the
later verifiers leaving delta claims unchecked while their read scoping
put everything else out of scope; running a claim's check against the
files it names came into scope on 2026-10-13. That the earlier wording
caused the abstentions is an inference. (Basis: measured; the
maintainer's preference, for keeping the role; judgment, accepted by the
maintainer, for the scope.)

Until 2026-11-04 only the plan phase said what follows a verdict that a
fix had not landed, and neither phase what follows a FALSE delta claim,
while a spec-campaign round could not reach `verified` with an item not
landed. A route for FALSE claims, drafted in one campaign, was removed
in its third round because it named a spec-campaign repair path that
did not exist, and a recount of past campaign records found 29 units
with a defect the verifier flagged and the wave left in place, at least 7 of them
handed to the terminal pass on purpose. The plan phase's scoped repair
now serves both phases and FALSE claims too: it fixes a known defect
before the next panel reads the artifact and opens no wave. Carrying
the defect to the next round's fix list was rejected, since it needs a
carry-forward mechanism and the stop round has no next round, and so was
leaving it to the next panel and the terminal pass, which re-find a
known defect. A FALSE claim a decision rests on goes to the operator
instead, since correcting the sentence leaves the decision without its
ground. (Basis: measured, for the recount; judgment, accepted by the
maintainer, for the path.)

The repair left three cases unstated until 2026-11-04. The verifier's
re-check had no report of its own, and a resume writing to the verifier's
path would have overwritten the verdicts the block points to; a fresh
seat cannot anchor on its own earlier verdict, needs no resume from the
host, and costs little on inputs this small. An untraced hunk had no
next step, and reverting it by default keeps a wave to the list the
verifier checks it against. The spec terminal pass's follow-up wave was
verified like every wave with nowhere to record it. (Basis: judgment, an
agent's proposal accepted by the maintainer.)

Until 2027-01-01 every text still failing its re-check was an ask. In six
campaigns found on disk where one failed, no controller raised it: each
deleted or corrected the text, recorded that no decision rested on it, and
left it to the next full read, the ask being a choice between wordings of
a detail that decides nothing. Not every re-check on disk was read, so
there may be more. The rule now says what they did, and keeps the ask
where something binding rests on the text. The full read still to come is
the next panel, the terminal pass or the second read. Where the re-check
is itself the second read, as for the plan phase's repair of a
terminal-pass finding, what it leaves open goes as the close already says
(`crucible:redteaming` § Stop rule and terminal pass), since a cut there
would be read by nobody. And where the text was a finding's fix, a cut
that leaves the finding unanswered is an ask, since the six cases were
details and not fixes of that kind. Both limits are the controller's, the
second from a branch reviewer's question. The case against, put to the
maintainer: the controller judges what rests on the text, and the
maintainer loses an ask. (Basis: measured, for the six; judgment, the
controller's proposal accepted by the maintainer, save for the two
limits, an agent's call the maintainer has not ruled on.)

Whether the verifier earns its keep was the skill text rewrite's open
question (`docs/crucible/2026-11-01-skill-text-rewrite/umbrella.md`, D5 and
D9). Its eight runs since the retirements, in two campaigns on crucible's own
text (2026-11-05), could not answer it: all 60 fix items had landed and no
hunk fell outside a list; among their delta claims one was FALSE and two
partly so, all minor wording, before the repair path above existed, and two
of the three stayed in the landed spec
(`docs/crucible/2026-11-03-compaction-fit/design.md`). So it stayed for now,
an agent's proposal, which the maintainer accepted. (Basis: measured, by the
controller of those campaigns from its own session's reports; judgment,
accepted by the maintainer.)

The re-audit of 2026-11-23 read the transcripts and records of 36 features
of one code project, with one operator, over two weeks on crucible 0.33.1,
931 dispatched seats,
all but 10 of 185 implementer seats on the default role, through six reader
seats on the default role and one pass on another host. The transcripts are
not in this repository, and whether a later stage would have caught what a
mechanism caught is a reader's judgment throughout; other records cite this
paragraph for the read's scope. It found 72 verifier runs, 64 on waves and 8
re-checks of a repair. 56 found every item landed, no untraced hunk and no
claim failing. 12 led to a change in the artifact or its record, one of them
cosmetic: fixes partly or not applied (4 runs), breakage the wave itself
brought, such as a dropped dependency or a stale cross-reference (5), and
false or unsupported claims about code (4), some runs in two kinds. Every
catch had a full-scope read or panel coming; for 8 of the 11 that changed
content the reader judged that read plausibly or likely to catch it, and
for none could it show so. The 60 other runs changed nothing. Of the 35
terminal-pass findings standing after verified waves, the reader traced one
to something the verifier could have flagged, a false claim about code that
no one had listed and which it quoted as landed, and two to a fix list's
own wording; the others on verified waves' text were design or consistency
defects in text that landed as listed, several a new hunk contradicting
text outside the diff, which the verifier does not read. The 67 runs with
indexed costs were a third of those campaigns' indexed seats and 3.4% of
those seats' output tokens, a median of 32 seconds each; that index lacked
some panel seats, so both shares are upper bounds. A second reader, on another
host, counted a run clean only with no qualification at all, and found 23
of those 67 so. (Basis: measured.)

So the verifier stays, no longer for now: it costs little in output and
time, and it repairs a fix that did not land while repair is cheapest,
before the next panel reads the artifact. The case against, as put to the maintainer: every
catch had a full read coming, 60 of 72 runs changed nothing, and a clean
verdict may lend comfort to a wave wrong in ways it cannot see. An agent's
recommendation, which the maintainer accepted. (Basis: judgment, accepted
by the maintainer, 2026-11-23.)

The read of 2026-11-30 covered the transcripts and records of 12 sessions
of one code project between 2026-11-23 and 2026-11-29, 530 dispatched
seats, all on crucible 0.38.0-rc.1 to rc.3, and five sessions on
crucible's own repository in the same days, 40 seats, with one operator
throughout. Six reader seats on the default role read it, one question
each, so each figure is one reader's and each classification that
reader's judgment. A seat on another host recounted the branch-review
passes and matched the reader's counts of passes and of BLOCKERs and
MAJORs; it counted 90 minors against the reader's 83, taking in minors
the passes carried from the ledger, and judged three staked MINORs
possibly understated, which nobody checked. Severities throughout are as
the reviewers staked them. The
controller checked the table sums behind the headline figures of four of
the six reports, and three single claims against the transcripts or the
seats' own reports. Half the code project's sessions ran their controller
on the alternate role's model and half on the default role's, and the
readers split some figures by it. The two groups also differed in
crucible version, the default role's sessions running rc.1 and rc.2 and
the alternate role's rc.1 and rc.3, in their features, the default
role's holding four of the five very-small lanes and the alternate
role's the long umbrella efforts and one feature that went through three
designs, and in how the operator answered, so a split shows a difference
between those sessions and explains it by none of these. The re-audit's
sessions also ran both models, its figures unsplit, so no split is set
beside it. Whether a later stage would have caught what a mechanism
caught is a reader's judgment throughout, and the transcripts are not in
this repository; other records cite this paragraph for the read's scope.
(Basis: measured.)

That read counted 62 verifier runs: 32 on numbered rounds' waves, 10 on
terminal passes' waves, 6 on plan phases' waves, 4 on rulings lists, 1 on
a scoped amendment after a close and 9 re-checks of a repair. 9 changed
the artifact, by a repair of a fix not landed or landed at fewer sites
(5), of a delta claim found FALSE (2) or of an untraced hunk (2), no
severity staked on any; 2 more carried a remark outside the verifier's
mandate into the next fix list, 8 kept an untraced hunk with a reason or
found the controller's list naming sites it need not, and about 43 were
clean. No re-check failed. The re-audit's 12 of 72 counted a change to
the artifact or its record, so the units differ slightly. The runs wrote
236 thousand output tokens, a median of about 3.5 thousand. Checking
landing and not design, the verifier passed a rulings list that
re-shaped a major mechanism (§ Rulings after the last round) and a
rewording that no longer parsed, which a second read found. (Basis:
measured.)

Since 2026-12-07 the verifier's card has a slot for a pointer to the
project's rules for every seat (which checkout to stay in, what never to
open or run), which the verifier reads and follows, and the fix list and
the diff may come as files where too long to paste. On one code
project's spec campaign (2026-12-04) the controller added those rules
after a card that forbade any input beyond its slots, and gave a round's
diff, too long for a dispatch, as a file. Such rules carry no rationale,
so the verifier stays blind. (Basis: a single incident, one feature's
two rounds; judgment, accepted by the maintainer in the brainstorm of
2026-12-07.)

### Rulings after the last round

Once a spec campaign's last numbered round had applied and verified its
fix list, no text said how an operator's ruling on that round's asks
reached the artifact, and the flip paths govern only from the close.
Three campaigns are known to have met it, two on one code project and
one on crucible's own, a lower bound since a verifier's report does not
always say where an item came from, and each controller did something
different: a second wave inside the closed round, its verifier's report
under a name the record layout did not list; the ruling applied in the
terminal pass's further wave, at the cost of a second full re-read; and
the same followed by a further numbered round
(`docs/crucible/2026-11-20-controller-process-gaps/folded.md`). (Basis:
measured.)

The first of those needs no new rule once the change is an ordinary fix
wave: the items, their sweep, the predicates, the verdicts, untraced
hunks, the repair, the re-shape test and the cap are existing text. Its
cost is one bounded-role dispatch in a campaign with a late ruling, and
two file names. It was not the first form. The design as approved
applied a ruling in hand before the pass and sent a later one to the
pass's further wave; writing the spec, the controller dropped the edit's
separate check, the pass's full-scope re-read standing in, and the
maintainer accepted that at the campaign gate. In the spec campaign the
further-wave case went, on two seats' finding that the pass's bounded
tail could already be spent. After a fresh look traced most of the
campaign's edge findings to the unverified edit, the controller
recommended the verified wave instead, reversing what the gate had
accepted, because that edit's failure is silent and falls on the
operator's own ruling; the maintainer left the call to it. A ruling
arriving from the pass's dispatch on waits for the close, keeping the
tail at one wave and one read. An ask the rulings list raises goes to
the operator at once. A repair's ask holds no pass: a hold gained nothing
for a repair still failing. The cap's ask decides whether the campaign
goes on, so the pass follows the ruling on it. (Basis: judgment, accepted by the maintainer, who left
the call on the verified wave to the agent; the controller's calls in
the spec campaign, told to the maintainer in its readouts, for the rest.)

Since 2026-12-03 a plan phase's late ruling takes the path to the close.
The spec campaign's path was written after three controllers met such a
ruling with no stated path and improvised three procedures; the plan
phase's case had not occurred, its readout going out before its terminal
pass in 1 of 6 plan phases read, and a second fix wave or a wait would
break the phase's one round. (Basis: judgment, the controller's
proposal, accepted by the maintainer.)

In the read of 2026-11-30 (§ Blind verification), 6 of the 10 spec
campaigns that reached a terminal pass met a ruling after their last
numbered round's fix list froze. Four took the rulings list and its
verifier, which found every item landed, needed no repair and raised no
ask, for about 11 thousand output tokens in all; in the other two the
ruling kept the spec as it stood, so no list ran. None improvised another
procedure. One list removed two of an umbrella's five children, a major
mechanism; its verifier passed it, and the terminal pass flagged the stop
basis it left standing, the operator then leaving a further round to the
controller, which ran none. Rulings arrived after the pass's dispatch 5
times in 4 campaigns, and once more at a landing. One changed the
artifact before the close: it answered an ask the pass's
`CONCLUSION-CHANGING` correction had put again and rode the pass's further
wave, which the reader judged could be read as the late ruling in that
wave rejected below or as a terminal-pass finding the wave takes. One
more, leaving the call to the controller, opened a further round whose
wave changed it. Another
changed the artifact after the close, by a scoped amendment. 1 of the 10
spec further waves carried a ruling, against a lower bound of 2 of 11 fix
passes around the terminal pass before. No plan phase met a ruling
between its readout and its terminal pass; in 5 of the 6 the readout went
out with or after the pass's dispatch. (Basis: measured, the reading of
the further wave a reader's judgment.)

### Readouts and the trace

The coverage check on readouts used to run in a script: the round checks
ran 125 times after they shipped and never found a missing readout
entry, and they went with the parser on 2026-10-10. The readout's reader
is the operator, who acts on words; the ids serve the terminal pass and
the line counts the right-sizing judgment, so on 2026-10-13 both moved
to a trace the operator is not sent. (Basis: measured, for the check;
judgment, accepted by the maintainer, for the trace.) The line counts
left the trace on 2026-11-02, when the re-seat they served became the
controller's judgment (`docs/decisions/spec-campaign.md`).

On 2026-11-20 the record became the delivered readout word for word, its
format no longer calling it compact, and a close's second-read
corrections went into its record before delivery. In two runs, one on a
code project, the controller had recorded a shortened readout and sent
the operator a fuller one, so the terminal pass, which reads the record,
reported omissions the delivered asks did not have, and its second read
could not check what was delivered. The rule to deliver the readout as
recorded already stood; only a read of transcripts can show whether the
new wording stops the shortening (below).
(Basis: two runs, for the observation; judgment, an agent's proposal
approved by the maintainer with the design, for word-for-word delivery
and dropping "compact"; the controller's addition while writing the
spec, not put to the maintainer on its own, for recording a close's
corrections before delivery.)

In the read of 2026-11-30 (§ Blind verification) a reader compared 68
recorded readouts with the messages delivered: 7 word for word, 37 word
for word in the readout's body with framing added outside it, such as a
heading or a status line, 16 the same in substance with differences
inside, 3 materially different, 3 recorded and never delivered, and 2
delivered with no record found. The shortened record appeared once, a
close whose delivery added a section and a second decision ask the record
lacked, so its second read checked a close without the ask the operator
received; the reverse, a record fuller than the message delivered or a
readout recorded and never sent, appeared 5 times. Most closes and many round records
were written through the shell just before delivery, so only the
transcripts show what was sent. (Basis: measured, the classes a reader's
judgment.)

From 2026-12-18 a readout carrying a decision ask quotes, before the
asks, the first line of the `## Verdict` of each seat of the round that
reported, under its lenses, a plan phase's seats included; a phase's
close, whose one seat writes no `## Verdict`, quotes none (`skills/redteaming/references/round-readout.md`). On one
code project a
round readout (2026-12-13) put the controller's own judgment, cutting
one half of a design, to the operator as what the review had found,
while two of the round's three seats had closed with verdicts that the
design was sound or fit to plan after corrections; the operator answered
before the terminal pass caught it, and the ask was put again. A wording
test rebuilt that round, and a second case (2026-12-15, an ask that had
dropped half of an earlier premise finding), as readout-writing tasks:
five fresh writers per case on today's reference and five on the new
text, every readout read by hand. In the first case 4 of 5 readouts on
today's text presented the cut as the review's finding and 1 of 5 let
the operator see the seats' verdicts; with the sentence, 0 of 5 and 5 of
5, four of the five also setting the verdicts against the cut in the
ask's case against it. The key findings kept their leaning headline in
four of the five, and all ten readouts still described one seat's
finding as an argument against the half it proposed a fix for, so the
terminal pass stays the check on the controller's account. Readouts
carrying the sentence ran 16 to 19% longer. The second case did not
reproduce under today's reference (0 of 5, one partial), so its
companion sentence is not written (§ Rejected). (Basis: measured, for
the test; judgment, the controller's proposal approved by the
maintainer, for the rule and its reach to the round's own seats; the
controller's proposal in the branch review, approved by the
maintainer, for leaving the close out; the controller's call, which the
maintainer has not ruled on, for leaving the seats with no report out
and keeping the ids a quoted line carries.)

## Rejected

- **An agent applying fix waves** (§ Why), unless a re-open condition
  above is met.
- **Skipping blind verification on MINOR-only waves** (§ Why).
- **A wrong-direction input to the verifier**: a list of affirmed
  decisions it checked reversals against. It was used in four to six
  features, raised one flag, ruled an intended reversal, and was
  removed on 2026-10-13; an entry whose fix reverses an earlier applied
  fix names it instead. (Basis: measured; judgment, accepted by the
  maintainer.)
- **A mechanical merge check**, by hand or by script: retired on
  2026-11-02 after about one trivial catch in about 73 runs (§ Why).
- **Parsing seat reports and records** to refuse shapes, exact headings
  or index mismatches (§ Why).
- **Carrying a failing verifier verdict to the next round**, on its fix
  list or to its panel, in place of the scoped repair (§ Why).
- **Resuming the wave's verifier for its re-check** (§ Why).
- **A late ruling applied unverified before the terminal pass**, the
  pass's re-read its only check: accepted at a campaign gate and
  reversed in that spec campaign (§ Why).
- **A late ruling in the terminal pass's further wave**: what two
  controllers did, at the cost of a second full re-read (§ Why).
- **Asking seats to name each finding's class**: it costs every seat on
  every finding and invites inflated scope (2026-11-06). (Basis:
  judgment, accepted by the maintainer.)
- **A bound on what a fix adds, written where the controller authors the
  fix**: under test today's reference did not reproduce, on two of three
  cases, the additions it was to prevent, and the sentence did not move
  the third (§ What a fix adds). It returns with a failure a test
  reproduces, such as one from a controller writing a whole fix list.
  (Basis: measured; judgment, an agent's call to write no rule, accepted
  by the maintainer, 2026-12-03.)
- **The Repeat hits rewrite in branch-review fix waves, by a repeat mark
  in the wave's findings list**: under test today's fix dispatch
  reproduced neither of two recorded failures, and the rule moved no fix
  toward a rewrite (§ Repeat hits). It returns with a failure a test
  reproduces. (Basis: measured; judgment, on the condition the maintainer
  approved beforehand, 2026-12-03.)
- **Redesigning a mechanism from its purpose where special cases have
  gathered on it**, as the answer to a finding there: in six tests on one
  code project, each missing its bar, the redesigns ended with fewer rules
  on most mechanisms and showed no gain from it, making a later change no
  cheaper and usually losing a protection (§ Redesigning where special
  cases gather). It returns with a case or a measurement that shows what
  gathered cases cost. (Basis: measured; judgment, accepted by the
  maintainer.)
- **A stand-in run at fix authoring**, for a fix that adds or re-shapes
  a mechanism no run has shown: rebuilt at round 1's merge of the one
  campaign whose fix had deferred such a probe "to before the plan", all
  five controller runs on today's text planned fresh agents as the
  stand-in before the fix list froze, most citing the brainstorm's
  stand-in clause, which that campaign predates. The two campaigns
  where rounds re-shaped such a mechanism take a fresh look instead
  (`docs/decisions/model-roles-and-effort.md` § A fresh look). It
  returns with a failure a test reproduces. (Basis: measured,
  2026-12-19, five runs scored by hand; judgment, on the condition the
  maintainer approved beforehand, 2026-12-19.)
- **A premise ask quoting its finding's `## Index` claim in every readout
  carrying it**: under test today's reference did not reproduce the
  recorded failure it was to prevent, an ask dropping half of the
  premise it restated (0 of 5, one partial; § Readouts and the trace).
  It returns with a failure a test reproduces. (Basis: measured;
  judgment, on the condition the maintainer approved beforehand,
  2026-12-18.)
- **Quoting the claim of every seat finding an ask turns on**: the first
  case's ask turned on one merged entry of 16 seat findings, none of
  whose claims showed the lean; the seats' verdict lines did. (Basis:
  judgment, the controller's, approved by the maintainer with the
  revised design, 2026-12-18.)
- **Verdict lines from every round an ask's findings come from**: an ask
  carried from an earlier round pulls in that round's seats too, and
  four of five writers under test flagged lines they could not quote.
  Each readout quotes its own round's seats, so a carried ask's earlier
  verdicts stand in the readout that first put it. (Basis: measured,
  for the friction; judgment, the controller's, approved by the
  maintainer, 2026-12-18.)

## Changes

- 2027-01-01: text still failing after its re-check goes to the operator only where a decision, constraint or acceptance criterion rests on it or cutting it would leave its finding unanswered, and is otherwise, while a full read is still to come, deleted or cut to what the evidence shows, with why recorded; because in six campaigns found where one failed no controller raised the ask, each cutting or correcting a detail that decided nothing.
- 2027-01-01: the maintainer accepted writing no redesign rule and stopping its tests, and a ninth test is recorded; because its first stage, on a change in one code project's history that looked to have gone badly for gathered cases, found that the mechanism as it stood took the feature, so no test has yet shown what gathered cases cost.
- 2027-01-01: tests of redesigning a mechanism where special cases gather are recorded, the redesign listed as rejected, with a test of what a fix's search for the same flaw through a whole mechanism finds, adds and breaks; because on one code project six tests of the redesign each missed the bar set beforehand, the redesigns ending with fewer rules on most mechanisms and no gain shown from it, and the wide search added three times the conditions of a narrow fix, nearly all of the difference on one of two mechanisms, while breaking about as much (§ Redesigning where special cases gather). No position changes.
- 2026-12-19: a stand-in run at fix authoring, for a fix that adds or re-shapes a mechanism no run has shown, is listed as rejected; because rebuilt at the merge where a real campaign had deferred such a probe, today's text planned the stand-in in five runs of five.
- 2026-12-18: a round readout carrying a decision ask quotes, before the asks, the first line of the `## Verdict` of each seat of the round that reported, any id in it kept, a phase's close quoting none; because on one code project a readout put the controller's cut of half a design to the operator as the review's finding against two seats' verdicts, and under test the sentence moved such readouts from 4 of 5 to 0 of 5. Three alternatives are listed as rejected: a premise ask quoting its finding's claim, today's reference not reproducing that failure; quoting the claim of every finding an ask turns on, which did not show the lean; and verdict lines from every round an ask reaches, which pulled in rounds a carried ask came from.

- 2026-12-10: a fix list takes a MINOR whose fix corrects or deletes a statement of fact its evidence shows false, wherever the statement sits; because two features' controllers on one code project took such MINORs as recorded departures, every seat of the next panel finding the sentence again, and the branch review's triage, which judges a deferred MINOR by its effect on the code, would leave a false sentence in a shipped spec (§ Small fix lists).
- 2026-12-07: the blind verifier's card takes a pointer to the project's rules for every seat, and its fix list and diff may come as files where too long to paste; because a controller had to add the rules after a card forbidding other input, and a round's diff did not fit a dispatch.
- 2026-12-07: a child's fix list may change its own umbrella entry by a clarification or correction its spec states, as the umbrella record allows, the blind verifier's diff carrying that entry's hunks; because the rule here and the umbrella's lightly held edits read at odds.
- 2026-12-03: a scoped amendment to a passage an earlier amendment or a round's fix list changed takes the Repeat hits rewrite, because four of six borderline corrections after a campaign's close had patched a rule again; the same rewrite for branch-review fix waves was tested and is listed as rejected, today's fix dispatch reproducing neither recorded failure in 20 samples and the rule moving no fix toward a rewrite (§ Repeat hits).

- 2026-12-03: a read of what kind of fix introduced later rounds' findings and a wording test of a bound on what a fix adds are recorded, the bound listed as rejected; because in one code project's campaigns a fix adding a mechanism drew a later finding more often than a fix of any other shape and a patch seldom left the next case uncovered, and under test today's reference did not reproduce the additions the bound was to prevent on two of three cases, the bound changing nothing on the third.
- 2026-12-03: in the plan phase, a ruling arriving after its round closed waits for the phase's close, whose readout names it, and is made before the handoff as a change after the close; because the late-ruling path covered the spec campaign alone, and the same gap there had made three controllers improvise three procedures.
- 2026-12-01: the outcomes of the read of 2026-11-30 are recorded, its scope and limits stated once in § Blind verification: 62 verifier runs, 9 changing the artifact; every late ruling in a spec campaign taking the rulings list or needing none, one list passed by its verifier though it re-shaped a mechanism; 68 recorded readouts against the messages delivered, the shortened record once and the reverse five times; and 39 of 48 later-round MAJORs introduced by a fix wave. No position changes.
- 2026-11-23: the verifier stays, no longer for now, on an agent's recommendation the maintainer accepted; because on 72 runs over 36 features of one code project it repaired unlanded fixes, breakage the wave brought and false claims at little cost, every catch with a full read coming and 60 runs changing nothing. What the same read showed of retired merge conservation, deferred minors and repeat hits is recorded, and changes no position.
- 2026-11-20: only a repair's ask on the rulings list holds no pass; the cap's ask decides whether the campaign goes on and the pass follows its ruling, since the record said the opposite of the skill text, whose cap offers a round or a supersede that voids a pass dispatched before the answer.
- 2026-11-20: the recorded readout is the delivered one word for word, less its trace, the record format no longer calling it compact, and a close is delivered only once a second read's corrections are recorded in it; because in two runs the controller recorded a shortened readout and delivered a fuller one, so the terminal pass audited text the operator had not seen.
- 2026-11-20: in a spec campaign, rulings in hand once the last numbered round's fix list has frozen ride a rulings list of that round, blind-verified as that round's own fix wave with reports `verifier-rulings.md` and `verifier-rulings-recheck.md`, and a later ruling's change waits for the close, which names it; because three controllers met such a ruling with no stated path and improvised three procedures.
- 2026-11-06: a finding hitting a passage an earlier round already fixed takes a rewrite or removal of the passage rather than another clause, adding no capability beyond what the finding requires, because campaigns generated special cases round after round and a wording test moved samples toward one stated rule (§ Repeat hits, with its limits).
- 2026-11-05: the verifier's eight runs since the retirements are recorded, and it stays for now, since they ran only on crucible's own text and the failure it guards against is silent.
- 2026-11-04: the verifier's re-check is a fresh seat writing `verifier-recheck.md`, an untraced hunk is reverted or named under the item needing it, and the spec terminal pass's follow-up wave records a verifier block, since none of the three had a stated path.
- 2026-11-04: a plan's binding content in the fix path is its inter-task contracts and each task's Contract and Acceptance, no longer every required field, matching `crucible:writing-plans` § Deferring detail; so a MINOR against a task's Why or Files no longer enters a fix list as binding.
- 2026-11-04: a seat on another host's findings are each opened and checked against the files before they merge, since one audit found about half such a seat's claims held only partly.
- 2026-11-04: an item the verifier finds not landed or partly landed, and a delta claim the verifier or the controller finds FALSE, take the plan phase's scoped repair in both phases, re-checked by whoever gave the failing verdict, a FALSE claim a decision rests on going to the operator, since the spec campaign had no sanctioned step for either and neither phase one for a FALSE claim.
- 2026-11-03: what binds in a spec is cited at `skills/subagent-driven-development/references/review-terms.md`, the controller's statement of it, since flip-paths keeps only a pointer.
- 2026-11-03: seat ids are no longer unique within a feature, a replacement taking a fresh id, since the stop check matches forecasts by the mechanism they name: a minor loss under the maintainer's compaction mandate.
- 2026-11-03: a `deferred-minor` entry is seeded into the ledger by SDD's Setup, the ledger's only seeding writer, not by the close of the plan phase or the folded campaign (`docs/decisions/records-and-workspace.md`).
- 2026-11-03: the round record's citations point at `skills/redteaming/references/round-record.md`, where § Round record format moved from `formats.md` so that a step reading `formats.md` for the workspace or the feature folder stops loading the round record (`docs/decisions/authoring-crucible.md`).
- 2026-11-03: the trace's decision-ask ids scoped as `formats.md`
  scopes them, to the numbered round records and the plan record.
- 2026-11-02: the readout's trace loses its line for the wave's line
  counts, and the delivered readout its rule against carrying them,
  the right-sizing re-seat they served having become the controller's
  judgment (`docs/decisions/spec-campaign.md`).
- 2026-11-02: fix lists, a plan-phase repair included, take only
  BLOCKER, MAJOR and binding-text MINOR findings; the disposition
  `deferred-minor` is added for the other MINORs, after
  Interfaces & boundaries, deferred-to-implementation and parked in
  precedence, seeded into the ledger's `## Deferred minors` with source
  `Spec` or `Plan`; because the skill text rewrite's audit found fix
  waves the main source of process-introduced defects.
- 2026-11-02: merge conservation retired with `conserve.py`: the round
  record's `conservation:` line and its `unaccounted:` element go, and
  the merge keeps `origins:` and question dispositions; seat ids stay
  unique, now for the stop check; because the skill text rewrite's audit
  found about one trivial catch in about 73 runs.
- 2026-10-26: the blind-verification reason adds a 2026 study of
  anchoring in LLM judges beside the 2023 Chain-of-Verification result,
  whose models are two generations old; the position is unchanged.
- 2026-10-13: blind verification after every wave on the bounded role,
  given the fix list and the diff only, checking delta claims against the
  tracked files they name and handing claims it cannot check to the
  controller.
- 2026-10-13: a ruling for every partly-applied, parked or rejected
  entry, the sub-point check at fix authoring, readouts naming those
  findings in words, and ids and line counts in a record-only trace.
- 2026-10-11: merge from the seat reports' indexes, conservation by token
  presence run as `conserve.py`, the controller stopping where it cannot
  run, and seat ids never reused within a feature.
- 2026-09-30: fix waves applied by the controller; a delegated applier
  declined.
