# Instruments

## Decision

**Seven instruments, generated as agents.** Seven templated seats are
instruments: the redteam seat, the blind verifier, the terminal pass, the
implementer, the task reviewer, the re-reviewer and the branch reviewer
(`INSTRUMENTS` in `tools/instrument_agents.py`). Each has a template and
a sibling slot card (`<template>.slots.md`) holding every dispatch-time
slot with its fill rule, its selectors and what its dispatch takes beyond the dispatch composition, or `none`; a card is dispatched as a fresh seat of the instrument its title names. A
passage the card does not select is inert: neither performed, attested
nor mentioned. The redteam seat's over-subtraction guard and its pre-pass duties are not in its template: the controller fills them into that seat's lens slot from `skills/redteaming/references/panels.md`. The template is rendered from a hand-edited source beside
it (`seat-prompt.source.md` for `seat-prompt.md`), the one home of the
seat's own text: the generator splices in each section of the shared
references the source names by its heading, and writes the template at
the path every host reads. The shared references are the shared seat
reference
(`skills/subagent-driven-development/references/seat-rules.md`) and the review terms (`skills/subagent-driven-development/references/review-terms.md`), which hold the sections controllers read: § What binds in a spec (controllers only), the arrangement-question sections, § Finding scope and § Suite bound; a heading names one section across the two. For Claude Code it renders each template into
`agents/<name>.md`, filling only the runtime name. Templates and agents
are committed and never edited by hand, and the suite runs the
generator's check mode; the splice's rules are in the generator's
docstring. An agent's frontmatter carries a name, a description and a
default model alias, and a deny list of the host's artifact tools, with no allow-list. On Claude Code a dispatch names `crucible:<name>` and its model and sends the card's filled `## Slots` and `## Selectors` as the whole prompt; on Codex and the Antigravity CLI, and on Claude Code where the agent is not offered, the controller sends those two sections under one opening line naming the template's absolute path under the plugin root, which the seat reads in full before anything else, and the runtime the template's runtime slot stands for; the controller neither reads nor fills the template. The card's title and `## Dispatch` stay with the controller
(`skills/subagent-driven-development/references/dispatch-composition.md` § Filling a card;
`skills/using-crucible/references/claude-code-dispatch.md`,
`skills/using-crucible/references/codex-dispatch.md`).

**One dispatch composition.** Every fresh seat, whether an instrument, a
template-path dispatch or a controller-composed dispatch no template
serves (the round-0 pre-pass, the adjudicator, the snapshot-blessing
agent, a fresh look), carries the same seven items, stated once and runtime-neutral in
`skills/subagent-driven-development/references/dispatch-composition.md`:
the worktree path, the input paths, the runtime name, the pointer to the
binding content with a one-line mandate, the report path and return
contract, the instruction never to touch another checkout, and the
no-delegation instruction. Its § Models and effort holds the rules every
dispatch shares (`docs/decisions/model-roles-and-effort.md`). The skills
that dispatch point at it and state only where a seat departs from it. A
seat gets the runtime name and no adapter text, and never re-runs the
router.

**Seats start no agents of their own,** unless delegation is explicitly
part of the assignment: the composition's seventh item, and a line in
every template.

**Report files.** Every instrument writes its own report file, a write
its template says overrides a host rule against report files
(`skills/subagent-driven-development/references/seat-rules.md` § Report
file), but for the branch reviewer in standalone mode,
which returns its report as its final message; and if the host refuses the write it returns the
report as text and says so. A seat the controller composes itself is
given the same passage, copied into its dispatch
(`skills/subagent-driven-development/references/dispatch-composition.md`,
item 5). Review seats and the adjudicator write under
the feature workspace's `sdd/reports/` and `sdd/branch-review/`
(`crucible:subagent-driven-development § Finish`). When a seat that owes a
report returns, the controller confirms the file is on disk, an
appended one holding that seat's section, since an earlier seat's file
would pass otherwise; if it is missing and no refusal was reported, it resumes the seat once; if it is
still missing, or the write was refused, it persists the latest full
return unchanged under a first line saying the controller saved it and
why, appending it to an appended report, since a whole-file save would
destroy the earlier sections (`skills/redteaming/references/formats.md` § Feature workspace root
and layout). Report names stay clear of Claude Code's subagent write
filter, which `tests/test_report_filenames.py` checks for every card.

**The plugin root.** The implementer's, task reviewer's, re-reviewer's
and branch reviewer's cards carry `[PLUGIN_ROOT]`, filled with the
plugin root the controller read the card from. Through it the
implementer reads systematic-debugging, `writing-good-tests.md` and
writing-skills, and the reviewers read `writing-good-tests.md`, in any
repository. No templated seat reads a shared reference,
`skills/subagent-driven-development/references/seat-rules.md` or
`skills/subagent-driven-development/references/review-terms.md`, but the branch reviewer on the very-small lane (below), so the
redteam seat's and the terminal pass's cards carry no plugin root: each
template takes by splice the sections its seat follows, as its source
names them, among them what a seat may raise beyond a defect in the work
(`docs/decisions/evidence-and-findings.md`) and the arrangement
questions (`docs/decisions/routes.md`). A section reaches only seats
that follow every rule in it; a rule some of its takers lack stays in
the templates that carry it or takes a section of its own, so sharing
adds no rule to a seat. The redteam seat takes § The goal check only
where its card's `goal-check` selector is on, set for each seat of a
spec campaign's round 1, or of the round a degraded one hands it on to,
and the branch reviewer only where its card's `lane` selector is
`very-small`, with its `### Goal Check` report section
(`docs/decisions/evidence-and-findings.md`).
The branch reviewer reads § The arrangement questions only where that selector is `very-small`, and not by splice: the passage under Binding Content that selector keys is a one-line pointer to the lane text, `skills/requesting-code-review/very-small-lane-review.md`, which says what binds on the lane and what the section serves there, the lane's upgrade hatch, keyed on a reviewer's finding or question, and to the section in the review terms, both read through the plugin root. An umbrella's closing-review seats, composed by the controller, take
§ Premise findings, § Binding items and unrecorded choices, § Questions
and § Location (`skills/brainstorming/references/umbrellas.md`).
The arrangement questions are three sections: § The arrangement questions, the overturn question and "overdetermined", which the redteam seat and the terminal pass take and the branch reviewer reads on the very-small lane; § An umbrella's overturn question, which the redteam seat and the terminal pass take; and § The mark's criterion, which no seat takes: plan authors read it (`crucible:writing-plans` § Per-task structure). § What binds defines what binds for every seat that reads binding content, and § Binding changes, the grading of an artifact or a range against it, goes to the task reviewer, the re-reviewer, the branch reviewer, the redteam seat and the terminal pass, and by copy the adjudicator, not the implementer; the controllers' own statement of what binds is `skills/subagent-driven-development/references/review-terms.md` § What binds in a spec, which no template takes. The task reviewer, which raises no premise finding, takes no § Premise findings: its template says in one line that a premise doubt is a question. Three sections hold what several templates once copied: § Selected passages, taken by every template whose card has selectors; § Runtime, by all seven, each keeping its runtime slot and plugin-file list beside the include; and § Campaign exhaust, by the implementer and the three reviewers. A read-only seat's scratch directory reaches it through its card's scratch slot, which the controller fills as `skills/subagent-driven-development/references/dispatch-composition.md` § Filling a card states.

**The terminal pass's card** also carries `{decision-record-path}`: in
the spec phase the brainstorm decision record, which its decision-record
check reads, and `none` in the plan phase
(`docs/decisions/terminal-pass.md`).

## Why

### Instrument agents

