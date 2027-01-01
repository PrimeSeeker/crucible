# Authoring crucible

## Decision

**Where text goes.** `crucible:writing-skills § Reader cost` holds the
general rules: state each rule once, where its reader acts on it, and
point to it from elsewhere, stating one sentence itself where its reader
would not otherwise load the target; give the action, its observable
signal and at most one clause of why, how the rule was learned going to
the project's decision records; write siblings at one grain, detail
moving to a supporting file or a tool's `--help`. Its § Structure keeps
a `SKILL.md` that a host cuts after compaction under the cut, long step
bodies going to supporting files. `AGENTS.md` ("Where text goes")
names crucible's homes: how a rule was learned (incidents, measurements,
accepted trade-offs) in the decision records, `docs/decisions/`; host
mechanics in the adapter pair; text about crucible's own text in `docs/`;
what a seat does and produces in its template, and the rules seats share
in the shared seat reference,
`skills/subagent-driven-development/references/seat-rules.md`, or, for the sections controllers also read, in `skills/subagent-driven-development/references/review-terms.md`, each
template taking by splice the sections its seat follows
(`docs/decisions/instruments.md`).
`skills/redteaming/references/formats.md` and, for the round directories and the round record, `skills/redteaming/references/round-record.md` hold the shapes of what
controllers and seats write and point at the skills for process rules;
`docs/authoring.md` holds the rules for crucible's authors (anchor
stability, the reference convention, the paired texts).

**What earns a sentence its place.** Crucible's text states the goal and a
few hard limits and leaves the rest to the agent. A sentence stays only
where a capable agent who knows the goal would still go wrong without it: a
fact it cannot see, a guard where its judgment is known to lean, the
operator's authority, a method that helps and is not reached for
unprompted. A rule that blocks the sensible move is cut or widened, never
given a one-case exception (`crucible:writing-skills § Reader cost`). Both model
families are presumed equally capable on average; only a quirk observed in
one earns it text of its own.

**Where each shared rule lives.** A controller skill keeps the steps its
controller takes and the inputs it fills; a seat's rubric and verdicts
live in its template and a card's inputs on its card. The rules every
dispatching controller shares (reading the card rather than the
template, confirming the report file, the shared-tree rules, effort only
on request) live in
`skills/subagent-driven-development/references/dispatch-composition.md`,
and each skill that dispatches instruments carries one line sending its
controller there and to its host's dispatch reference when the skill
starts and after compaction; an umbrella's closing review names both at
its step. Rules every session needs, ad hoc dispatches included
(never predicting an agent's result, naming the model, the form of a
decision ask), live in the router. A rule stated more than once has one
owner text and pointers; three rules are stated on purpose for both
controllers and seats, and `docs/authoring.md` § Paired texts lists
them. Skills stay hand-written: only the seat templates are rendered.

**A `SKILL.md` stays under the compaction line; route procedures and
long step bodies live in references.** Every `SKILL.md` body, the text
after its frontmatter, stays at or under 18,000 characters, held by
`tests/test_skill_size.py`: after compaction Claude Code re-attaches an
invoked skill cut at about 20,000 characters, and a cut copy loses the
steps past the cut (§ Why). A procedure that applies only on some routes
sits in a reference read on demand: redteaming's `plan-phase.md` and
`folded-lane.md`, SDD's `very-small-lane.md`, brainstorming's
`folded-lane-document.md` and `lane-note.md`, and
`skills/redteaming/references/flip-paths.md`, which redteaming and SDD
share. So does a long step body where the line needs it, as in SDD,
redteaming and brainstorming. The skill keeps its spine: the overview
and the steps in order, each with its trigger; the resume and
rehydration rules; the loop bounds; the flow gates; its rationalization
and red-flag tables, where it has them, without rows that only restate
its body (§ Why); and every rule that binds beyond the step whose
section holds it, at every dispatch, resume or fix application. A moved
section keeps its heading with a stub, one paragraph naming the
reference and when to read it in full, so citations of the heading
resolve unchanged and every trigger stays in the re-attached text. What
a stub means is stated once near the top of each skill that has stubs:
"A reference a section names to read in full binds as if written here. Read it when its step comes, unless read since your last compaction; after compaction, re-read the step in progress's reference first." The flip-paths stubs,
the trigger beside each for `skills/brainstorming/references/umbrella-children.md` § Under an umbrella,
redteaming's premise-findings stub and brainstorming's two umbrella stubs keep their own line sending a controller
back after compaction. `tests/skill_corpus.py` reads a skill together
with the references its stubs name, so a test follows text that moved.

**The prose budget.** `tests/prose-budget.txt` holds each skill
directory's word count of hand-edited text: every `*.md` in it but the
templates `tools/instrument_agents.py` renders from their sources, which
the sources already count. `tests/test_prose_budget.py` fails when a
count is above its number or more than 50 words below it. A commit that
grows a skill raises the number and says in its body what the words buy
or what went in exchange; one that shrinks a skill lowers it. Restored
upstream text counts like any other. `TOTAL_CAP` in the same test limits
the sum, one block above the total at its last move, and only the
operator's word moves it (`AGENTS.md`).

**No build history in shipped text.** The implementer, task-reviewer,
re-reviewer and branch-reviewer templates keep build history out of
everything a change ships, code, comments, docs and prompts: plan task
numbers, spec section numbers, feature decision ids, pointers to a
feature's spec or plan, rulings carrying names or dates, wave names, what
was retired when. It belongs in commit messages, the feature folder, and
the project's open items, decision records or changelog, which exist to hold it. That
rule is unconditional; the rest of the templates' comment policy (the
current invariant or hazard, symbols rather than `file:line`, a pointer
to the owning document) is a default under the project's conventions.

**Terminology.** The human is "the operator", defined once in the router
as the person the agent works with, whom inherited upstream text calls
"your human partner"; that text keeps the phrase. A round is a review
pass and a wave a fix plus its verification, so SDD says "fix wave". The
closing pass is the terminal pass everywhere, qualified by phase, and its
follow-up the second read. A campaign is the spec's multi-round review
only; the plan has its plan phase, and slot cards say `{phase}` and
`{phase-dir}`. The folded lane's document is `folded.md`. There is no
glossary file; the reader's glossary is `README.md` § Glossary.

**Descriptions.** A skill's description gives concrete, discriminating
triggers, may say what the skill is for, and never lists the procedure's
steps (`crucible:writing-skills § Descriptions and names`); the router's
Skill Index lines follow it. Codex's `agents/openai.yaml` short
descriptions are presentation, outside the rule.

**writing-skills.** `skills/writing-skills/` holds `SKILL.md`,
`compacting.md`, `graphviz-conventions.dot` and `agents/openai.yaml`. It covers text agents act on (skills, instruction files, rules, prompts and templates, hook-injected text), organized around reader cost: a text's tokens times its reads, for each reader, measured on the written text. A fix revises the sentence that owns the case, restated over its whole class where that covers the case, and keeps the finding's reasons, its failure scenario and what a pointer defines out of the text; a review counts excess as a finding. `compacting.md`, read only when compacting, holds the inventory, one-writer and blind-check procedure and the cut patterns. It sends an author to
each host's own skill creator for scaffolding and evaluations, says where
each host keeps personal skills and which instruction file it reads, and
links each vendor's authoring guidance rather than copying it. It keeps
upstream's "Match the form to the failure", its micro-test method and its
question for an agent that went another way, their measurements
attributed to upstream's wording tests, named in the skill as
superpowers'; crucible's own in the micro-test are the key-first, blind
judgment scoring, where the text goes and what the agent may not learn, and
the control that runs first and is checked against real use
(`crucible:writing-skills` § Micro-test wording first). Its evaluation tells the
evaluated agent nothing false; a dilemma scenario is disclosed as an
evaluation; asking, escalating or arguing the skill is wrong are outcomes
to examine, never failures by definition. It sets no word targets. The
implementer template points its seat at it when a task changes text that
instructs agents; the skill's evaluations stay the controller's.