Until 2026-09-30 every templated dispatch was composed by hand: the
controller read the template, filled its slots and pasted the whole into
the dispatch, a copy of the runtime adapter included. A token-cost audit
of crucible's runs (2026-09-27) counted 1,195 dispatch prompts at a
median of 10.8K characters and 1,554 controller reads of crucible's skill
files, all held in the controller's context, and put the controller's
main thread at 27% of the window's spend. An agent per template sends
only the slot values. It raised the always-on session cost from about 721
to about 1,113 tokens (`claude plugin details`, Claude Code 2.1.285), and
one live dispatch passed all four of its smoke criteria. (Basis:
measured; judgment, accepted by the maintainer, for the design.)

The agents are generated so that a seat's text keeps one home; the check
mode catches a stale agent at build time. They carry no adapter
text since 2026-10-07: the generator had spliced the whole Claude Code
adapter into all seven, 27.9% to 46.0% of each file, while a seat's work
is fixed by its template and the host already tells a seat its tools. The
seven files went from 99,549 to 66,378 bytes, and the contract that every
seat held the controller's identical adapter block had lost its digest
and could not be checked anyway. That a template-path Codex seat finds
and reads a named crucible skill on its own was then unverified; a run on
codex-cli 0.162.1 (2026-10-15) saw one do it. (Basis: measured; judgment,
accepted by the maintainer.)

Codex keeps the template path because a plugin cannot ship Codex agent
roles: a probe on codex-cli 0.157.1 (2026-09-28) loaded roles from the
Codex home, a trusted project and the config, and never from a plugin, in
any of three forms (a manifest `agents` key, a bare `agents/` directory, a manifest `subagents` key). (Basis: measured.)

On 2026-11-03 the seat on the template path came to read its template itself: the controller sends the card's filled Slots and Selectors under one opening line naming the template's absolute path under the plugin root, to be read in full before anything else, and the runtime the template's runtime slot stands for. Until then the controller read and filled each template and sent it whole, so a Codex controller held every template it dispatched, about 800 to 3,750 rendered words each, across some 30 dispatches in a standard run, by an agent's count. Two probes the same day, each a fresh `codex exec` session handed a filled card whose first line named the template's path, one a redteam seat on a lane note and one a task reviewer on a real commit range with a reconstructed implementer report, both read the template and wrote its report shape exactly: the seat its verdict and overturn line, index, findings and questions; the task reviewer its four verdicts, questions and assessment. That is one probe per family, the branch reviewer's not among them, and `codex exec` is not `spawn_agent` under a Codex controller. On 2026-11-06 a Codex controller's `spawn_agent` started a branch reviewer on a docs-only lane: the seat's first command named its template and its report has the template's shape. That is one seat; no other instrument has run this way. A seat that skipped the read would run without its instructions, and its report would lack the template's sections; neither has been observed. Should a Codex release load plugin-shipped roles, an agent per instrument, as on Claude Code, would remove the dependence on that read. The change also retires installing crucible's roles into the user's Codex configuration, which had waited on a cost audit of Codex controllers: the saving it was for is taken without writing into the user's configuration. (Basis: measured, for the probes; judgment, an agent's call under the maintainer's authorization for the compaction.)

From 2026-10-13 the shared preamble of the three campaign templates
stayed as three copies: on Codex the controller filled a template itself,
and an include would have added a resolution step there. (Basis:
judgment, accepted by the maintainer.) The splice removes that objection
(§ The splice).

On 2026-11-03 a seat's share of its card narrowed to the filled Slots and Selectors. The title and the Dispatch section (the operation, the model, the host's description and the blind verifier's blind-by-design rule) are the controller's parameters, which no template or shared section reads, yet every dispatch sent them to the seat: 35 to 80 words a card, by an agent's count. An agent's proposal, on which the maintainer left the call to the agent. (Basis: judgment, accepted by the maintainer.)

### The splice

On 2026-11-02 the seat templates gained hand-edited sources and a
build-time splice. The clauses every seat, or every review seat,
follows were copied into the seven templates, and the copies drifted; a
shared reference each seat reads at startup gives them one home, but a
seat that skipped the read would lose the rules it carries, and nothing
measures how often that happens. Spliced at build time, the shared text
reaches each seat inside its own text, and each seat gets only the
sections its source names. The rendered template sits at the path every
host's dispatch already reads, so Codex resolves nothing and the
template-path dispatch is unchanged. The cost: while a controller filled a template itself (Codex, and Claude Code's fallback path), each dispatch carried the spliced sections in full; since 2026-11-03 the seat reads them from the template (§ Instrument agents). The idea of generating the text
rather than having seats read it was the maintainer's; the mechanism an
agent's design, which the maintainer accepted. (Basis: the maintainer's
preference, for generating the text; judgment, accepted by the
maintainer, for the mechanism.)

The generator stays standard-library Python: it fills one slot and
splices named sections. A template engine (Jinja2) is to be adopted once
it needs conditionals or loops, or card filling moves into a script;
dev-time dependencies are acceptable to the maintainer, so a dependency
is no bar then. An agent's proposal, which the maintainer accepted, and
reconfirmed after saying such dependencies were acceptable. (Basis:
judgment, accepted by the maintainer.)

Instrument agents carry no `tools` allow-list: a reviewer needs to write,
and correct, its own report file, so read-only stays a conduct rule in
the template (2026-09-28). (Basis: judgment, accepted by the maintainer.)

Their `disallowedTools` denies the host's four artifact tools
(`DISALLOWED` in `tools/instrument_agents.py`). Between 2026-10-16 and
2026-11-23, on crucible's own runs and one code project's, eight review
agents (six branch reviewers, two re-reviewers) called the artifact tool's
publish call with edits to change their own report file, by a search of
the seats' transcripts: on 2026-10-18 the call published a branch
reviewer's report, and the host's permission check refused the other
seven. Asked, the 2026-11-23 seat said it wanted to batch several replacements, that
the tool's description presents the call as file editing, and that an
instruction in its context forbidding subagents to publish was not in mind
when it chose. A prose ban had not stopped the call; a deny list removes
it and leaves every other tool. It reaches only the generated agents:
template-path and controller-composed seats keep the tools
(`docs/backlog/seat-artifact-tools.md`). An agent whose deny list names
tools absent from the session still launches (Claude Code 2.1.330, a
project agent). On 2026-12-02 (Claude Code 2.1.334) the generated
branch-reviewer and re-reviewer launched with the list, the session's
agent list showing each instrument's tools as all but the four artifact
tools; whether the host refuses such a call from one was not tested. On
2027-01-01 (2.1.358), in a session whose artifact tools came from an MCP
server under names the list does not hold, an instrument asked for its tools
listed none of them, and a general-purpose agent listed them all; what kept
them from the instrument was not established. The list adds a
difference between hosts only in the Claude Code agent files, which Codex
does not read; no skill text changes. An agent's proposal, which the
maintainer accepted, noting the divergence. (Basis: measured, for the
incidents and the launch; judgment, accepted by the maintainer.)

On 2026-11-03 two of the redteam seat's passages left its template. An agent carries every selector-keyed passage, selected or not, so the over-subtraction guard with its report item, which only a right-sizing seat takes, and the ownership closure, set census and worksheet, which only the plan phase's pre-pass takes, reached every redteam seat: 276 words, by an agent's count, about 1,650 a mid-size run. They became lens text the controller fills into those two seats' lens slot from the panels reference, and the card's `right-sizing` and `worksheet` selectors went; the plan phase and the folded lane, which sent controllers into the seat's template for the pre-pass's definitions, point to the panels reference instead. The goal check stayed a passage: four of a mid-size run's seven redteam seats take it, by the same count. An agent's proposal, on which the maintainer left the call to the agent. (Basis: judgment, accepted by the maintainer.)

The same day the branch reviewer's very-small-lane passage, the lane text with § The arrangement questions spliced in, 363 rendered words that every branch-review pass's agent carried, became a one-line pointer to two files the seat reads through its plugin root only where the passage is selected: the lane text, now `skills/requesting-code-review/very-small-lane-review.md`, and the section in the review terms. The cost is the one § The splice names: a lane reviewer that skips the read loses the lane's binding parts and the hatch's section, and its report shows no sign of the skip, since no item of the report structure shows the read: the lane-only Goal Check section, since 2026-11-24, is written either way. An agent's proposal, on which the maintainer left the call to the agent. (Basis: measured, for the passage's words; judgment, accepted by the maintainer.)

Since 2026-11-24 the branch reviewer runs the goal check on the lane alone, and § The goal check stays spliced into its template under the `lane` selector, as the redteam seat's sits under its own, with the report's `### Goal Check` section: 145 rendered words every pass carries, against a lane text that would restate the section or point into a third file, its words counting against the skills' cap, and a report with no item showing the read. (Basis: measured, for the words; judgment, an agent's call the maintainer has not ruled on: the implementer's.)

### One composition

The composition was written for crucible's Codex support (2026-08-09),
and by 2026-10-07 several skills each restated it. It moved into one
runtime-neutral file under SDD's references, since
`skills/using-crucible/references/` holds one file per host, and the
skills kept only their own departures. The report procedure moved into
it at the same time: confirming, resuming and persisting a report is
workflow policy, which an adapter may not carry, so the Claude Code
dispatch reference kept only the host fact behind it
(`docs/decisions/runtime-adapters.md`). (Basis: judgment, accepted by the
maintainer.)

### No delegation

The 2026-08-09 design made every fresh seat self-contained and isolated,
and the no-delegation instruction part of that: a seat's own read is what
it is dispatched for ("Your independent read is the value you
produce", `skills/redteaming/seat-prompt.md`). On Codex the `ultra` effort level
carries automatic task delegation, which Codex's own model metadata
stated on codex-cli 0.146.1, so no flow selects it
(`skills/using-crucible/references/codex-dispatch.md`). Work that needs
fresh agents, such as a skill evaluation, goes back to the controller
(`docs/decisions/task-loop.md`). (Basis: judgment, accepted by the
maintainer; external, for Codex's description of `ultra`.) One
assignment grants it: a fresh look may give a step no run has shown to
fresh agents of its own as a stand-in, since running the step is part of
what it is dispatched for
(`docs/decisions/model-roles-and-effort.md` § A fresh look). (Basis:
judgment, the controller's proposal accepted by the maintainer,
2026-12-19.)

Crucible's seat agents carry no limit on the dispatch tool, and Claude Code lets a
subagent dispatch its own, up to three layers below the main conversation
by default since v2.1.219 (its subagent docs, read 2026-10-27), so a seat
can nest dispatches, which the templates ban in prose. The maintainer
declined a tool-level ban, doubting it would be used unnecessarily.
(Basis: external, for the host; the maintainer's preference, for the
ban.)

### What seats read

The maintainer observed that reviewers seemed more freeform in their
research than the read scopes suggest (2026-10-28), and the transcripts
on disk bear it out for some seats (read 2026-11-06, 48 sessions, the
shell's reading commands counted as well as the read tool). The share of
seats touching a file neither the dispatch nor a file it names mentions,
and those distinct files per seat, on the lenient count, which takes the
citations of named files read through the shell as reached and leaves out
generic names and files the seat made itself, diffs included, were: branch
reviewers 89%, 6.2; redteam seats 77%, 3.3; terminal passes 61%, 2.9; task
reviewers 39%, 0.8; blind verifiers 29%, 0.8; re-reviewers 19%, 0.3. The
strict count takes a named file's citations only where the read tool opened
it and keeps a seat's own files and generic names, which puts redteam seats
at 96%. The branch reviewer's
template allows such reads of code; the redteam seat's says to read only
what its dispatch enumerates and to scope every search to it, and on the
read tool alone 23% of those seats went outside it.

On redteam seats, the ones that scope sentence binds, findings mention what
those reads reached. Of their 687 staked BLOCKERs and MAJORs, never adjudicated, 8% on
the lenient count and 32% on the strict one mention a file only such a read
reached, and of their MINORs 8% and 27%; on the read tool alone, 20 of 690
BLOCKERs and MAJORs. Mention is not causation, and matching by file name has
false positives. No such figure exists for task reviewers, re-reviewers or
blind verifiers, and two checks on other seats, both on the read tool, do
not extend it: terminal passes' MAJORs cited such a file in 0 of 17 and
their MINORs in 6 of 225, and branch reviewers' reports mentioned one in 18
of 48 passes staking a BLOCKER or MAJOR and 67 of 164 that did not. On the
read tool, redteam seats' reads past the scope were mostly repository code
(150 of 201), branch and task reviewers' mostly the workspace (885 of 1,082;
843 of 921), where, counting the shell, the working files they make top the
counts.

The boundaries that matter were only partly checked. On the read tool, 3 of
2,438 redteam reads opened campaign records, 2 of them named; shell reads
were not separated, with at least 95 mentions of seat-report names, a seat's
own or a peer's unknown, and 3,271 recursive greps not classed by whether
they entered the workspace. Nothing a script matched named a session
transcript under the host's project records, though that test needs the
records' path in the same command and takes tool results and memory first,
so a command naming both is not counted as one; 287 path mentions of
`.jsonl` files or `/subagents/` were not located. 102 seats touched tool
results under those records, whose is not established, and 11 touched memory
files. So the redteam scope does not tighten, on those findings, and other
seats' scopes stay as they are on judgment. The redteam
scope sentence stays stricter than what most seats do, on the counts above;
whether a rewording would change that is untested, and none was made. (Basis: measured, by script, with no
read of what those files held; judgment, accepted by the maintainer.)

The methods the audit of the hypothesis-specs umbrella used
(`docs/decisions/evidence-and-findings.md`) were partly taken up since, the
rest dropped unmeasured: an umbrella's closing review runs a walkthrough,
fidelity to the umbrella's Intent and the seams between children
(`skills/brainstorming/references/umbrellas.md` § Closing review), and a
spec campaign's round 1 the goal check and the outside-the-frame lens
(`docs/decisions/spec-campaign.md`). A feature outside an umbrella gets no
walkthrough, and the read for design smells has no seat of its own. Which
method catches what stays unanswered: the audit's reports are kept only in
session transcripts, which can hold secrets, so nobody reread them, and a
script's tally by heading matched two of the four `audit-*` files it found,
all written on 2026-10-29 (`audit-rf.md` 5 MAJOR and 5 MINOR; `audit-wt.md` 2 MAJOR and 5
MINOR), which does not say what the reviews missed. An agent's recommendation to close the question as
overtaken, which the maintainer accepted. (Basis: measured, for the tally;
judgment, accepted by the maintainer.)

### How often seat text is used

On 2026-12-07 the maintainer asked whether seat text could be split further by case, since cases keep accumulating and not every one is needed on every dispatch. The seven agents' bodies had grown from 13,479 words at `5546425` (2026-11-05) to 14,974 at `e862fe2`, 11%, while what a controller loads in the execution phase stayed level, -0.3% in characters over the files the route manifests list (`docs/decisions/authoring-crucible.md` § Resident tokens per route). Two counts followed. (Basis: measured.)

By the dispatch: of the 14,919 words of the seven rendered templates, 942 sit under a selector, and an agent's reading put about 900 more as depending on what the controller knows when it dispatches (the umbrella clauses, the implementer's After Review Findings section until findings arrive, the branch reviewer's standalone mode). That is about a tenth of what a dispatch carries, half of it already marked inert. (Basis: measured, for the selector words; judgment, an agent's estimate, for the rest.)

By use: a script read the reports, replies and tool calls of the 1,815 instrument seats dispatched from 2026-11-06 to 2026-12-07 in 66 sessions, 1,584 of them on one code project and 231 on crucible's own repository, and counted how often each event-keyed section shows in a seat's output. Most show routinely: an implementer's Decision Log held an entry in 388 of 404, its Questions in 346 and its Concerns in 323, and 126 wrote a fix report; a task reviewer staked a MINOR in 260 of 286, raised a question in 255 and ruled on a concern in 249; a redteam seat raised a question in 304 of 305 and staked a MAJOR in 262. Few show rarely: no implementer filled a premise-findings heading, 9 replied BLOCKED and 1 NEEDS_CONTEXT, and 6 answered a finding NOT CONFIRMED; no branch reviewer of 277 ran in standalone mode or answered the overturn question yes; no task reviewer staked a BLOCKER; 11 of 259 re-reviews left a finding NOT ADDRESSED. The sections behind those come to some 400 to 500 words, about 3% of the seats' text, and most say what a seat does in the rare case that needs it. The script matched headings, labels and file names: no report was read to check a match, and a section that forbids something leaves nothing to count. (Basis: measured, by script, with no read of the reports.)

The script also counted the reads a template leaves to its seat, a read being the read tool or a shell command naming the file. A branch reviewer on the very-small lane opened the lane text (`skills/requesting-code-review/very-small-lane-review.md`) in 172 of 173 dispatches, and the review-terms section the same passage points to in 118. An implementer whose report shows a failing run opened `skills/subagent-driven-development/writing-good-tests.md`, which its template has it read before writing or changing tests, in 165 of 350; one whose report names agent-read text opened `skills/writing-skills/SKILL.md` in 86 of 213, that denominator a keyword match; and 5 of 404 opened `skills/systematic-debugging/SKILL.md` or called a skill, where 38 reports mention a root cause or an unexpected failure. Why a seat skipped a read is not known, and nothing here ties a skip to its template's length. (Basis: measured, by script.)

So seat text is not split further by case. A split could remove about a tenth of a dispatch's text once, against 11% of growth in a month; little of the text is rarely used; and a seat made a read its template leaves to it about half the time, except the one holding its binding content. § The splice's reason for rendering shared text into each template stands. What the counts leave open is in `docs/backlog/seat-text-census.md`. An agent's recommendation, which the maintainer accepted. (Basis: judgment, accepted by the maintainer.)

On 2026-12-08 a blind read asked whether a seat that skipped one of those reads needed the file. The census's seats were split by whether their own tool calls opened the file: for the first two reads below, before the work it serves; for the other two, at any point; Opus judges, shown each sampled seat's work with every line naming a plugin file removed, listed its breaches of the file's rules, and a second judge re-scored one batch per read, agreeing on all 37 seats on whether each held a clear breach. It cost about 2.0 million subagent tokens. No comparison settled a pointer, so none changed. (Basis: measured, by judges over samples.)

- `writing-good-tests.md`: of implementers who edited a test file, 137 opened it first, 179 never and 33 later. In 15 and 15 of one code project's task dispatches, 1 reader held a clear breach (2 breaches) and 4 skippers did (10, 6 of them in one seat); most were tests pinning wording or source text, the reader's included. Suggestive at most: samples this small cannot show the difference.
- writing-skills: of implementers who edited text agents read, 63 opened it first, 41 never and 8 later; on crucible's own repository every task implementer did, 9 first and 1 later. In 15 and 15 task dispatches, one seat in each group held a clear breach. A floor, not a finding: the skippers wrote a median of 98 words of such text, 8 of them under 150, the readers 286.
- systematic-debugging, which few implementers open (above): the 28 whose report names a root cause, an unexpected failure or flakiness, none a reader, held no clear breach, and 13 of the 19 that met an unexpected failure named its cause before fixing. Self-selected: those words select the behaviour judged. A test run failing after an earlier pass, once code was written, marks 232 of 404 implementers, an over-count since a new test's first failure matches too, and only 17 of the 28 among them.
- review-terms, on the very-small lane: the read's lane also took a card's `lane = very-small`, adding two reviewers who skipped it, and its count took one crucible reviewer's shell command the census missed: 119 of 175 against the census's 118 of 173. In 15 and 15, no finding or question called for an overturn yes, so the read could show no miss.

Two lessons for a later read: count a seat's chances to breach, not only seats; and draw a population from events, never from words in the outcome text. Both flaws surfaced only when the maintainer questioned the first reading, which had recommended cutting two pointers. (Basis: judgment, an agent's, which the maintainer accepted.)