**How records cite.** Records and `docs/upstream.md` cite crucible's
files by plugin-root path and each other by `docs/decisions/<slug>.md`.
They cite a skill heading as `crucible:<skill> § <heading>`, any heading,
as the skills do; `docs/authoring.md` § Anchor stability lists no skill
heading, and the reference scanner is the guard. In them a bare
`README.md § <heading>` means the root `README.md`; in `skills/` and
`hooks/` it means `hooks/README.md`. An upstream path carries the prefix
`superpowers/` (`superpowers/skills/executing-plans/`), and the upstream
name followed by a colon, its namespace form, is never written: the
retired-namespace check bans it. The reference scanner (`tests/test_references.py`) checks records,
the map and the backlog items as it checks the skills: every crucible path
resolves and every citation's text after `§` begins with a heading of the
cited file, while prefixed upstream paths and URLs are skipped. Backlog
items cite as the records do, and in all three a bare `AGENTS.md` cites the
root file.
`docs/authoring.md` § Reference convention states these rules.

**Line endings.** Every text file is LF: `.gitattributes` sets
`* text=auto eol=lf` and keeps its explicit pins for `*.sh` and
`hooks/session-start`.

**One line per paragraph.** Text under `skills/`, which agents read, holds each paragraph and list item on one line, never hard-wrapped; the rendered templates and agents follow their sources.

## Why

### Where text goes

Redteaming, SDD and requesting-code-review grew from 16.3k words on
2026-08-07 to 41.2k on 2026-10-05, and rewrites cut them to 31.4k by
2026-10-13. Per-commit deltas put most of the growth in new mechanisms,
not in wording, and a detail-level audit of all shipped skill prose on
2026-10-16 found about 11% of it at the wrong level or restated,
restatement the largest category. A rule stated twice drifts: the two
copies of the flip-path procedure had. (Basis: measured.) The placement
rules and their homes in crucible were an agent's proposal the
maintainer agreed to on 2026-10-16. (Basis: judgment, accepted by the
maintainer.)

A read-only placement audit of the tree on 2026-11-02, by four
default-role readers, estimated about 8,000 of the skills' 63,732 words
removable by placement and found about 25 rules whose copies differed
in substance, the statement of what binds the largest restatement,
copied into six seat templates and about eight other sites. (Basis:
measured.) The placement that followed gave each such rule one owner
text: the seat-side clauses one shared reference spliced into the
templates (`docs/decisions/instruments.md` § The splice); the rules every
dispatching controller shares `dispatch-composition.md`, since the
redteaming and execution controllers both act on them and neither reads
the other's skill; the host-neutral dispatch rules and the decision
ask's form the router, which every session loads
(`docs/decisions/runtime-adapters.md`). Where copies disagreed, the text
took the evidently intended version; for the four whose intended
version was not evident, an agent proposed one and the maintainer
accepted it. A reference read on demand is not re-attached after
compaction, so only the skill's own line sends a controller back to it.
The three paired
texts stay paired because controllers and seats act on them at
different sites, and a seat reads no controller's file. An agent's
design, which the maintainer accepted. (Basis: judgment, accepted by the
maintainer.)

Skills are not generated as the templates are. A controller loads
several skills into one context and can follow a pointer; splicing a
shared rule into each skill would put it before the controller once per
skill and grow the `SKILL.md` files that have to fit the compaction
line. An agent's recommendation on the maintainer's question, which the
maintainer accepted. (Basis: judgment, accepted by the maintainer.)

`formats.md` was split by reader on 2026-10-09: a controller acts on the
shapes, a script's rules are read when it refuses, and author rules only
by crucible's authors. On 2026-10-13 eight passages in it that restated a
redteaming rule became pointers, each rule still stated in the skill.
(Basis: judgment, accepted by the maintainer.)

On 2026-11-03 its § Round record format and the per-round directory listing moved into `skills/redteaming/references/round-record.md`, which the redteaming controller reads when its skill starts. Brainstorm read the whole of `formats.md` on every route for the workspace and the feature folder, and about half of its 3,124 words were the round record, which only the spec campaign and the plan phase write: the very-small lane and an approval-only umbrella loaded it for nothing, and every later read of `formats.md` (SDD Setup's provisioning, Finish's open items, a plan's folder resolve) carried it. On a route that runs a spec campaign, the load only moves from brainstorm to the campaign's start. The new file's `##` headings are frozen interfaces like those of `formats.md` (`docs/authoring.md` § Anchor stability). An agent's proposal, on which the maintainer left the call to the agent. (Basis: measured, for the words; judgment, accepted by the maintainer.)

The same day the umbrellas reference split by reader. A child's brainstorm loaded all of it, 2,302 words, though a child acts on its § Children, § Edits, § Marks and § Resuming alone, and a child's execution read `skills/redteaming/references/flip-paths.md` for the step that takes in a binding change at each boundary, a 263-word section. Those four sections and flip-paths' § Under an umbrella moved into `skills/brainstorming/references/umbrella-children.md`, which a stub of its own sends a child's controller to: 1,218 words at the split and 1,333 after its § Marks took in, from SDD's finish, the procedure for a feature with no umbrella line; `skills/brainstorming/references/umbrellas.md`, then 1,381 words, keeps what the umbrella's own controller and the landing that completes it act on. The umbrella's own controller reads both, its load rising by the moved flip-paths section. An agent's proposal, on which the maintainer left the call to the agent. (Basis: measured, for the words; judgment, accepted by the maintainer.)

Then flip-paths' § Premise findings moved into `skills/redteaming/references/premise-asks.md`, then 499 words, with a stub of its own in redteaming that takes the premise trigger the flip-paths stub had carried. Seats raise premise findings at every phase, and a controller handling one loaded all of flip-paths, 1,413 words after the umbrella move, for that section; a flip then read 918; the per-file compaction the same day cut all four files further. The citers of the section, in the skills and the records, point at the new file. An agent's proposal, on which the maintainer left the call to the agent. (Basis: measured, for the words; judgment, accepted by the maintainer.)

### What earns a sentence its place

The maintainer expected, on 2026-12-17, that crucible had "already gone
overboard" with detail and could relax it in places; adding a rule per gap
had not ended the gaps. The branch-review loop was the first text cut by
this test (`docs/decisions/branch-review.md` § Purposes in place of lists).
The case against: a capable agent's judgment has leant before, so a guard
with a recorded lean behind it stays, and a cut is tried on cases that
invite the lean. That both model families are equally capable on average is
the maintainer's presumption. (Basis: the maintainer's expectation, quoted,
and presumption; judgment, the controller's proposal, accepted by the
maintainer.)

### References read on demand

Measured on 2026-10-01 over one project's sessions since 2026-08-25, in
input-equivalent tokens: skill prose resident in controllers was about
5% of their spend (41M of 848M), in
subagents 0.2%, and no skill was loaded twice within a compaction epoch,
so the lever is what a session loads. A route's procedure loaded only on
that route pays whenever the route does not run, and the cheapest lanes
took 14 of 26 features from 2026-09-28 to 2026-10-11. (Basis: measured.)
Claude Code re-attaches an invoked skill after compaction, within a
token budget ("Extend Claude with skills", read 2026-10-20), and names no
file read beside it; hence the re-read. (Basis: external.)

The split was kept on 2026-10-12, with no failure from it on record; the
maintainer left the call to an agent ("Your call"). The flip-path
procedure moved to a shared reference on 2026-10-13: its two copies had
drifted, its triggers stay in both skills' always-loaded stubs, so
noticing one is unchanged, and the two sections fell from 681 words to
197. (Basis: judgment, accepted by the maintainer.)

### The compaction line

The host's documentation ("Extend Claude with skills", read 2026-11-03)
says that after compaction the "first 5,000 tokens" of each invoked
skill are kept, within a "combined budget of 25,000 tokens" filled from
the most recently invoked skill. In a maintainer session that day the
re-attached copies of SDD and redteaming, both at 0.13.0, were cut at
exactly 19,902 characters of header line
(`Base directory for this skill: <path>`) and body without frontmatter,
before a 98-character truncation notice, while their sizes in bytes
differed (20,046 and 20,040); by the tokenizer the two cuts held 6,775
and 6,620 tokens. Upstream's issue #2481 (obra/superpowers) records the
same cut publicly, each copy "cut to exactly 20,000 characters" ending
in the notice, whose 98 characters bring 19,902 to 20,000. The
documented 5,000 tokens are therefore an estimate at four characters a
token, and the cut is about 20,000 characters, counted in characters,
neither bytes nor tokenizer tokens. Three bodies were over it then, as
the test counts them: SDD at 37,482 characters, redteaming at 33,182 and
brainstorming at 20,958. A cut copy of SDD ended inside its disputes
section, before drift, inline mode and Finish; one of redteaming inside
its fix application, before its readout, stop rule and exit. Upstream
met the same failure, a session that lost its fix loop's cap running 18
rounds, and moved always-run sections into references read at their
step. (Basis: measured; external, for the documentation and upstream's
issue.)