The implementer's § Premise findings stays as it is, against an agent's recommendation to cut it to a line: of the 47 implementer reports using the word "premise", none raised a premise finding, and one applied the section's second paragraph, treating a wrong mechanism in an Intent as a factual correction (basis: measured, by an agent's read of the passage around each use of the word). It is to be rechecked at a later re-audit. (Basis: the maintainer's preference.)

### Report files

On 2026-08-21 report writes were made explicit: each template's read-only
line states that writing its one report path is authorized. A campaign
had ruled out a fallback in its first round; at its close the maintainer
reversed that, because its own terminal pass had its write refused
despite the authorization wording, so a refusal was not only a prompt
defect. The controller would persist the returned report, marked.
(Basis: a single incident; judgment, accepted by the maintainer.)

The cause was found on 2026-10-05. For a subagent, Claude Code's Write
tool refuses any file whose basename matches
`^(REPORT|SUMMARY|FINDINGS|ANALYSIS).*\.md$`, whatever the dispatch
authorized (read in the 2.1.289 binary). Every recorded subagent
transcript agreed: 83 refusals, all on matching basenames, 78 of them
`report.md`, and no matching name ever accepted. The spec terminal pass's
`report.md` was refused on every dispatch; it became `pass.md`, and the
test keeps every name clear. The host's notes also bar subagents from
writing report files and tell them to return findings as text, which
sometimes leads a seat to return without writing; a control without that
note (10 of 10 verifier seats wrote)
did not reproduce it, so no seat-facing wording was added, and the
controller confirms the file and resumes the seat once instead. It then
persists the text without asking: the maintainer saw no point in asking
for bookkeeping. (Basis: measured; the maintainer's preference, for not
asking.)

On 2026-10-13 a first-line mark replaced the fixed header format, from
options an agent put to the maintainer: the format's reader, the
committed feature summary's verbatim trail, had gone on 2026-10-10, and
the mark still tells a reader of the workspace which text is the seat's
own. The redteam seat's template (2026-10-16) and the implementer's
(2026-10-17) then gained the refused-write fallback their siblings
carried. (Basis: judgment, accepted by the maintainer.)

On 2026-11-22 § Report file, which all seven templates take, gained its
reason: the controller reads the report from the file, not from the
seat's reply, and the file outlasts the controller's context. The host's
note gives subagents the opposite reason, that the parent reads their
reply and not files they create, and two seats, asked what was off in
their instructions, reported the two as a clash. The maintainer's view is
that the rule should state its reason where the host states the opposite
one, "because it's right rather than impactful", and their expectation
that the clash reports then stop. No effect was measured: nine probe
seats on the default role, three to each of three wordings (the section
as it stood, with § Report file required added, and with the reason), all
wrote the file and none reported a clash. The maintainer's reading of
that: "Probably the probes themselves needed to be bigger to detect in
the first place (it was reported in the first run to ask questions,
after all)". (Basis: the maintainer's preference, for stating the
reason; measured, for the probe.)

Since 2026-11-23 a seat the controller composes itself is given the
reason too. Such a seat gets the same note from the host, and since
2026-11-22 its dispatch asks it what was off in its instructions, the
question under which the two seats reported the clash. No composed seat
is on record missing its file or reporting one. (Basis: judgment, the
controller's proposal, accepted by the maintainer.)

On 2026-11-26 § Report file came to frame the file as the exception to
the host's rule. In one feature's run on a code project, on
0.38.0-rc.2, the clash reports did not stop under the reason: a redteam
seat ("my environment notes forbid writing report `.md` files, while the
dispatch requires one at the report path; I followed the dispatch"), the
round verifiers and the branch reviewer reported it, and one blind
verifier wrote no file. Asked why, it said it never attempted the write,
having taken its system context's "Do NOT Write
report/summary/findings/analysis .md files" to override the dispatch,
though § Report file required told it to write "even where the host
advises text". A subagent asked to quote its host's notes word for word
returned that line with no exception for report files, the reason given
being that "the parent agent reads your text output, not files you
create". crucible had called a prohibition advice, and stated a reason
that contradicted the host's without saying which governs; the old
reason was also too broad, since the controller does read the reply. The
rule now names the host's rule and its premise, conditionally, since a
Codex seat may get no such note (unverified), and says this dispatch is
the exception: the controller requires the file, as it outlives the
controller's context. § Report file required went, covered by it; the
host map states the host's rule as a bar. Whether this reduces clash
reports or misses was untested then. (Basis: observed, the run's notes
and the quoted host text; the maintainer's wording of the reason, given
with "strongly prefers" and "or something like that", the controller
choosing "requires".) In the read of 2026-11-30 (its scope and
limits in `docs/decisions/fix-verification-and-merge.md` § Blind
verification), seats' replies on the code project named the clash in 18
of 275 seats before the change and 10 of 255 after it, six of the ten
saying they followed the stated exception, and after it no seat skipped
the file for the host's rule. Blind verifiers on the bounded role still
returned without the file, for other reasons. (Basis: measured.)

The re-audit of 2026-11-23, on crucible 0.33.1 with the cards naming the
host's file-writing tool, had counted misses by seat: 4 of 72 blind
verifiers missed the owed file at first, two writing it under the
workspace's `scratch/` and two returning the report as text; and 3 of 56
re-reviewers and 2 of 10 implementers on the bounded role ended without
the write, against 0 of 37 re-reviewers on the default role. Those five
all ended on the host's hand-back call carrying the report, two saying
they had no write tool, which their recorded tool lists contradict. One
controller recorded a verifier report file that was never written, and
nothing later noticed. (Basis: measured.)

On 2026-12-02 the maintainer accepted the blind verifiers' misses, closing
the item that counted them. The fix it proposed, the report path given
absolute in the card, was already in place: a blind verifier's report
path is the workspace's absolute path with the file beneath it. Of the
four bounded-role blind verifiers of the read of 2026-11-30 whose
transcripts show no write of their file, three said they had no usable
Write tool, and none of the three called Write in its run, which lasted 4
to 10 tool calls; the fourth was the verifier above that took the host's
rule to govern. Every miss of the read of 2026-11-30 was met by the controller's resume or marked save, and
no report was lost; where the controller's check does not run, as once in
the re-audit, a miss goes unnoticed. The alternative put was running the blind verifier on the default
role, where no re-reviewer had missed (0 of 37 in the re-audit of
2026-11-23), at a model-role change for a miss that costs one resume or a
save. (Basis: measured, from the four seats' transcripts; judgment, the
controller's proposal, accepted by the maintainer.)

Since 2026-12-07 § Report file also covers a host that asks for the full
report in the reply: the seat writes the file first all the same, then
replies as its template asks. On one code project's feature (2026-12-04
and 05), one seat wrote no file and returned the whole report, having
read a conflict between its template's short reply and the host's
hand-back instruction, which asked for the full report in the message;
it tripped on the reply, not on the bar on report files. Another seat's
file was missing on return, its reason not noted; both wrote it when
resumed once, the controller's check catching both. (Basis: a single
incident; judgment, accepted by the maintainer in the brainstorm of
2026-12-07.)

The clash reports came back in one umbrella's spec campaign on a code
project (2026-12-23, on 0.39.0-rc.17 and Claude Code 2.1.357). Of its 19
instrument seats on Claude Code, 8 named the host's bar in their closing
line: 6 of 9 redteam seats, both terminal passes, none of 8 blind
verifiers. All 19 wrote their file unresumed, and each of the 8 said it had
followed the template or the dispatch. From the third round on the
controller had added a line of its own to each dispatch, that the file is
required whatever general notes say; 4 of those 8 seats named the clash,
against 4 of the 11 without it, so repeating the exception did not quiet
it. So the change of 2026-11-26 has held for the file and not for the
reports. One campaign's mix of seats cannot say whether something changed
since the 10 of 255. The cost is a line in a reply. (Basis: measured, one
campaign.)

On 2026-12-31 § Report file came to call the host's bar a default that
this workflow, by the operator's choice, overrides, and the clash a known
one, to be mentioned only by a seat that thinks the override wrong. The
reports had risen: by a text match over seat transcripts from 2026-12-15
on, 3 of 260 seats on Opus 5.5 named the clash and 356 of 990 on Opus 5.6,
the wording unchanged between them. The host's version moved at about the
same time, so which of the two did it is not known. Of the redteam seats
on Opus 5.6 from 2026-12-23 on, all on one code project, 103 of 140 named
it, counting a seat whose hand-back message has a line that speaks of the
host, its notes or its system prompt and of a bar on report or `.md`
files. Many said they had followed the stated exception: they understood it,
and answered the question on what was off. The host's note, quoted again
by a subagent that day, was still a flat "Do NOT", with no exception for
files that were asked for. That it encodes a default preference is the
maintainer's reading. The seat text calls the bar a default, and does not
say what the host meant by it.

Two micro-tests did not show that the wording works. Their seats were
general-purpose agents on Opus 5.6 reading the redteam template from a
file, each reviewing a shipped spec. In the first, 2 of 5 named the clash
under the old wording and 1 of 5 under the new without its last sentence,
on a spec already marked landed, which most seats named as what was off
instead. In the second, 1 of 6 under the old, 0 of 6 under the new without
the last sentence and 0 of 6 with it. The old wording barely drew the
report there, so there was little to improve on; the test of 2027-01-01, below,
shows why. All 28 seats wrote their file, and none disputed the
override. The branch's review then shortened the passage and took out of
the override a seat whose dispatch makes its final message the report,
since it owes no file; the shipped wording was not itself tested. Real use is to show the
effect: the same count over redteam seats once an install carries the
wording, against the 103 of 140. A fall would at most show that seats
obey the last sentence, not that the override convinces them, so the recount also takes
the seats that dispute the override and those that write no file. (Basis:
measured, for the counts; the maintainer's preference, for calling the
bar a default; judgment, accepted by the maintainer, for the last
sentence and for shipping without a test that settled it.)

On 2027-01-01 the two ways of giving a seat its template were compared, on
the old wording: the second test's card and spec, twelve redteam seats on Opus 5.6
launched together. Of six installed instruments, the template in their
system prompt, 5 named the clash; of six general-purpose agents reading the
same template from a file, none did. All twelve wrote their file. So a setup
like the two micro-tests' hides the clash real seats name.
The seats of the second had also been handed the maintainer's own remarks on
the clash, which the host copies into subagents
(`docs/decisions/runtime-adapters.md` § What a fresh agent starts with), but
the six here stayed quiet with nothing on it. The two setups also differ in
agent type, tools and how the card arrives, so the test shows that the
instrument's own setup matters, and the template's place is the likely
reason, not a separated one. (Basis: measured; judgment, an agent's, for the
reason.)

### The plugin root

On 2026-10-08 the implementer's template named systematic-debugging and
`writing-good-tests.md` by paths that resolved to nothing in a user's
repository, and the generated agent's relative link to
`writing-good-tests.md` pointed at a missing file. A slot the controller
fills fixes both: a per-dispatch context line is easy to forget, and
loading by skill name leaves `writing-good-tests.md`, which is not a
skill, unreached, and was unverified on Codex. The reviewers' cards
gained the slot on 2026-10-15, so each reviewer can read
`writing-good-tests.md` when the reviewed repository is not crucible. On
2026-10-16 the slot's definition, "the `<plugin-root>` your own script
calls use", had no referent in SDD, which runs no script, and became the
root the controller read the card from. (Basis: judgment, accepted by the
maintainer.)

On 2026-10-29 the rules for premise findings, the goal check, questions
and a finding's location went into one shared reference, which four
seats' templates point to, under `AGENTS.md`'s rule that rules every
seat follows live in one shared reference; the redteam seat, which had
no plugin-root slot, gained one to reach it. An agent's proposal, which
the maintainer accepted. (Basis: judgment, accepted by the maintainer.)
The reference's first name matched Claude Code's subagent write filter,
which would have refused every later seat's write to that shipped file,
so it was renamed in the task that wrote it. (Basis: a single
incident, 2026-10-29; judgment, accepted by the maintainer, for the
rename.) On 2026-11-02 it was renamed `seat-rules.md`, a name clear of
that filter, as it became the home of the clauses the seat templates
share. An agent's proposal, which the maintainer accepted. (Basis:
judgment, accepted by the maintainer.) The same day its sections moved
into the templates by splice (§ The splice), and the redteam seat's and
the terminal pass's cards, whose plugin-root slot reached only the
reference, lost it. (Basis: judgment, accepted by the maintainer.)