The test holds each body at or under 18,000 characters. The margin
covers the header line, which carries the install path, and small
edits; the line holds under bytes too, a body's bytes exceeding its
characters by under 1%. At the measured 2.66 to 3.18 bytes a token the
documented 5,000 tokens would be about 14,500 characters; the measured
cut governs, being what the host does, and a host that moved to the
documented figure would cut copies that the router's line on a skill
that came back cut short still catches. The line and its test were an
agent's proposal, which the maintainer accepted; the reasoning on the
unit was added during the spec's review, on the agent's call. (Basis:
measured; judgment, accepted by the maintainer, for the line and its
test; judgment, an agent's call the maintainer has not ruled on, for
the reasoning on the unit.)

Two other failures leave a controller without the skill's current text. A
skill can fail to come back: the combined budget fills from the most
recently invoked skill, about five skills fit it, and upstream's issue #2481
records a drop. Since 2026-11-05 the router's line names that case too, for a
skill still being worked under, since a controller can see which skills came
back and the line costs nothing until it fires. The same wording stops
re-invoking a cut copy of a skill finished with, which buys nothing: an
agent's call, which the maintainer kept when told of it. This reasoning is
Claude Code's; what a Codex controller sees after compaction is unmeasured,
and where no copy comes back the line fires at every compaction, for the skill
in use. A copy can come back stale:
in sessions that spanned a plugin update, compaction re-attached copies from
the old version's directory (0.13.0 and 0.12.0 under 0.14.0 on 2026-11-03;
0.23.0 under 0.27.0 on 2026-11-05). Only a mid-session update produces it, a
stale copy holds the rules the session was already running, and invoking a
skill loads the current version once the session has reloaded its plugins
(seen on 2026-11-05: 0.28.0 on the first invocation after the reload, which
the host's update message queues), so `docs/dual-runtime.md` says so and no
signal was built. An agent's proposal,
which the maintainer accepted. (Basis: measured, for the sightings; external,
for the budget and upstream's issue; judgment, accepted by the maintainer.)

Long step bodies move into references, as route procedures did, rather
than into skills of their own: a new skill adds to the always-loaded
skill index, spreads the combined re-attach budget over more skills, and
turns a step into a skill invoked by name mid-flow. The spine stays
because upstream's incident was a lost cap, and because a controller
acts on gates and tables before it knows which reference applies. An
agent's proposal, which the maintainer accepted; the list of what the
spine keeps was reworked during the spec's review, on the agent's
calls. (Basis: judgment, accepted by the maintainer, for the move and
the spine; judgment, an agent's call the maintainer has not ruled on,
for the rework of the spine's list.)

The placement of 2026-11-02 kept the rationalization tables whole, as a form writing-skills endorses, cutting only exact duplicates. On 2026-11-03, under the maintainer's mandate to cut prose as far as reasonably achievable, 18 of the 31 rows in finishing, using-git-worktrees, SDD and requesting-code-review went, each restating a rule its skill's body states, with no recorded catch; destructive-action guards and rows resting on recorded evidence stayed (`docs/decisions/worktrees.md`), and the router's Red Flags stayed whole (`docs/decisions/session-start-hook.md`). The loss is minor: a second phrasing of rules the body keeps, none recorded as changing behaviour. An agent's proposal, on which the maintainer left the call to the agent. (Basis: judgment, accepted by the maintainer.)

Stating once per skill what a stub means keeps each stub to its
reference and trigger; the route stubs had restated it, at 29 to 72
words each. After compaction only the reference of the step in progress
is re-read before acting, the others when their step next comes, rather
than all at once. A reference is read when its step first comes, not
before every round as upstream reads its fix loop: it stays in context
until compaction. The flip-paths stubs, the premise-findings stub, which
took over their premise trigger, the umbrella-children trigger beside each flip-paths stub, which took over their umbrella triggers, and brainstorming's umbrella stubs
keep their own line because a flip, a premise ask or a split or binding-change ask in flight belongs to no step, and an
umbrella's rules span a child's whole brainstorm, which has no
rehydration rule. An agent changed the convention during the spec's
review, on a reviewer's question, from the per-stub re-read the
maintainer had accepted, and put it to the maintainer, who left the call
to the agent ("Your call"). (Basis: judgment, accepted by the
maintainer.)

The convention's own text said nothing of a recurring step until 2026-11-03, so a stub whose trigger recurs, such as merging each round's seat reports, read literally sent a controller back to its reference every round; it now says a reference read since the last compaction is not read again. An agent's proposal, on which the maintainer left the call to the agent. (Basis: judgment, accepted by the maintainer.)

Whether controllers do re-read was unmeasured until 2026-11-05. Of the 19 compactions after 0.15.0 in one session on crucible's own repository, 16 run by hand by the maintainer and most falling between features, 2 fell with a moved step in flight. Both times the controller read the reference of the step it next acted on before acting: `finish.md` once, and once the lane's reference and the dispatch references, the maintainer's answer having moved the work from Finish to a wave. Two cases and one controller, counted by that controller from its own transcript: no miss, not yet a habit. (Basis: measured.)

The re-audit of 2026-11-23 (its scope and limits in
`docs/decisions/fix-verification-and-merge.md` § Blind verification) read 43
compactions on a code project, 21 of them the operator's own. No skill came
back cut short: every re-attached copy was whole, the most recently invoked
skill among them, so the router's line never had occasion to fire. A crucible
step was in flight at 22; the controller re-read that step's reference before
acting on it at 18 and not at 4, with no consequence found in what followed.
Of the 19 such compactions followed by a dispatch, both dispatch references
were read first at 12. (Basis: measured, by one reader from the transcripts.)
In one session of that read whole features ran with no skill invoked after
a compaction, and the controller twice announced a skill without invoking
it, working from the re-attached copies and the references it read. On
2026-11-24 the maintainer ruled that nothing changes: the router already
requires the call, so this is a lapse in following a rule that exists. The
controller's proposal. (Basis: judgment, accepted by the maintainer.)

On 2026-11-03 SDD's ledger line forms for leads and `## Questions` moved from its § Setup into `skills/subagent-driven-development/references/setup.md`, read at Setup, though leads and questions are written past that step, at every task and branch-review pass: the texts where they are written restate their forms or lead to that file by citation, so a controller after compaction still finds a form, and the forms no longer ride every re-attach. An agent's proposal, on which the maintainer left the call to the agent. (Basis: judgment, accepted by the maintainer.)

### Resident tokens per route

Resident tokens were counted on 2026-11-03 at `a3db87f`, before the
skill text rewrite, at `d78398c`, before the compaction fit, and at
`4026f6b`, after it, and on 2026-11-05 again at each of those, at
`56e8475`, after the prose compaction, and at `5546425`, the head. For
each route a manifest lists every file a Claude Code controller loads, by
phase, each once, and each file's text went alone to Anthropic's
token-counting endpoint
(`docs/crucible/2026-11-05-reaudit-figures/resident-tokens.md`, with the
script beside it; the manifests sit beside the 2026-11-03 figures in
`docs/crucible/2026-11-03-compaction-fit/` and
`docs/crucible/2026-11-03-prose-compaction/`). Totals, every run, and in
brackets with the files loaded only on an event added (a dispute, drift,
inline work, a flip path, a child of an umbrella, seats dispatched in
parallel):

| Route | `a3db87f` | `d78398c` | `4026f6b` | `56e8475` | `5546425` |
|---|---|---|---|---|---|
| standard | 79,145 (89,679) | 72,172 (82,637) | 70,761 (83,412) | 50,781 (57,733) | 53,256 (60,352) |
| folded | 81,079 (91,613) | 73,542 (84,007) | 72,131 (84,782) | 50,131 (57,083) | 52,659 (59,755) |
| very-small | 59,043 (73,717) | 54,708 (70,045) | 50,295 (67,467) | 32,248 (44,347) | 33,738 (46,100) |
| umbrella campaign | 53,425 (59,437) | 51,916 (57,775) | 52,168 (58,027) | 36,906 (39,747) | 38,604 (41,514) |

Across the rewrite the every-run load fell by 11% on the standard and
folded routes, 15% on the very-small lane and 2% on an umbrella's own
campaign. The compaction fit lowered it by 1,411 tokens on the standard
and folded routes, disputes, drift and inline mode now loading only when
they occur, and by 4,413 on the very-small lane, which no longer loads
the task loop and loads disputes and drift only when they occur; it
raised an umbrella campaign's by 252, and the load with every event's
file by 775 on the standard and folded routes, through the stubs and the headings the
references repeat. The manifests are Claude Code's and say nothing about
Codex, whose host files and tokenizer differ. These figures are the
baseline a later measurement compares with. The
measurement was an agent's proposal, which the maintainer accepted.
(Basis: measured; judgment, accepted by the maintainer.)

The re-count of 2026-11-05 reproduced every earlier every-run total. It
adds, as conditional reads, the two the umbrella's closing review found
omitted: the parallel-agents skill on a parallel campaign, which the text
stopped sending a controller to after `0deefcf`, and the implementer
template on the very-small lane, read for its inline path until the prose
compaction, and from it for a fix wave. Only the bracketed totals move. One such
read stays uncounted: since 2026-11-04 the inline-mode reference also names
that template, so the standard and folded brackets at `5546425` read about
4,800 tokens low for a task implemented inline. From before the rewrite to `5546425` the every-run load fell by 33%
on the standard route, 35% on the folded, 43% on the very-small lane and
28% on an umbrella's own campaign. Since the prose compaction it has grown
by 4.6 to 5.0% on every route, in the two days of features since. The load
conditions are the manifests', not derived again at the head. The head's
references in no manifest are the other host's pair, this host's map,
which the hook's text carries, and the shared seat reference, which
reaches seats by splice. (Basis: measured.)

What seats carry was counted alongside, per dispatch, one of each of the
seven seats: 40,424 tokens (19,672 words) at `a3db87f`, 36,659 (17,879) at
`4026f6b`, 26,988 (13,330) at `56e8475` and 27,340 (13,479) at `5546425`, a
fall of 32%. The first figure adds the shared reference five seats then
read on every dispatch, later spliced into their templates; references a
seat reads only on some runs, and its own inputs, are not counted.
(Basis: measured.)

When a full rewrite of the controller skills was declined on
2026-10-01, a re-open trigger was set: skill prose above about 10% of
controller spend in a later measurement, or a rule change that had to
land in a trimmed router or adapter with no headroom left. The rewrite
it would have reopened ran as the skill text rewrite
(`docs/crucible/2026-11-01-skill-text-rewrite/umbrella.md`), and the
trigger was retired on 2026-11-03. `tests/test_skill_size.py` caps each
`SKILL.md`, and the session-start budget (`tests/test_session_start.py`,
10,000 characters) caps the router and host maps, which covers the
trigger's second clause. The first clause, on prose's share of spend, has
no direct replacement: the total cap (§ The prose budget) limits words, not
that share. An agent's proposal: the maintainer accepted the retirement on
2026-11-03, and left that it stands with no replacement to the agent on
2026-11-05. (Basis: judgment, accepted by the maintainer.)

### The prose budget

From 2026-10-07 a rewrite was to be net-negative in shipped skill prose,
and a feature that added prose named what it removed in exchange or why
nothing could go, citing its diffstat. That governed each change's net and showed no skill's total: one feature
estimated +130 to +200 words and measured +745. A count per skill
directory makes the total visible in every commit. The maintainer, on
2026-10-16: "OK, let's try the ratchet (though I expect it to result in
a series of raises)". (Basis: measured; judgment, accepted by the
maintainer.)

Until 2026-11-02 every `*.md` under a skill directory was hand-edited,
so counting them all counted what an author maintains. From then the
seat templates are rendered from sources beside them with shared
sections spliced in, and counting a rendered template beside its source
would count its text twice, spliced sections once per template that
takes them, and say nothing about what an author maintains. The count
takes each hand-edited file and no rendered template; what a seat
carries at dispatch, the rendered size, is a different measure, reported
beside it where a feature measures it. An agent's proposal, which the
maintainer accepted on a decision ask, reading the skill text rewrite's
"no rule changes, but one" as not covering this authoring check.
(Basis: judgment, accepted by the maintainer.)

The ratchet records growth and refuses none, since a commit raises its own
number: 67 raises and 27 lowers from 0.2.0 to the prose compaction, and the every-run load regrew
4.6 to 5.0% in the two days after the prose compaction. Most of that had
landed by 0.25.0; the three releases after it added 0.2% to the words. From
2026-11-05 `TOTAL_CAP` is the limit a commit may not raise for itself: 47,387
words, 10% over the 43,079 the compaction left, with 45,382 in the skills
when it was set. The test can't stop such a commit; the rule in `AGENTS.md`
and the branch reviewer's check do. The cap sits in the test because agents raise
the lines of `tests/prose-budget.txt` routinely. The compaction's record ranked a per-route token cap first.
Total words came to +5.3% over the same span, and stayed within 1.3 points
of the standard route's every-run load, estimated from characters, at each
release from 0.16.0 to 0.28.0, with no list to keep of what each route
loads; the skill text rewrite's closing review had found two reads missing
from such a list. The cap
can't see text moving from a rarely read file into an every-run one, and
growth outside the every-run load counts toward it: the 0.17.0 rewrite of
`writing-skills` added 1.3% to the words and almost nothing to that load.
An agent's proposal, which the maintainer took over a per-route cap and over
no mechanism at all, with little preference either way, and kept when told of
the 2026-10-07 decline (§ Rejected); the sentence in `AGENTS.md` making excess a review
finding came with it, because that rule otherwise reaches only readers of
`writing-skills`. (Basis: measured; judgment, accepted by the maintainer.)

On 2026-11-28 the maintainer raised the cap by 31 words for a clause in SDD's Finish, a compaction to follow as separate work; it ran on 2026-12-02. The twelve files that had regrown most
since the compaction of 2026-11-03, 14,101 words, went through
`skills/writing-skills/compacting.md` by line edit, keeping every rule,
and gave up 119 words, every cut a reason clause, a pointer or a format
permission their inventories rated support; four of the twelve gave up none. With the two
fixes that had waited on words, one putting 2 in and the other 20,
the skills went from 47,405 words to 47,308: past the floor of 31 net,
303 short of the aim of 400. Text written since 2026-11-03 holds almost
only items a reader needs, so a line edit no longer makes room; room now
comes from retiring rules, from cutting restatements (the pass of
2026-12-04, below) or from the operator's ruling on the cap. The
procedure's 24 inventory and critic runs, 9 blind checks and its writer
took about 3.5 million subagent tokens, most of them cached reads. The
aim, the floor and keeping every rule were an agent's proposal, which the
maintainer accepted; the second six files ran after the first six had
given up 48 words, the maintainer leaving that call to the agent.
(Basis: measured, by the prose budget test's count, for the words, and
from the subagents' usage, for the tokens; judgment, accepted by the
maintainer.)

On 2026-12-04 a pass cut statements whose reader loses nothing without them: a restatement of what the same reader has loaded at that moment, controller text restating a seat's template where the controller does not act on it, and text no reader acts on. Three read-only searches of the whole skill tree, about 820,000 subagent tokens, proposed 137 removals, 2,035 words by their own count; 46 were kept after each passage and the site said to keep its content were read, the rest staying for the reasons `docs/crucible/2026-12-04-duplicate-cuts/cuts.md` lists, such as a second site adding a condition, case or actor, or a repeat at the point of action for a rule with an incident behind it. The 46 took the skills from 47,750 words to 47,068. No rule was retired: `crucible:requesting-code-review`'s one-row rationalization table, which the maintainer had twice kept by raising the cap instead, went as a restatement of the body sentence keeping the diff out of the controller's context. So restatements still make room where a line edit no longer does. `TOTAL_CAP` stays at 47,750 so that the 682 words cut become room under it: an agent's proposal, which the maintainer accepted ("Thanks, agreed"). (Basis: measured, by the prose budget test's count, for the words, and from the subagents' usage, for the tokens; judgment, accepted by the maintainer.)

Until 2026-12-18 passing the cap asked the operator to compact or raise it, and a raise was the size of the fix that could not fit. The room under the cap ran out on 2026-11-28, and from then on most features that grew the skills asked: by 2026-12-18 the cap had moved 32 times from 47,387, 28 raises and 4 lowerings, none refused, to 48,408. Two of the lowerings set it to the skills' total, so the next sentence anyone added asked again. A few dozen words against a compaction, which is separate work, was no choice to weigh; the maintainer: "realistically I'm a rock labeled "Raise" now, and this is unproductive". The two compactions the cap did bring on, of 2026-12-02 and 2026-12-04, answered its coarse signal, regrowth. From 2026-12-18 the cap sits one block of 3,000 words above the skills' total at its last move: a commit that would pass it asks the operator once, to compact first or move it now, and either way it moves to the total then plus the block; a compaction's landing moves it the same way, its go-ahead being the operator's word. The block is about the skills' regrowth over the six weeks the cap had stood: 3,026 words, 1,340 of them in the last two, by the sums of `tests/prose-budget.txt`, so an ask comes every four to six weeks at that rate. The cap moved to 51,408 with this change. An agent's proposal, which the maintainer took over dropping the total cap (§ Rejected): "OK with 1, I guess". The agent first put the block at 1,000 words as six weeks of regrowth, reading the cap's own movement, 1,021 words, as the skills' growth; the branch review caught it, and the maintainer chose 3,000 on the measured rate: "OK with 3000, I guess". (Basis: measured, from the cap's history and the budget file's sums in git, for the counts; judgment, accepted by the maintainer.)

### Build history

On 2026-08-29 the maintainer directed that code comments carry no
execution narrative: comments state current invariants and hazards, and
task and wave history goes to commit messages. On 2026-10-07 the rule
widened to everything a change ships. A feature's spec and plan are
frozen build records, so a comment pointing at one points at history;
decision records and changelogs are exempt because history is their job,
which a branch review found the first wording would have flagged. No
test bans the patterns: a regex list catches shapes, not the habit, and
the rule has to hold in every project crucible runs on, not in
crucible's repository alone. (Basis: the maintainer's preference, for
the 2026-08-29 rule; judgment, accepted by the maintainer, for the
widening and the absent test.)