The arrangement questions, the overturn question, "overdetermined" and
the mark's criterion, went into the same reference on 2026-10-29: seats
apply them, so do the controllers that propose an arrangement, stop a
campaign, mark a plan's tasks or work a task inline, and one home every
reader already reaches keeps them stated once. The terminal pass, which
checks the stop against them, gained the plugin-root slot to reach it.
(Basis: judgment, accepted by the maintainer.) On 2026-11-03 the branch
reviewer's template came to take them only on the very-small lane. Off
it the reviewer grades no `Review: branch only` mark and has no use for
them; on it the upgrade hatch
(`skills/subagent-driven-development/references/very-small-lane.md`)
fires where a reviewer's finding or question shows that overturning a
major mechanism of the change is reasonably expected now that it is
coded. An agent's proposal, which the maintainer accepted. (Basis:
judgment, accepted by the maintainer.)

On 2026-11-03 the arrangement questions moved, with § Finding scope and § Suite bound, out of the shared seat reference into a reference of their own, `skills/subagent-driven-development/references/review-terms.md`, from which the generator splices as it does from the first. Since the splice no seat reads the shared seat reference, so the ground that every reader already reaches it had gone, while every route's controller loaded the whole file at brainstorm for the arrangement questions: 4,716 tokens by the resident-token count at `4026f6b` (`docs/decisions/authoring-crucible.md` § Resident tokens per route). The three sections are the ones a controller applies or copies itself, at the arrangement, the stop, a plan's marks, inline work, the upgrade hatch, merge and round 0's pre-pass; a controller now reads them alone, and the seats' rendered text is unchanged. Where a controller once followed a pointer into § Premise findings to class a finding, `skills/redteaming/references/premise-asks.md` states the definition in one clause, which costs fewer tokens than moving the section too. An agent's proposal, on which the maintainer left the call to the agent. (Basis: measured, for the file's tokens; judgment, accepted by the maintainer.)

The same day three sections were narrowed to the seats that follow every rule in them, the rule this record states for a section. § The arrangement questions reached the terminal pass and the branch reviewer's lane passage with the mark's criterion, which neither applies, and the lane passage also with the reading for an umbrella's campaign, so they split into three. § What binds in a range reached the implementer with its grading of a range, which only a reviewer does, so that paragraph became § Binding changes. § Premise findings reached the task reviewer, which raises none, and carried sentences its takers have elsewhere: the very-small lane's Intent, which the lane passages state; a change to the umbrella's Intent on a child's branch, which § Binding changes states for the review seats; the `literal-reading` label, which the reviewers' templates state; and the roster of who raises premise findings, which no seat acts on and which moved to the reference's preamble (cut on 2026-12-04, since which templates take § Premise findings settles it). An umbrella's closing-review seats copy § Premise findings without § Binding changes, so they lose the explicit sentence on a change to the umbrella's Intent, which their lens covers, once per umbrella; the implementer, which grades no range, likewise no longer carries it. The redteam seat kept the criterion until 2026-11-04, though no seat has graded marks since 2026-11-02 (`docs/decisions/plans.md`). An agent's proposal, on which the maintainer left the call to the agent. (Basis: judgment, accepted by the maintainer.)

Then the two statements of what binds, § What binds in a document and § What binds in a range, which no seat read both of, merged into one core, § What binds, their grading paragraphs into § Binding changes; and the controllers' statement of what binds moved from flip-paths' opening into the review terms, which every route's controller reads from brainstorm on, so the controller sites that restated it point there instead. The dispatch composition's item 4 had restated it in full and asked both for "one line naming what the pin makes binding" and for "a one-line mandate reminder", while the cards' mandate slot names the seat's binding output; it now points at that statement and names the two lines apart: what binds, which an instrument's template carries, and the seat's binding output, which the card's mandate slot holds. An agent's proposal, on which the maintainer left the call to the agent. (Basis: judgment, accepted by the maintainer.)

Also on 2026-11-03, four pieces of boilerplate the templates copied became shared sections, each shortened: the selected-passages rule (five templates), the runtime line (seven), the rule against reading the campaign's exhaust (four, each with its own reason; one reason, working from the converged spec, now serves all four) and the verifier's and re-reviewer's report-file sentence. The scratch path had been derived in § Read-only seats, with a worked example in each of six templates; it became a card slot the controller fills, its derivation stated once in the dispatch composition's § Filling a card, since a value that differs by seat cannot sit in a shared section (§ The splice) and a filled value costs a seat nothing to derive. The derivation sits there rather than on each card because the branch reviewer's card, at 2,957 of its 3,000 characters, had no room for it; to fit even the slot's short line, that card's spec pointer lost "never a copied block", which the composition's item 4 states for every dispatch. An agent's proposal, on which the maintainer left the call to the agent. (Basis: judgment, accepted by the maintainer.)

On 2026-10-30 the two clauses that a binding item may itself be wrong
and that a consequential choice taken for granted is a finding moved
from the redteam seat's template into a section of the shared
reference, so the branch reviewer, which had neither, gained them by a
pointer and the template text stayed in one home
(`docs/decisions/evidence-and-findings.md`). The redteam seat's, the
terminal pass's and the branch reviewer's templates name the section;
the task reviewer's and the implementer's do not. An agent's proposal,
which the maintainer accepted. (Basis: judgment, accepted by the
maintainer.) The terminal pass, which re-reads the artifact and raises
findings as a seat does, also gained § Premise findings, so that it
classes a premise finding as the other seats do: a controller's ruling
during the execution of the feature that moved the clauses, when the
task that wrote the section found the pass reading the arrangement
questions alone.
(Basis: judgment, an agent's call the maintainer has not ruled on: a
controller's ruling within that feature.) The
pass's card gained the decision-record slot the same day, for its check
of the operator's approvals (`docs/decisions/terminal-pass.md`). (Basis:
judgment, accepted by the maintainer.)

## Rejected

- **Composing every dispatch by hand**: the measured cost of carrying
  each template's fixed text through the controller's context (§ Why).
- **Adapter text in seats**, and a digest to compare it: a seat's tools
  come from its host, and no seat could check the copy (§ Why).
- **A tool allow-list on instrument agents**: a seat must write and
  correct its own report file; only the artifact tools are denied.
- **Detecting skew between an agent and its card**: an agent loads at
  session start and its card at each dispatch, so a plugin change
  mid-session can skew them, as it can any session-start text; a new
  session clears it (declined 2026-09-30).
- **A template engine for the generator**, until it needs conditionals
  or loops, or card filling moves into a script (§ The splice).
- **A fixed header for a controller-saved report**: its one reader is
  gone; a first-line mark does the remaining job (§ Why).
- **Seat-facing wording against skipped report writes**, beyond § Report
  file's override of the host's rule: a control
  without the host's note did not reproduce the skip; the controller's
  check and one resume cover it. From 2026-11-04 to 2026-11-26 the
  verifier's and the re-reviewer's templates also said the report file is
  required even where the host advises returning findings as text, a
  targeted fix for the two seats whose misses persisted; a verifier skipped its
  file under it, and § Report file's framing replaced it
  (§ Why › Report files). Since 2026-11-04 those two
  seats' cards also have the controller name the host's file-writing
  tool, unhedged. One verifier wrote on its first return under such
  wording; in a later run four reports came back as text under "if you
  have it", three of them saying no write tool was available and one
  that its instructions barred report files. That the hedge made the
  difference is a bet, unverified, taken with no micro-test: a miss
  costs one resume or a save, less than the samples would. Since then 23 of
  23 re-reviewers (21 on the bounded role) wrote without a resume, read
  from their transcripts on 2026-11-05, all on the very-small lane. The
  next, on the same lane and role on 2026-11-06, ended its run without the
  Write call and wrote on one resume, so the misses have not stopped;
  later verifiers' misses are in § Why › Report files.
- **The blind verifier on the default role, to stop its report-file
  misses**: where the controller's check runs, a miss costs one resume or
  a save and loses nothing, and the maintainer accepted the misses (§ Why
  › Report files).
- **Passing a fix wave's findings by reference** (2026-11-05), the raising
  report's path and finding ids in place of the verbatim copy. Over the
  latest 23 re-reviews the findings came to a median of 2,280 characters,
  about 750 tokens per copy, or 2% of the very-small lane's every-run load
  (`docs/decisions/authoring-crucible.md` § Resident tokens per route), with
  one copy per wave on that lane and more elsewhere. A reference would guard
  against a controller narrowing a finding at least as well as the copy does.
  Against the saving: the task and branch reviewers' templates define no
  finding ids, so every dispatch would read text defining them; a re-reviewer
  would read the whole raising report, a median of 9,313 characters for a
  branch review, in place of its share; and a wave's findings can come from
  several reports. A close call, put to the maintainer as one: an agent's
  recommendation, which the maintainer accepted.
- **Tightening the redteam seat's read scope**: 8 to 32% of its staked
  BLOCKERs and MAJORs, by count, mention a file only a read past it reached
  (§ What seats read); other seats' scopes have no such measurement.
- **Splitting seat text further by case** (2026-12-07), a passage sent only where its case applies or more text behind a read the seat makes: about a tenth of a dispatch's text depends on the dispatch, about 3% is rarely used, and seats made such reads about half the time (§ How often seat text is used).

## Changes