### Terminology

Agents read terms literally, so one thing gets one name. Converting
"your human partner" in upstream's text would add differences to files
that are otherwise upstream's (`docs/decisions/upstream-skills-kept-close.md`).
The terms date from 2026-10-07 and 2026-10-09; the reader's glossary went
into the README on 2026-10-19. (Basis: judgment, accepted by the
maintainer.)

### Descriptions

Upstream found that "when a description summarizes the skill's workflow,
an agent may follow the description instead of reading the full skill
content": a description saying "code review between tasks" got one
review where the skill's flowchart showed two
(`superpowers/skills/writing-skills/SKILL.md` at v6.2.0). Six
descriptions were cut to their triggers on 2026-10-07. On 2026-10-14 the
rule was relaxed to let a description say what the skill is for:
Anthropic's "Skill authoring best practices" asks for both what a skill
does and when to use it (read 2026-10-20), and the procedure's steps stay
out. (Basis: external, for upstream's finding and Anthropic's guidance;
judgment, accepted by the maintainer.)

### writing-skills

On 2026-10-14 the directory was the largest skill crucible shipped:
14,971 words of markdown, most of it upstream's or a verbatim vendor
copy. Upstream's testing guide told the evaluator to "Make agent believe
it's real work, not a quiz", listed invented pressures, and counted an
agent that "argues skill is wrong" as not bulletproof
(`superpowers/skills/writing-skills/testing-skills-with-subagents.md` at
v6.2.0). Its Iron Law, "NO SKILL WITHOUT A FAILING TEST FIRST", went
unfollowed as written: of three recorded sessions that loaded the skill,
two edited with no baseline run, and the third ran a micro-test with a
no-guidance control, a section the shrink keeps. Its word targets ("Other
skills: <500 words") were exceeded by most of crucible's skills,
redteaming's `SKILL.md` by about ten times. (Basis: measured; external,
for upstream's text.)

An agent recommended shrinking the skill rather than removing it or
rewriting it whole, and the maintainer agreed: "OK, agree with the
recommendation". Of two evaluation rules the agent offered, the
maintainer chose the narrower, disclosing dilemma scenarios only ("I
guess 1"). In SDD's task loop implementer seats write the skill text,
and before 2026-10-14 no template named the skill, so the pointer is in
the implementer's template. (Basis: judgment, accepted by the maintainer.)

On 2026-11-03 the skill was rewritten around reader cost. The prose compaction (`docs/crucible/2026-11-03-prose-compaction/effort.md`) had found crucible's skill text regrown within weeks of each rewrite, with 67 raises and 27 lowers of the prose budget since 0.2.0 and none refused, and ranked new mechanisms, review that counts omissions but never excess, and restatement as its main causes. The maintainer asked whether a light version of that effort's per-file pipeline should become the default, and for the skill to cover all reused prompt-class text. An agent argued against running it on every edit: it works on phrasing, not on the mechanisms behind most growth; it would cost a share of the effort's spend, about 850k tokens a file, mostly cached reads, on every edit; and per-file passes miss rules two files each drop on the strength of the other. It proposed the general rules for writing-skills and left the project-side controls, a measured trigger among them, to the backlog, until the total cap (§ The prose budget). The maintainer accepted, adding that token costs are reliably underestimated before implementation, so a control measures the written text. (Basis: measured, for the budget history; the maintainer's preference, for the estimate; judgment, accepted by the maintainer.)

A micro-test chose the fix rule (`docs/crucible/2026-11-03-writing-skills-reader-cost/microtest/`): fresh agents applied two of the prose compaction's own review findings to the files as they stood before the fix, five runs per arm. Under the skill as it then stood, every run revised the sentence that owned the case, so "replace before adding" had nothing to fix and was not written; the added words were the finding's reasons and a term its pointer already defined, copied into the rule. The recipe that keeps those out took the `setup.md` case from a median of 11 added words (5 to 14) to 5 in all five runs, and the `umbrella-children.md` case from 33 (26 to 36) to 22 (14 to 22); the fixes on record had added 5 and 10. With the rewritten skill as the guidance (at its final text), the `umbrella-children.md` case came to a median of 17 (13 to 22), no run restating the defined term; earlier runs of that arm on the intermediate texts gave medians of 21, 17 and 12, so a five-run median moves by about five words between runs. Two cases, one model, five runs per arm. (Basis: measured.)

On 2026-11-06 the fix rule widened to restate the sentence over its whole class where that covers the case. It had named adding a condition as the one shape of a fix, which pushes a fix toward special cases. It takes no repeat as its trigger, unlike the campaign rule (`docs/decisions/fix-verification-and-merge.md` § Repeat hits): a skill's reader pays for each clause on every read, and "where that covers the case" limits the restatement to a sentence that can carry it. The clause came after the micro-test above and is untested, and a restatement could erode the fewer added words that test measured. (Basis: judgment, accepted by the maintainer.)

The rewrite re-derived `SKILL.md` from a rule inventory of the 1,576-word file, 150 items after a completeness critic's additions: a writer that never read the original worked from the inventory and a brief of the new rules. A blind check against the inventory led to one repair, and a second blind check to a few wording fixes the controller made; the branch review read those, and its findings led to four waves: a fix wave, a cleanup wave, a third fix wave and, on the maintainer's answer past the cap, a fourth. A blind check of the text the last wave left, against the inventory and the rulings, found no item missing or weakened and sixteen dropped by ruling: three retired and thirteen support items. The rulings on items: support items go where the text works without them; three items retire: crucible's own skills directory, which every user paid for, the opening's three kinds of skill, which the four evaluated kinds replace, and the toolkit's claim that prohibitions backfire on a missing element, which nothing supported: the form table names prose reminders as the wrong form there, and upstream's tests covered wrong-shaped output only; and the supporting-file rule, restated in reader-cost terms (a long passage that serves one step or one reader), retires its 100-line threshold, which a file written one paragraph per line no longer measures. `SKILL.md` was capped at its pre-change 3,366 tokens (Anthropic's token count) and came to 3,208; the cap bound this rewrite only. The rewrite reverses the 2026-10-14 rejection of a whole rewrite, whose reason, a 14,971-word skill that was mostly upstream's, no longer held at 1,576 words of crucible's own. (Basis: measured, for the sizes and the checks; judgment, accepted by the maintainer, for the restructure, the cap and the reversal; judgment, an agent's call the maintainer has not ruled on, for the rulings on items.)

On 2026-12-20 a micro-test's scoring came to run against a key written before the first sample returns and, where scoring takes judgment, by a fresh agent scoring blind (GitHub issue #1): at five samples a cell, a scorer's lean of one or two samples decides the result, and the step had asked only for hand-reading, a control and repetitions. The thirty samples of the 2026-12-19 wording test (`docs/decisions/the-spec.md` § Why, The premise), scored by one reader who knew the variants, measured why the outputs need preparing first. They gave the variant away: 29 of 30 wrote their run id into their text, and all 15 samples of the clause variant quoted the clause, against none of the 15 others. Replacing the variant's own text with a placeholder, the stripping the issue proposed, left the placeholder in all 15 clause samples and none of the others; replacing every run of four or more words copied from the whole skill, in both arms, left no literal echo of the clause, and a paraphrase stayed in 2 clause samples and no other. A stand-in of the blind scorer, one fresh agent on the default role given only the key and the thirty outputs stripped that way, each first heading dropped and every run id in the text replaced, under shuffled names, graded each with a quote. It swapped the grades of two rows of one case, which a search for each quote in the file its row named showed; corrected, its hits matched the hand scores exactly, 13 of 15 for the clause and 0 of 15 for the control, at about 208,000 subagent tokens. A scorer swapping rows is on record once before (`docs/decisions/fix-verification-and-merge.md` § Repeat hits), hence the check of each quote. A hit that is the guidance's own wording, such as a report line the variant asks the output to carry, is found by script before the stripping, which would otherwise erase it from the guidance arm alone and tilt the test toward no effect, and its lines are left unstripped for the blind scorer, since whether a line uses the wording or only quotes it is judgment; the branch review raised it, and no test has measured it. The limits: one test, of one project, with an effect so large that the blind and the hand scores could not differ much; one scorer run; one model; and a variant differing from another by fewer than four words escapes the stripping where an output quotes only that fragment. (Basis: measured, 2026-12-20; judgment, for the rule, an agent's proposal accepted by the maintainer, 2026-12-20.)

On 2026-12-22 the compacting procedure's blind check was made blind and widened to the branch (GitHub issues #2 and #3), after one run in which the host loaded the text into an agent told not to open it, and another in which the check passed over a loss. Where the host loads the text by itself, "does not open the original" blinds nobody: from the transcripts of two projects over 14 days (Claude Code 2.1.354 and 2.1.355), every subagent of another type than `Explore` whose start-up record was read held the project's instruction file before it opened anything. `Explore` agents started with none, 55 of 55, but the 4 that opened a file in a worktree gained that worktree's copy, so the rule asks for both the agent type and inputs outside any repository. A checker run that way on two sections of this repository's `AGENTS.md`, 20 inventory items against a rewrite with three planted losses, marked all three and a fourth the author had not noticed; its transcript held no instruction file. The inventory adds to the file as it stands every rule its text has held since the branch's merge base, because a rule an earlier commit of the same branch lost is otherwise in neither text the check compares: in issue #3 a branch reviewer found such a loss after the check had passed. Two earlier wordings named the inventory's sources instead, the merge base's text and then the branch's commits too, and the branch review found each leaving rules out: those the branch had added, then those not yet committed. The wording was not micro-tested: it states facts of the host and an action, which no agent is known to lean against. Limits: one checker run, one model; what a Codex agent starts with is not measured. (Basis: measured, 2026-12-22; judgment, for the rule, an agent's proposal accepted by the maintainer, 2026-12-22.)

On 2027-01-01 a micro-test's agent came to get its text where the real reader has it, with nothing in its context saying what is tested, and a control that stays quiet on a failure real use has shown came to be read as a fault of the setup first. Two tests of 2026-12-31 had given instrument text to agents as a file to read, and a third of 2027-01-01 showed what that hides: one template, card and spec drew the failure from 5 of 6 seats with the template in their system prompt and from none of 6 reading it from a file, against 103 of 140 in real use (`docs/decisions/instruments.md` § Report files). Under the step as it stood, the quiet control read as a failure that does not exist. A control still quiet once the setup is mended does not show that either, since a few samples can miss a failure real use has: the guidance is then written from the recorded failure, its wording called untested. The step does not ask for a rate near the real one, as the open item had proposed: at five or six samples a rate is too coarse to hold a control to. On Claude Code an agent file added to a running session was not offered by the next dispatch, while a headless session given the definition with `--agents` put it in its subagent's system prompt, beside the host's own notes, and, unlike an interactive session, copied no message into it (`docs/decisions/runtime-adapters.md` § What a fresh agent starts with). Run inside the worktree of the change under test, the same command still showed the subagent the branch's name and its commits' subjects, which name the test, and the project's memory index, which can; run outside any repository it showed none of them, hence where the skill says to start it. The wording was not micro-tested: it states facts of the host and an action no agent is known to lean against. Limits: one template, one model, one host, a comparison that changed the agent type with the place, and three headless runs. (Basis: measured; judgment, for the rule, an agent's proposal accepted by the maintainer.)

### How records cite

A record cites by path and heading so that the scanner can fail a
dangling citation. Records point at skill sections more than the skills
point at each other, and a record is edited with the change it records,
so any heading may be cited and the scanner checks that the cited text
begins with one, a limit `docs/authoring.md` § Reference convention states
(words appended to a real heading pass). The skills
had the same freedom only for headings `docs/authoring.md` listed as
frozen, one in all, while they cited 42 others (as counted on
2026-10-27); since the
scanner fails a citation whose heading is gone whether listed or not,
and placement moved enough text that a hand-kept list would lag, the
restriction was retired on 2026-11-02. An agent's proposal, which the
maintainer accepted with the placement design. (Basis: measured, for
the count; judgment, accepted by the maintainer.) Writing
upstream paths with a prefix lets the scanner tell them from crucible's
own paths while it still fails a dangling crucible reference. (Basis:
judgment, accepted by the maintainer, 2026-10-20.)

### Line endings

The SessionStart hook is a bash script, and bash fails on a script with
CRLF line endings. `AGENTS.md` said line endings are LF, but only `*.sh`
and the hook were pinned; upstream also pins `*.md`, `*.json` and other
text types (its `.gitattributes` at v6.2.0), which the port dropped with
no recorded reason. Setting LF for every text file on 2026-10-17 changed
one committed file, in bytes only. (Basis: judgment, accepted by the
maintainer.)

### One line per paragraph

Counted with Anthropic's token-counting endpoint on 2026-11-03, joining the hard wraps of three files cut their tokens by 4 to 5% as raw text (`seat-rules.md` 4,725 to 4,533, `formats.md` 7,684 to 7,316, the implementer agent 6,172 to 5,901) and by 12 to 13% as Claude Code's file reader returns them, each line numbered (5,737 to 5,020, 8,995 to 7,943, 7,361 to 6,406). Every agent read pays it, and a wrap carries nothing a reader needs. An agent's proposal, on which the maintainer left the call to the agent. (Basis: measured; judgment, accepted by the maintainer.)

## Rejected

- **A version line in the session-start text** (2026-11-05), for a controller
  to compare with a re-attached copy's header: it adds a failure path to the
  hook for a case only a mid-session update produces (§ The compaction line).
- **Re-invoking every skill in use at each compaction** (2026-11-05): one rule
  for a cut, dropped or stale copy, but up to about 6,000 tokens per skill on
  top of the copy that came back, at every compaction, where one session of
  the maintainer's had 29.
- **A full rewrite of the controller skills** (2026-10-01): about three
  times the saving of the references at several times the cost, and it
  would reword rules that each came from an incident. The rewrite later
  ran as the skill text rewrite, and its re-open trigger is retired
  (§ Why).
- **Folding the route references back in**: they pay whenever a route
  does not run (§ Why).
- **A total or reduction target** for skills or a rewrite, in bytes or
  words, a size the work must reach: declined on 2026-10-07; the budget is
  a ratchet, not a target, and writing-skills sets none. `TOTAL_CAP` is no
  such target: it is a ceiling on regrowth,
  and passing it asks the maintainer to rule (§ The prose budget). Nor is
  the 18,000-character line: it is a per-skill ceiling the host's cut
  imposes (§ Decision). The cap on writing-skills' `SKILL.md` at its
  2026-11-03 token count bound that one rewrite (§ Why).
- **A per-route token cap**: the prose compaction's first-ranked control,
  passed over for `TOTAL_CAP`, which needs no list of each route's reads
  (§ The prose budget).
- **A raise per fix** (until 2026-12-18): a few dozen words weighed against
  a compaction was no choice, 28 raises and none refused
  (§ The prose budget).
- **Dropping the total cap** (2026-12-18): the per-skill counts refuse no
  growth, and the cap's regrowth signal brought on both compactions
  (§ The prose budget).
- **A per-feature prose diffstat**: replaced by the budget file's diff.
- **A standing ban test, or a contributor rules file, for build
  history** (§ Why).
- **A test pinning description wording**: it would pin prose
  (`docs/decisions/crucible-suite.md`).
- **Removing writing-skills** (§ Why).
- **A compaction pass on every edit** (2026-11-03): it works on phrasing, not on the mechanisms behind most growth, at a share of a whole compaction's cost each time (§ Why).
- **Generating skill text** as the seat templates are generated: a
  shared rule spliced into each skill would reach a controller once per
  skill it loads (§ Why).
- **Evaluation that tells the agent anything false**, and with it
  upstream's pressure fixtures; also **announcing every evaluation run**,
  the wider option the maintainer did not take.
- **Copying vendor guidance** into the skill: linked instead.

## What a project may change

The comment policy beyond the build-history rule yields to a project's
own conventions. A project's instruction files outrank every skill rule,
the build-history rule included (`skills/using-crucible/SKILL.md`).

## Changes

- 2027-01-01: a micro-test places its text where the real reader has it and lets nothing in the agent's context say what is tested; its control runs first, and one quiet on a failure real use has shown faults the setup first and, still quiet once that is mended, leaves the guidance to be written from the recorded failure, its wording called untested; because installed instruments showed a failure that general-purpose agents reading the same template from a file did not (§ writing-skills).
- 2026-12-22: compacting's inventory adds to the file as it stands every rule its text has held since the branch's merge base, deliberate changes marked, and where the host loads the text by itself a writer or checker who must not see it runs outside any repository as an agent that starts without instruction files, or the owner is told the check was not blind; because the blind check could hold the original unopened, and could not miss a rule an earlier commit of the branch had lost (§ writing-skills).
- 2026-12-20: a micro-test scores against a key written before the first sample returns, naming no variant, and judgment, a flagged match's included, is scored blind by a fresh agent on shuffled outputs under neutral names, every four-word run quoted from any arm's skill or template replaced in every arm, lines a script finds carrying a hit that is the guidance's own wording left unstripped for the scorer, each grade quoting its line and each quote checked against its row; because the outputs of a recorded test named and quoted their variant, stripping the variant's text alone left a placeholder marking it, and a stand-in blind scorer swapped two rows that a search for its quotes caught.
- 2026-12-18: `TOTAL_CAP` moves in blocks: it sits 3,000 words above the skills' total at its last move, about six weeks of regrowth; a commit that would pass it asks the operator once whether to compact first or move it now, either way to the total then plus 3,000, and a compaction's landing moves it the same way, its go-ahead being the operator's word; it is 51,408 on the maintainer's ruling. The list of single raises is cut to its count. Because a raise per fix, 28 since 2026-11-05 and none refused, was no choice the maintainer could weigh, and lowering the cap to the total made the next added sentence ask again.
- 2026-12-17: `TOTAL_CAP` is 48,304, lowered by 62 words on the maintainer's ruling; because the purpose-over-letter change left 48,302 words in the skills, and the same 2 words of room stay under it.
- 2026-12-17: a sentence earns its place only where a capable agent who knows the goal would still go wrong without it, and a rule that blocks the sensible move is cut or widened, never given an exception; because adding a rule per gap had not ended the gaps, and lists of exceptions blocked sensible moves (§ What earns a sentence its place).
- 2026-12-08: the reference scanner also checks the backlog items, which cite as the records do, and a bare `AGENTS.md` in the records, the map or the backlog cites the root file; because backlog items cite skill and record headings that move, and a stale one was caught only by a reader (the first run found one).
- 2026-12-04: the pass cutting duplicates and other superfluous text is recorded: 46 removals of the 137 three searches proposed took the skills from 47,750 words to 47,068, no rule retired, and `TOTAL_CAP` stays at 47,750 on the maintainer's ruling; because the skills stood at the cap, and room can still come from restatements, not only from retiring rules or raising the cap.
- 2026-12-03: `TOTAL_CAP` is 47,750, raised by 62 words on the maintainer's ruling for the Repeat hits rewrite in a scoped amendment and the wave a change adopted from a fresh look opens (`docs/decisions/fix-verification-and-merge.md` § Repeat hits; `docs/decisions/branch-review.md` § Changes that ride a wave); because the skills stood at the cap.
- 2026-12-03: `TOTAL_CAP` is 47,688, raised by 143 words on the maintainer's ruling for setting an earlier campaign's records aside (`docs/decisions/records-and-workspace.md` § The workspace), the maintainer again choosing the raise over retiring `crucible:requesting-code-review`'s one-row rationalization table, its redundancy left to separate work; because the skills stood at the cap. The same commit records the three raises below, which landed without their lines.
- 2026-12-03: `TOTAL_CAP` is 47,545, raised by 27 words on the maintainer's ruling for the lane re-review's focused tests (`docs/decisions/routes.md`); because the skills stood at the cap.
- 2026-12-02: `TOTAL_CAP` is 47,518, raised by 2 words on the maintainer's ruling for the branch review cleanup wave's "states or assumes" in brainstorming; because the skills stood at the cap.
- 2026-12-02: `TOTAL_CAP` is 47,516, raised by 47 words on the maintainer's ruling for the criterion in brainstorming's incoming-document line (`docs/decisions/brainstorming-first.md`); because the skills stood 2 words under the cap and the criterion took 49.
- 2026-12-02: `TOTAL_CAP` is 47,469, raised by 70 words on the maintainer's ruling for the very-small lane's re-review passage (`docs/decisions/routes.md` § The very-small lane), the maintainer choosing the raise over retiring `crucible:requesting-code-review`'s one-row rationalization table; because the skills stood at the cap and the passage and its card took 70.
- 2026-12-02: `TOTAL_CAP` is 47,399, raised by 12 words on the maintainer's ruling for brainstorming's purpose question (the v7.0.2 review); because the skills stood 4 words under the cap and the question took 16, and the shorter wording would have dropped "offering no options", the clause against the menus seen in the 0.38 runs.
- 2026-12-02: `TOTAL_CAP` is 47,387 again, on the maintainer's ruling at the compaction's landing; because the compaction the 31-word raise was given against has run, leaving 47,308 words in the skills.
- 2026-12-02: the compaction the cap's raise left owed is recorded: a line edit of the twelve most regrown files, every rule kept, cut 119 words, and with two waiting fixes the skills went from 47,405 to 47,308 words, short of the aim of 400 net; so room for new text now comes from retiring rules or the operator's ruling on the cap, not from a line edit. No position changes.
- 2026-11-28: `TOTAL_CAP` is 47,418, raised by 31 words on the maintainer's ruling for a clause in SDD's Finish, the compaction left to separate work; because the skills stood 13 words under the cap and the clause took 31.
- 2026-11-24: features run after a compaction with no skill invoked again, and skills announced without the call, take no new rule, on the maintainer's ruling: the router already requires the call. No position changes.
- 2026-11-23: the compaction re-read is measured on a code project: in 43 compactions no skill came back cut short, and at 18 of the 22 with a step in flight the controller re-read that step's reference before acting, the 4 others showing no consequence. No position changes.
- 2026-11-06: a fix to agent-read text restates the sentence over its whole class where that covers the case, no longer only adding a condition; because adding a condition was the one shape the rule named, which pushes a fix toward special cases.
- 2026-11-05: an umbrella's closing review names the dispatch composition and the host's dispatch reference at its step, and the one-line pointer is stated of skills that dispatch instruments; because a check of the records found the closing review had no line sending its controller to the host's reference.
- 2026-11-05: a total word cap on the skills, 10% over the prose compaction's count, moved only by the operator, because the per-skill budget refuses no growth; total words chosen over a per-route token cap, since they gave nearly the same signal with no list of each route's reads to keep. The rejection of a total target now covers a size the work must reach, since the cap is a ceiling the maintainer rules on. Excess is a review finding on this repository (`AGENTS.md`), since that rule otherwise reaches only readers of `writing-skills`.
- 2026-11-05: the router's compaction line also names a skill still being worked under that did not come back, and no longer one finished with that came back cut, since re-invoking a finished skill buys nothing; a stale copy gets the upgrade docs' sentence and no signal, a version line and re-invoking at every compaction being rejected, since only a mid-session update produces it and it holds the rules the session was already running.
- 2026-11-05: resident tokens re-counted to the head with the two reads the closing review found omitted, what seats carry counted beside them, and the compaction re-read measured for the first time, as the skill text rewrite's re-audit asked; its transcript half waits for features on real code (its backlog item, since deleted).
- 2026-11-05: the build-history rule's list names open items in the project's home (`docs/decisions/branch-review.md`).
- 2026-11-05: the re-open trigger's retirement no longer says the prose budget holds growth, since it records growth and refuses none; the retirement stands, the maintainer leaving that call to the agent once told its first clause has no replacement. Compaction's loop ends only with no rule-adding addition left unruled, since a clean check otherwise shipped one unruled. A micro-test's sample on a realistic task needs no announcement, since it is told nothing false.
- 2026-11-03: writing-skills covers text agents act on and is organized around reader cost, with a micro-tested fix rule, excess as a review finding and `compacting.md` for compaction; its supporting-file rule is stated in reader-cost terms; a compaction pass on every edit is rejected; it was rewritten whole from a rule inventory, reversing the 2026-10-14 rejection of a whole rewrite, its `SKILL.md` capped at its prior token count for that rewrite only; because the maintainer asked it to carry what the prose compaction learned about creep and to cover all reused prompt-class text.
- 2026-11-03: the split files' word counts are dated to the moves, since the per-file compaction cut those files further.
- 2026-11-03: text under `skills/` holds each paragraph and list item on one line, because a hard wrap cost 4 to 5% of a file's tokens raw and 12 to 13% with the line numbers a file reader adds.
- 2026-11-03: a skill's rationalization table drops rows that only restate its body, the router's Red Flags kept whole, revisiting the placement's whole-table keep: a minor loss under the maintainer's compaction mandate, each row cut having restated a body rule with no recorded catch.
- 2026-11-03: SDD's ledger line forms for leads and `## Questions` sit in its setup reference, an exception to the spine's rules that bind beyond their step; because the texts where leads and questions are written restate the forms or cite that file, and the forms no longer ride every re-attach.
- 2026-11-03: the flip-paths stubs in redteaming and SDD send a feature's controller to `skills/brainstorming/references/umbrella-children.md` § Under an umbrella before it raises a late split or a binding change and before its first boundary check for a landed one, and back after compaction; because the umbrella split left that section cited there without the read and re-read that flip-paths' stub had given it. The umbrella split's word count for `umbrella-children.md` also states its size after § Marks took in the no-line procedure.
- 2026-11-03: the premise-finding route has a reference of its own, `skills/redteaming/references/premise-asks.md`, with a redteaming stub that keeps the re-read line the flip-paths stub gave it; because a controller handling a premise finding loaded all of flip-paths for one section.
- 2026-11-03: brainstorming has two umbrella stubs, `skills/brainstorming/references/umbrellas.md` for the umbrella's own controller and `skills/brainstorming/references/umbrella-children.md` for a child's, which also holds flip-paths' raising and receiving steps; because a child loaded the whole umbrellas reference, and flip-paths for one section, to act on the children's side alone.
- 2026-11-03: the round record's shapes have a home of their own, `skills/redteaming/references/round-record.md`, its `##` headings frozen as `formats.md`'s are; because every route loaded all of `formats.md` at brainstorm for the workspace and the feature folder, about half of it a round record only the spec campaign and the plan phase write.
- 2026-11-03: the rules seats share have a second home, `skills/subagent-driven-development/references/review-terms.md`, for the sections controllers also read; because § The arrangement questions, § Finding scope and § Suite bound moved there from the shared seat reference (`docs/decisions/instruments.md`).
- 2026-11-03: the stub convention's statement shortened, and it says a reference read since the last compaction is not read again when its step recurs: what this record's reasoning already held, now in the text a controller reads.
- 2026-11-03: resident tokens re-counted after the compaction fit's
  branch-review fixes, which lowered SDD's every-run load by 4 tokens.
- 2026-11-03: the compaction fit's basis tags name the agent's calls the
  maintainer has not ruled on, and the very-small lane's token saving is
  attributed to the files it no longer loads, both misstated when added.
- 2026-11-03: resident tokens per route counted before the skill text
  rewrite, before the compaction fit and after it, as the baseline a
  later measurement compares with; the full-rewrite re-open trigger
  retired, since the rewrite ran as the skill text rewrite and growth is
  held by the prose budget, the size test and the session-start budget.
- 2026-11-03: every `SKILL.md` body at or under 18,000 characters, held
  by a test, since the host re-attaches a skill cut at about 20,000
  characters after compaction; long step bodies move into references as
  route procedures do, the spine staying; what a stub means stated once
  per skill, and after compaction only the reference of the step in
  progress re-read before acting; the byte-or-word-target rejection
  narrowed to totals and reductions.
- 2026-11-03: the cross-skill citation count is dated as counted, not as
  filed: the filing date is not known.
- 2026-11-03: placement of shared rules, so that each rule has one owner
  and its copies stop drifting: seat rules in the shared seat reference,
  spliced into the templates; controller-shared dispatch rules in
  `dispatch-composition.md`; host-neutral dispatch rules and the
  decision ask in the router; the paired texts listed in
  `docs/authoring.md`; skill text not generated; any skill heading
  citable from a skill, the frozen list having lagged the citations.
- 2026-11-02: the prose budget counts hand-edited text, every `*.md` of
  a skill but the templates the generator renders, since a rendered
  template beside its source would count its text twice.
- 2026-10-20: records cite skill headings as
  `crucible:<skill> § <heading>`, a bare `README.md` citation as the
  root README, and upstream paths with the `superpowers/` prefix; the
  reference scanner checks records and the map.
- 2026-10-20: one owner text per rule, where its reader acts; how a rule
  was learned in the decision records; `formats.md` for shapes,
  `docs/authoring.md` for author rules, one shared seat reference once
  one exists.
- 2026-10-19: one name per thing: the operator, round and wave, the
  terminal pass and second read, campaign and plan phase; the glossary
  in the README.
- 2026-10-17: LF for every text file.
- 2026-10-16: a word-count budget per skill directory, raised with a
  reason in the commit that grows it, in place of the per-feature
  diffstat.
- 2026-10-14: descriptions give triggers, may say what the skill is for,
  and never list the procedure.
- 2026-10-14: writing-skills shrunk to the hosts' tooling, upstream's
  form-to-failure and micro-test sections and honest evaluation, with an
  implementer pointer.
- 2026-10-13: route-conditional procedures in references read on demand
  behind always-loaded stubs, the flip paths in one shared reference.
- 2026-10-07: no build history in anything a change ships; comments
  state invariants and cite symbols, under the project's conventions.