- 2027-01-01: a test shows why the two micro-tests of § Report file's wording settled nothing: installed instruments name the clash, and general-purpose agents reading the same template from a file do not; and an instrument asked for its tools listed none of an MCP server's artifact tools, whose names the deny list does not hold, for a reason not established. No position changes.
- 2026-12-31: § Report file calls the host's bar on report files a default the workflow overrides by the operator's choice, and the clash known, to be mentioned only by a seat that thinks the override wrong, in place of naming the dispatch the exception; because seats on Opus 5.6 that followed the exception still reported the clash. Two micro-tests did not settle whether it works.
- 2026-12-23: a campaign in which 8 of 19 seats named the clash between § Report file and the host's bar is recorded, all 19 having written their file and a controller's repeat of the exception not having quieted it. No position changes.
- 2026-12-19: a fresh look's assignment grants it fresh agents of its own as a stand-in for a step no run has shown; because its mandate now runs such a step, and the no-delegation item stands unless an assignment grants it.
- 2026-12-08: a blind read of four reads the seat templates leave to their seats is recorded, with its two lessons, and the maintainer's ruling keeping the implementer's § Premise findings; no position changes, since no comparison settled a pointer.
- 2026-12-07: seat text is not split further by case, on two counts: about a tenth of what a dispatch carries depends on the dispatch, and across 1,815 seats most event-keyed sections show routinely in a seat's output while the reads a template leaves to its seat were made about half the time; because the maintainer asked whether a finer split could offset the seats' growth.
- 2026-12-07: § Report file has a seat whose host asks for the full report in its reply write the file first all the same and reply as its template asks; because a seat resolved that conflict by dropping the file.
- 2026-12-04: the roster of who raises premise findings is cut from the seat reference's preamble; because no seat or controller acts on it, which templates take § Premise findings settling who raises them.
- 2026-12-02: the blind verifiers' report-file misses are accepted and no longer counted, their resume or marked save losing nothing where the controller's check runs, and the re-audit's counts of them move here from the closed backlog item; because the fix the count proposed, an absolute report path, was already in place, and the three seats of the read of 2026-11-30 that said they had no usable Write tool never called it. The verifier on the default role is rejected.
- 2026-12-02: the deny list seen in force is recorded: the generated branch-reviewer and re-reviewer launched with it on Claude Code 2.1.334, the agent list showing their tools without the four artifact tools; whether the host refuses such a call stays untested. No position changes.
- 2026-12-01: the outcome of the read of 2026-11-30 for the report-file exception is recorded: seats naming the clash fell from 18 of 275 to 10 of 255, most of the ten saying they followed the exception, and none skipped the file for the host's rule. No position changes.
- 2026-11-26: § Report file frames the file as the exception to a host rule against report files, the controller requiring it as it outlives the controller's context, in place of the reason that the controller reads the file and not the reply; § Report file required retired; a composed seat is given the exception with the reason; the host map calls the host's note a bar, not advice. Because the clash reports went on under the reason, a verifier skipped its file under § Report file required citing the host's "Do NOT", and the host's note, quoted word for word, is a prohibition.
- 2026-11-24: the branch reviewer takes § The goal check, and its report's `### Goal Check` section, only where its card's `lane` selector is `very-small`, since off that lane it no longer runs the goal check (`docs/decisions/evidence-and-findings.md`).
- 2026-11-24: instrument agents deny the host's four artifact tools, no longer carrying no tool restriction; because eight review agents used the artifact tool's publish call with edits on their own reports, one publishing, and a prose ban had not stopped it.
- 2026-11-23: a seat the controller composes itself is given the reason the report file is the deliverable, copied into its dispatch beside the sentence on what was off; because it gets the host's opposite note as a template seat does, and is now asked what was off in its instructions.
- 2026-11-22: § Report file, which all seven templates take, says why the file is the deliverable (the controller reads the report from the file, not from the reply, and the file outlasts the controller's context); because the host's note to subagents gives the opposite reason and the maintainer holds that the rule should state its own. No effect was measured: nine probe seats wrote the file and reported no clash under any of three wordings.
- 2026-11-06: a re-reviewer on the very-small lane missed its report file and wrote it on one resume, so the 23 straight writes no longer show the misses stopped there; no rule changes.
- 2026-11-06: a branch reviewer started by a Codex controller's `spawn_agent` named its template in its first command and wrote a report of the template's shape, one seat on a docs-only lane; no rule changes, and the other instruments have yet to run this way.
- 2026-11-06: seats' reads past their scopes are measured and left as they are, since redteam seats' findings mention what those reads reached and other seats' scopes stay on judgment; the audit's methods question closes, partly taken up and the rest dropped unmeasured; a seat's ability to nest, and the declined tool-level ban, move here from the deleted backlog item.
- 2026-11-05: passing findings by reference is rejected on measured figures, and the re-reviewers' report writes since the card change are recorded.
- 2026-11-04: a report the controller saves to an appended report is appended, because a whole-file save would destroy the earlier sections.
- 2026-11-04: the confirmation of a report file covers an appended report, which holds that seat's section, because an earlier seat's file on disk would pass a missing report.
- 2026-11-04: the `goal-check` selector is also set for the round a degraded round 1 hands the goal check on to (`docs/decisions/spec-campaign.md`).
- 2026-11-04: the verifier's and the re-reviewer's cards name the host's file-writing tool in the report slot, through the host map; because their report-file misses persisted under the template's sentence, and later runs count whether this holds.
- 2026-11-04: the redteam seat no longer takes § The mark's criterion, the section it kept when the seats stopped grading marks on 2026-11-02, with no duty in its template; because a section reaches only seats that follow it.
- 2026-11-03: on Codex, and on Claude Code where the instrument agent is not offered, the seat reads its template by path: the controller sends the card's filled Slots and Selectors under one opening line naming the template's absolute path under the plugin root and the runtime, and neither reads nor fills the template; installing crucible's roles into the user's Codex configuration is retired with its backlog item; because a Codex controller held every template it dispatched, and two Codex probes, a redteam seat and a task reviewer, read the template and wrote its report shape.
- 2026-11-03: the branch reviewer's very-small-lane passage becomes a one-line pointer to `skills/requesting-code-review/very-small-lane-review.md`, the lane text moved there, and to `skills/subagent-driven-development/references/review-terms.md` § The arrangement questions, which the template no longer splices; the seat reads both through its plugin root, the one templated seat reading a shared reference; because every branch-review pass's agent carried the 363-word passage that only a lane pass selects.
- 2026-11-03: the redteam seat's over-subtraction guard and its pre-pass's ownership closure, set census and worksheet move from the template to lens text in `skills/redteaming/references/panels.md`, which the controller fills into those seats' lens slot, and the card's `right-sizing` and `worksheet` selectors go; because every redteam seat's agent carried both passages though one seat in several takes them (`docs/decisions/spec-campaign.md`; `docs/decisions/plans.md`).
- 2026-11-03: the cards drop what the dispatch composition states for every card: the Operation line, since § Filling a card says a card is dispatched as a fresh seat of the instrument its title names; the umbrella slot's rule, which defers to the composition's item 2; the default role in the Model line, which § Models and effort holds; and the report slots' `-r<R>` and `-x<X>` variants, stated in § Shared-tree rules and `skills/subagent-driven-development/references/drift.md`; a card's `## Dispatch` holds only its own departures, or `none`; because seven cards each restated the same lines (`docs/decisions/model-roles-and-effort.md`; `docs/decisions/shared-tree.md`).
- 2026-11-03: a seat receives only its card's filled Slots and Selectors, the title and the Dispatch section staying with the controller; because those are the controller's dispatch parameters, which every dispatch sent to a seat that never reads them.
- 2026-11-03: the one-clause definition of a premise finding is cited at `skills/redteaming/references/premise-asks.md`, where it moved with flip-paths' § Premise findings (`docs/decisions/authoring-crucible.md`).
- 2026-11-03: the record names every section the review terms hold, § What binds in a spec and the three arrangement-question sections included, and names the implementer beside the closing-review seats as no longer carrying the sentence on a change to the umbrella's Intent, which § Binding changes now states; because a review found both statements out of date after the sections moved.
- 2026-11-03: the selected-passages rule, the runtime line, the rule against reading the campaign's exhaust and the report-file-required sentence become shared sections; the scratch path becomes a card slot on the six read-only seats' cards, derived once in the dispatch composition's § Filling a card, and the branch reviewer's card drops a restatement of item 4 to fit it; because each template carried its own copy, and each read-only seat derived the path from a worked example.
- 2026-11-03: the shared seat reference states what binds in one core section, § What binds, with § Binding changes for what a review seat flags; the controllers' statement of what binds moves from flip-paths' opening to `skills/subagent-driven-development/references/review-terms.md` § What binds in a spec; the dispatch composition's item 4 points at it and separates the line naming what binds from the mandate reminder naming the seat's binding output; because no seat read both statements and the controller sites restating it had one home every controller reads.
- 2026-11-03: § The arrangement questions splits into itself, § An umbrella's overturn question and § The mark's criterion, each taken by the seats that apply it; § What binds in a range keeps its definition, its grading of a range moving to § Binding changes, which the implementer does not take; § Premise findings drops the sentences its takers have elsewhere, its roster moving to the reference's preamble, and the task reviewer takes a line of its own in its place; because a section reaches only seats that follow every rule in it, and the rest was read for nothing.
- 2026-11-03: § The arrangement questions, § Finding scope and § Suite bound move from the shared seat reference into `skills/subagent-driven-development/references/review-terms.md`, and the generator splices from both files, a heading naming one section across them; flip-paths states what a premise finding is in one clause instead of pointing into the shared seat reference; because no seat reads the shared seat reference since the splice, and every route's controller loaded all of it for the sections it applies.
- 2026-11-03: the branch reviewer takes § The arrangement questions
  only where its card's `lane` selector is `very-small`, with a line
  saying it serves the lane's upgrade hatch, and the card's `lane`
  description names it; because off the lane the reviewer has no use
  for the section.
- 2026-11-02: the clauses the seven templates copied move into the
  shared seat reference, each template taking by splice the sections its
  seat follows; the redteam seat's and the terminal pass's cards lose the
  plugin-root slot, whose one use was reading the reference; the
  rejected report-write wording names the verifier and re-reviewer
  exception; so that a seat no longer depends on a startup read and the
  copies stop drifting.
- 2026-11-02: each template is rendered from a hand-edited source beside
  it, the generator splicing in the shared seat reference's sections the
  source names and writing the template at its path, checked by the
  generator's check mode; the rejected generator include is dropped, its
  objection gone; no template engine until the generator needs one; so
  that the clauses the seat templates share have one hand-edited home.
- 2026-11-02: the shared reference renamed `seat-rules.md`, as it becomes
  the home of the clauses the seat templates share.
- 2026-11-02: the redteam seat's card gains the `goal-check` selector
  (`on`, `off`), on for each seat of a spec campaign's round 1, keying
  the goal check and its `## Goal check` report item; the seat keeps the
  request file among its inputs either way; because the goal check
  narrowed to a spec campaign's round 1 and the branch review.
- 2026-10-30: the shared reference gains § Binding items and unrecorded
  choices, the clauses moved from the redteam seat's template, read by
  the redteam seat, the terminal pass and the branch reviewer; the
  terminal pass also reads § Premise findings, and its card gains
  `{decision-record-path}`; the record names what each seat reads of
  the reference; after an audit found the branch reviewer without the
  clauses. The basis for the terminal pass reading § Premise findings
  is labelled an agent's call the maintainer has not ruled on.
- 2026-10-29: the shared reference also holds the arrangement questions,
  and the terminal pass's card gains `{plugin-root}` to read them for its
  stop check, so each definition has one home every reader reaches.
- 2026-10-29: the shared reference's rename, an agent's call, gains the
  basis judgment, accepted by the maintainer: the maintainer accepted it.
- 2026-10-29: the redteam seat's card gains the plugin-root slot, and
  four seats read the shared reference
  `skills/subagent-driven-development/references/seat-rules.md`
  through it, so the rules for premise findings, the goal check and
  questions are stated once.
- 2026-10-17: report files: every instrument writes its own, its template
  naming the write and a refused-write fallback; the controller confirms
  the file, resumes once and persists under a mark; names kept clear of
  Claude Code's subagent write filter.
- 2026-10-16: `[PLUGIN_ROOT]` on the implementer's and the three
  reviewers' cards, filled with the root the controller read the card
  from.
- 2026-10-13: one runtime-neutral dispatch composition of seven items for
  every fresh seat, with the rules every dispatch shares.
- 2026-10-07: seven instruments, each a template with a slot card,
  generated as Claude Code agents with only the runtime name filled; the
  template path on Codex and as Claude Code's fallback.
- 2026-09-28: no tool restrictions on instrument agents; read-only is a
  conduct rule.
- 2026-08-09: seats start no agents of their own unless delegation is
  part of the assignment.
