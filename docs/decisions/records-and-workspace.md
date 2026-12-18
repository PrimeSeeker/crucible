# Records and workspace

## Decision

**The feature folder.** A feature commits its spec and, on the standard route, its plan in one feature folder on the feature branch, where agents in other checkouts can read them: `docs/crucible/<YYYY-MM-DD>-<slug>/` by default, a root the project's instruction files name overriding the default, found by a birth step and a resolve step (`skills/redteaming/references/formats.md` § Feature folder). The spec is the agents' coordination artifact (`docs/decisions/the-spec.md`). A shipped spec is never silently edited: it stays as the forensic record, the exception being an umbrella's `umbrella.md`, edited in place until it closes (`docs/decisions/umbrellas.md`). In a pull request, the operator is asked whether the files the branch adds to its feature folder go in, told first that the branch's commits carry them anyway; an umbrella's own pull request leaves `umbrella.md` off that list (`crucible:finishing-a-development-branch § Step 5: Execute Choice`).

**The workspace.** A feature's process records live in `.crucible/<slug>/` at the root of the checkout the controller works in, ignored through a `.crucible/.gitignore` written by a prose provisioning step, with no host `.gitignore` edited (`skills/redteaming/references/formats.md` § Feature workspace root and layout). Nothing in it is committed or archived, and `.crucible/` holds workspaces only. SDD Setup looks for the workspace before its worktree and provisioning steps (`skills/subagent-driven-development/references/setup.md`). A workspace's life has three ends, SDD Finish, an umbrella's landing and the feature's abandonment, and each deletes it, at the first two only once the work left open has gone to its home or been dropped; an umbrella's closing review keeps one of its own. A workspace lost mid-feature restarts the in-flight phase from the committed spec or plan and `git log`. A later spec campaign or plan phase on the same workspace first sets the earlier one's records aside under a numbered name, and what they left open reaches SDD's Setup or an umbrella's landing (`crucible:redteaming` § Inputs and state; `skills/subagent-driven-development/references/setup.md`; `skills/brainstorming/references/umbrellas.md` § Landing).

**What is committed.** A feature's committed record is its spec, its plan and its commit messages, and its open items where the project's home for them is in the repository. Nothing summarizes a campaign or a feature into the repository, and nothing parses records to assemble one: open items list work left open, each with its source, not what the feature did. The records' process rules still bind, and their layout is guidance. The session transcripts hold the raw records for as long as the host keeps them (`README.md` § What it writes into your repository).

**Work left open.** What a phase leaves open travels to Finish in the ledger, SDD's Setup its only seeding writer on every route (`skills/subagent-driven-development/references/setup.md`; `docs/decisions/branch-review.md` for the `deferred-minor` entries). Crucible keeps no store of its own for open items. At Finish, after the operator's answer to the close readout, the work left open goes, each item with its source, to the home the project's instructions name, a user-level file's line naming the project counting, those instructions being the operator's word for it; where they name none, the close readout asks the operator where the items go or whether to drop them and offers to record the answer, and the workspace is not deleted before that answer (`skills/redteaming/references/formats.md` § Open items; `crucible:subagent-driven-development § Finish`). An umbrella sends its items the same way at its landing and its closing review (`docs/decisions/umbrellas.md`). A deferral counts as done only once it is in the home or dropped; no item is left only in the workspace. Brainstorming's context gathering reads the home, which is what makes open items found again (`crucible:brainstorming § Context gathering (before any question)`). This repository's `AGENTS.md` names `docs/backlog/` as its home, and has the controller check open items against its no-local-context rule before committing them.

**Finish.** SDD Finish runs in a fixed order, the close readout its decision point: record checks; the readout, listing the work left open, with the controller's call to keep or drop each question and each deferred minor and lead the terminal pass did not rule GONE and a keep-or-drop proposal for each parked finding and open ask, which only the operator drops, and ending with the landing ask or, where the controller judges more work is needed, that choice; the operator's answer, for which the controller waits; then the open items and the feature's umbrella mark, the suite, finishing, which carries out the answer without asking again, and deletion of `.crucible/<slug>/` and nothing else, where removing the worktree has not taken it. An answer asking for more work reopens the loop first, and Finish restarts; a discard skips the open items and the suite, finishing taking its typed confirmation before anything is deleted (`crucible:subagent-driven-development § Finish`; `skills/subagent-driven-development/references/finish.md`). A red run is a BLOCKER for the branch-review loop, never classified away, and one ruled not the branch's lets finishing proceed only on an answer that accepts it. The landing ask, with or without a close readout, is a go-ahead to land now by the path the project's instructions name, or, where they name none, asks how the project integrates and offers to record the answer; keep-as-is is no option, an answer that lands nothing leaving the branch and worktree in place (`crucible:finishing-a-development-branch § Step 4: The Landing Ask`). Finishing accepts a full run on exactly the HEAD being integrated whose output it can still show (`crucible:finishing-a-development-branch § Step 1: Verify Tests`). In a pull request the repository's conventions come first, and changing commits already made to meet one is the operator's decision; PR feedback is handled in the kept worktree under `crucible:receiving-review` (`crucible:finishing-a-development-branch § Step 5: Execute Choice`). A feature reads the repository's commit conventions before its first commit and hands implementers those beyond the instruction files (`crucible:using-git-worktrees`).

## Why

### The feature folder

The spec exists to align implementers, reviewers and redteamers in fresh
contexts; once the feature ships that coordination has ended, so the spec
stays as it was, a record of what was built against, and durable
knowledge goes to documentation instead (the design philosophy of
2026-08-06). (Basis: judgment, accepted by the maintainer.)

Committing on the feature branch is what makes the documents reachable:
the workspace is gitignored, and gitignored files do not reach a
worktree another agent works in. The maintainer ruled on 2026-08-07 that
retention beyond that is the project's business: committing every spec
forever had been an inherited habit, and review commits could outnumber
the code's. Upstream commits its specs to a default folder of its own
and lets a user's preference move them
(`superpowers/skills/brainstorming/SKILL.md`); crucible fixed its root for
a while and made it a default again on 2026-10-12, restoring that
override. (Basis: the maintainer's preference; external, for upstream.)

The birth and resolve steps match a folder name exactly, a date then the
whole slug: a `*-<slug>` pattern would also match
`2026-10-11-bar-<slug>`, and a new feature would resolve into a finished
one's folder. (Basis: judgment, accepted by the maintainer, 2026-10-11.)

The pull-request ask came on 2026-10-08. A branch's commits carry its
spec and plan, so a final commit removing them keeps them out of the
merged tree only. The maintainer then asked for a mode that never commits
them, judging the real fix to lie at the start of the work, and on
2026-11-04 closed that request, no project needing it being known.
(Basis: the maintainer's preference.)

A project that does need it should first try rewriting a copy of the
branch at push time, which needs no replacement for the pins the mode
would have to replace across about 16 skill files. One run on a tiny
repository, with `git filter-branch` (which git's own documentation warns
against), left no commit on the copy touching the folder, and the feature
branch and its revisions intact; merges from the base and a real worktree
are untried. It has limits. References into the folder dangle, as they do
after the removal commit: about a tenth of one project's tracked files
cite a feature folder. Commit messages citing a hash go stale, which only
a rewrite adds: at most 23 of 381 recent messages here and 3 of 400 in
that project. Fixes after a pull-request review land on the copy.
(Basis: measured, on thin data; judgment, an agent's proposal accepted by
the maintainer, for trying the route first; the maintainer's preference,
for recording its dangling references.)

An umbrella is the exception to that ask, since its children read it,
their marks included, on the base they branch from and land on: removed
from the merged tree, it would be gone for every child after it. The
trade-off is that a project keeping feature folders out of its merged
tree still keeps each `umbrella.md`; a child's own folder is asked about
like any feature's. (Basis: judgment, accepted by the maintainer,
2026-10-27.)

### The workspace

Upstream's SDD keeps a per-plan workspace,
`.superpowers/sdd/<plan-basename>/`, made by a script that writes a
self-ignoring `.gitignore`, and deletes it after the final review
(`superpowers/skills/subagent-driven-development/scripts/sdd-workspace`).
Crucible widened it to one workspace per feature, shared by the spec
campaign, the plan phase and execution. Archiving it was rejected on
2026-08-07: the maintainer judged that full archives would accumulate
heavily even on a small project. (Basis: external; the maintainer's
preference.)

Provisioning became a prose step on 2026-10-11, when the script that did
it was retired. Its two cautions are host facts, checked again on
2026-10-20 with git 2.56.0 on Windows: Windows PowerShell 5.1's `>`
writes UTF-16LE, and against a UTF-16LE `.gitignore` holding `*`,
`git check-ignore` exits 0 for the workspace directory and 1 for a file
inside it, so only the file-path form shows that git does not read the
file. (Basis: measured.)

A lost workspace costs at most the in-flight phase, since everything an
earlier phase settled is committed. A configuration file under
`.crucible/` was dropped on 2026-10-12: its history was empty in
crucible's own repository and in the one other project crucible had run
on, and a project states its wishes in its own instruction files, which
outrank skills. (Basis: measured; judgment, accepted by the maintainer.)

An umbrella's landing became the third end on 2026-10-27. An umbrella
takes no plan and no execution, so it never reaches SDD Finish, and its
workspace would otherwise outlive it; it is deleted before the landing,
after the campaign records are checked, as SDD Finish deletes a
feature's. (Basis: judgment, accepted by the maintainer.) An umbrella's
closing review, added on 2026-10-30, runs after that workspace and every
child's are gone, so it provisions one of its own under the umbrella's
slug, deleted once its findings have gone to their home or been
dropped (`docs/decisions/umbrellas.md`). (Basis: judgment, accepted by the
maintainer.)

The operator's request joined the workspace on 2026-11-01, as
`request.md`, after quoting it in committed feature folders published the
operator's messages: the workspace is uncommitted, reaches seats by path
and lives past the branch review, the last seat that reads the request
(`docs/decisions/the-spec.md`). (Basis: judgment, accepted by the
maintainer.)

Earlier campaigns' records are set aside since 2026-12-03. A successor
spec, an unfold or a return to brainstorming before a campaign's close
starts a new campaign on the same workspace, and its rounds were written
over the earlier campaign's: in a re-audit of one code project's runs,
one feature ran three spec campaigns in a day and the second's round-1
record was gone, rebuilt from its seat reports. Its deferrals and
rulings' trail went with it, and rehydration, resuming at the highest
record number, could land on the earlier campaign's round, which was read
from the text, not seen. Renaming the earlier directory at a campaign's
start changes no path a seat or template uses; numbering every campaign
from its start would have changed the generated templates' report paths,
and carrying the round count over would have broken round 0 and the cap's
arithmetic. What the earlier campaign left open reaches the ledger, or an
umbrella's landing, its source followed by its directory (`Spec (spec-1)`,
so the branch reviewer's rule for spec-phase items still applies), a stale
item being dropped at the close readout like any other. An unruled premise
ask is among it, since it bears on the request or the Intent, which a
successor keeps, and only the operator drops one; it counts as open while
the brainstorm decision record, which every later ruling enters and which
is never set aside, holds no ruling on it, since a set-aside record cannot
show a ruling given after it. Its contained amendments are not: they were
applied to a plan since replaced, and seeded as rulings they would read as
rulings the code contradicts. The plan phase takes the rule too, a
successor plan's phase writing the same `round-01/`.

What tells an earlier campaign's records from the current one's is the
file their headers name, read in the phase's own directory only, since a
plan phase's artifact is never the spec campaign's. Every route to a second campaign the skills
define reviews another file (a supersede's `design-2.md` or `plan-2.md`,
the plan for a successor spec being a successor plan wherever a plan
exists, an unfold's `design.md`, an early split's `umbrella.md`), while a
continuation, after compaction, in a new session or after an
interruption, reviews the same one. Three wordings that asked the
controller to tell a start from a resume each met a further case at the
next review: a supersede taken inside a running campaign, then a new
session continuing one; a fresh look found the difference already on
disk, in the field every record's header carries. A wrong continuation
loses nothing on disk, while a wrong set-aside restarts a live campaign
at round 0, so a case the file does not mark falls to continuing. That
case is a second campaign on an unchanged file: an early split the
operator declines at brainstorming's design step, bringing `design.md`
back, continues the stopped campaign, nothing overwritten and its rounds
counting on; asked about that case after accepting the file test, the
maintainer: "Yes, I guess" (2026-12-03). In the
observed incident each of the three campaigns reviewed
its own file (`folded.md`, `design.md`, `design-2.md`). An agent's
proposal, which the maintainer accepted, its limits refined by the branch
review and a fresh look, whose file test the maintainer accepted in place
of the start-or-resume wording first approved. (Basis: measured, one observed case; judgment,
accepted by the maintainer.)

### What is committed

Until 2026-10-10 a script parsed the agents' records into a committed
feature summary. The records are open input, and the parser grew a case
each time a review found a shape it misread: 720 lines on 2026-08-07,
3,014 by 2026-10-09, eighteen commits in that month's first nine days.
Measured on 2026-10-10 over the maintainer's session transcripts since
2026-08-01: the summaries were read 198 times, mostly by the session that
wrote them or by other production work, and two or three times to learn
what an earlier feature did. The record checks built into the summary
step, shipped on 2026-10-07, never fired in the 125 runs after.
(Basis: measured.)

From 2026-10-30 to 2026-11-01 a feature also committed an open-items
file in its feature folder; since then it commits its open items only
where the project's home for them is in the repository. Either way they
are a list the controller writes from the ledger as the operator's
answer left it, not a summary parsed from records, so the parser's cost
does not return (§ Work left open). (Basis: judgment, accepted by the
maintainer, the list's final form a call the maintainer left to the
agent.)

### Work left open

Until 2026-10-30 the close readout was the only hand-over of work left
open, and filing it was left to the operator or the repository's
conventions. The audit of the hypothesis-specs umbrella found what that
cost: in 4 of its 10 clusters of lost or unseen findings, findings
arrived after a batched landing approval, were handed over only in
chat, and were lost when Finish deleted the ledger
(`docs/decisions/evidence-and-findings.md` § The audit of the
hypothesis-specs umbrella). What earlier phases left open, such as work
a disposition sent to a follow-up outside the feature or a parked entry
the operator had not ruled on, had no carrier to Finish: the plan
phase's close seeded the ledger with routed items, contained amendments
and open premise asks only. (Basis: measured, for the audit, and by
reading the plan phase's close as it then stood, for the seeding.)

Where the work goes was settled in steps. The maintainer ruled out an
in-repository backlog as the default, "in-repo backlog is not a
universal pattern", and work left open was to be filed into the
project's own home for deferred work. That home was unknown to
crucible, and each spec round found holes in the rules for when filing
it was authorized and how long it was kept. The controller proposed a
file in the feature folder, which every project crucible runs in has;
the maintainer answered tentatively, "Possibly this by default,
overridable by instructions?", and after two further re-shapings left
the final form to the controller, which kept a default file overridable
only by instructions that name where open items go. (Basis: measured,
for the rounds' findings; the maintainer's preference, for no
project-specific home and, tentatively, for the override; judgment,
accepted tentatively by the maintainer, for the file, its final form a
call the maintainer left to the agent.) At the close readout of the
feature that set this default (2026-10-30), the maintainer said of
the file: "In retrospect, open items stored like this are
definitely going to be lost. Backlog, please, we'll find a better
location later." The maintainer sent that feature's work left open to
the backlog and left the default to be changed later. (Basis: the
maintainer's preference.)

The maintainer's brainstorm of 2026-11-01 settled it. A discoverable
default was sought first: an in-repository backlog is this repository's
own feature, which other projects may not want in their tree, and the
maintainer proposed the host's memory but doubted that it fits Codex,
whose memory is per user rather than per project. The maintainer then
proposed no default at all: keep the items in the workspace and ask the
operator, insistently, before its deletion where no home is configured.
A session that ends
unanswered leaves the workspace, so the question returns on its own; a
workspace deleted by a request outside the flow is not worth covering.
This repository names `docs/backlog/` as its home, as the maintainer had
asked for at the earlier close readout. (Basis: the maintainer's
preference.) The offer to record the answer in an instruction file, so
the question does not recur, and brainstorming reading the configured
home, so the items are found again, were the controller's proposals,
which the maintainer agreed to. (Basis: judgment, accepted by the
maintainer.)

Sending the items after the operator's answer lets the readout propose
keeping or dropping each item without a ruling per item. Items the
answer drops are not written: a project's home holds work still to do,
and the readout has named each one. (Basis: judgment, accepted by the
maintainer at that feature's close readout: the implementer's call, in
the feature that removed the default file, reading the Intent that open
items end in the project's home or the operator's drop.) Items in an in-repository home
are committed before the suite, as the umbrella mark is, so the suite
runs on the tree that lands. No review reads them unless the loop
reopens, so the readout lists every item, and this repository has the
controller check them against the no-local-context rule. The commit
adds a little work to every feature, which word counts do not show.
(Basis: judgment, accepted by the maintainer: writing after the answer,
the order and the commit before the suite, a call the maintainer left
to the agent.)

Since 2026-11-19 the deferred minors, leads and `## Questions` items are
the controller's to keep or drop: the readout states its call and why,
and the operator's answer may change any of them. A parked BLOCKER or
MAJOR, an unruled premise ask and an open `unstated break` ask keep a
proposal and are never the controller's to drop. In a read of sixteen
sessions of one code project, 29 such keep-or-drop choices drew one
departure from the controller's proposal. The controller's proposal,
approved with the design. (Basis: measured, by reader seats over the
session transcripts, which this repository does not hold, for the
count; judgment, accepted by the maintainer.)

Until 2026-11-03 the close that seeded the ledger, the plan phase's or the folded campaign's, wrote these items, contained amendments and open premise asks into SDD's ledger, and SDD's Setup seeded again whatever the ledger lacked: the same seeding written twice, with no incident behind the second writer. Setup, which creates the ledger and already seeded the very-small lane's carried lines, became the only writer, so the plan phase no longer writes into SDD's workspace and every route seeds the same way. An agent's proposal, on which the maintainer left the call to the agent. (Basis: judgment, accepted by the maintainer.)

### Finish

The suite runs before the workspace is deleted, because a failure found
afterwards has no ledger to land in (2026-10-07). A red run is handed to
the branch-review loop like any other BLOCKER: classifying it as not the
branch's own is a dispute, ruled as any other
(`docs/decisions/adjudication.md`), and since 2026-11-02 the operator
sees the red run with its ruling whoever made it, so a ruling of the
controller's own never lets finishing proceed by itself. Upstream's finishing runs the full
suite at its Step 1 every time
(`superpowers/skills/finishing-a-development-branch/SKILL.md`).
Crucible keeps upstream's point, that a run proves only the tree it ran
on, and relaxes the rule: a run on exactly the HEAD being integrated,
whose output can still be shown, counts, so finishing does not repeat
SDD Finish's run; the maintainer reported crucible's own suite taking 7
to 39 minutes in that day's lane runs. (Basis: external, for upstream;
judgment, accepted by the maintainer; measured, by the maintainer's
report, for the run times.)

The umbrella mark, added on 2026-10-27, comes before the suite so that
the suite runs on the tree that lands, mark included; a mark committed
after it would land untested. (Basis: judgment, accepted by the
maintainer.)

Until 2026-10-30 Finish ran the suite before the close readout and
deleted the workspace after it, and finishing then presented its menu
"exactly as written". The maintainer found that the flow "railroads
towards the merge very hard", while the close readout was already the
decision point in practice. It now comes before the suite, carries the controller's
recommendation, and waits for the answer; an answer asking for more
work reopens the loop before anything is written, deleted or run, and
finishing carries out the answer instead of asking again. Integration
stays the operator's decision: nothing lands, pushes, opens a pull
request or discards work without that answer. (Basis: the maintainer's
preference, for loosening the flow; judgment, accepted by the
maintainer, for its order.)

The order was written for answers that integrate. On a discard, it
would have deleted the workspace before finishing's typed `discard`
confirmation, and a discard never confirmed would have left the work
left open nowhere durable. A task review in the feature that wrote the
order found this; the controller ruled that the confirmation comes
before the deletion and that an unconfirmed discard counts as an answer
that chose no option, so Finish resumes at the open items and the
suite. (Basis: judgment, an agent's call the maintainer has not ruled
on: a controller's ruling within that feature, on a conflict its task
review found.)

Since 2026-11-24 the deletion follows finishing, and finishing's local
merge is a fast-forward. A branch first met a moved base at finishing's
merge, on the base, so a conflict or a red merged result surfaced where
no review reads and, until 2026-11-24, after the workspace was gone, the
reason the suite already ran before the deletion. Three branch-review
passes found a rule placed there unable to fire or to end; a fresh look
traced the three misses to the merge's place, not the rule's. Now a moved
base makes the fast-forward refuse, the controller brings the base into
the branch, merging it or rebasing onto it where the project prefers, and
Finish's suite runs again, a conflict resolved by hand taking a full-scope
pass first (`docs/decisions/branch-review.md`). A rebase rewrites the
commits that plans and records pin, so the pins name commits that never
reach the base; the umbrella record keeps children merging for that
reason (`docs/decisions/umbrellas.md`). Removing the worktree deletes the
gitignored workspace inside it, measured with `git worktree remove` on a
scratch repository, as are the fast-forward's refusal and its landing
after either way of bringing the base in; the deletion step covers a
workspace outside a worktree. Finishing's own typed confirmation precedes
any deletion on a discard, so Finish no longer takes it first. Deleting
after the merge was the maintainer's question, the fast-forward the fresh
look's proposal, rebasing allowed at the maintainer's word; a pull
request's later conflicts are the maintainer's, or separate work when
returned, in their words. (Basis: measured, for git's behaviour; the
maintainer's preference, for the deletion's order, rebasing and the pull
request's scope; judgment, accepted by the maintainer, for the
fast-forward.)

Since 2026-11-28 Finish looks at the base before its suite. With the
fast-forward's refusal as the only detector, a base that had already
moved cost two suite runs, the first on a tree that never lands; a
controller that knew its base had moved reported setting the order aside
to run the suite once. Where the answer chose a local merge and the base
holds commits the branch lacks, the base now comes in before the suite.
The look reads the local base only, and a base can move after it, so the
refusal stays the guard. Finishing with no close readout runs its tests
before an option is chosen, and keeps its order. How often a base moves
under a feature at its Finish is not measured. (Basis: a single incident,
reported 2026-11-28; judgment, accepted by the maintainer.)

Since 2026-12-07 the landing ask is a matter of when, not which, where
the project says how its work integrates: the close readout ends on a
go-ahead to land now by that path, with no menu, recommendation or case
against, naming anything unusual that stands against landing now; where
the project does not say, it asks how the project integrates, with no
pick, and offers to record the answer in an instruction file, as the
open items' home is recorded, so the question does not recur. Finishing
without a close readout asks the same way, a detached HEAD's go-ahead
being a push as a new branch for a pull request. Keep-as-is went from the
options: an answer that lands nothing takes finishing's no-option path,
which leaves the branch and worktree in place and reports where they are,
so nothing it reached is lost. The records question, finishing's test
gate and discard only on the operator's typed word stay as they were.
Why the landing carries no case against: `docs/decisions/operator-steering.md`
§ The case against a recommendation. (Basis: the maintainer's preference,
for leaving out the case against; judgment, accepted by the maintainer in
the brainstorm of 2026-12-07, for the rest.)

Repository conventions come first in a pull request (2026-10-08), with no
attempt to detect who owns the repository; a convention that rewrites
commits already made, such as sign-offs, is a history rewrite and the
operator's call, so since 2026-11-05 a feature reads the conventions
that shape commits before its first commit
(`crucible:using-git-worktrees`). PR feedback is handled
where the PR's reviewers and thread already form the loop, in the kept
worktree. (Basis: judgment, accepted by the maintainer.)

## Rejected

- **A mode that never commits the spec and plan**: no project is known to
  need it, and it would have to replace the pins (§ Why).
- **A committed feature or campaign summary**, per-round summary
  commits, and the parser, index and record checks that served them:
  rarely read, and costly to keep parsing open input (§ Why). Open items
  are no such summary.
- **The close readout as the only hand-over of work left open**, with
  filing left to the operator or the repository's conventions: work
  handed over only in chat was lost (§ Why).
- **A default home for work left open that crucible picks**: a
  project's own, such as an in-repository backlog, which not every
  project has or wants; an `open-items.md` in the feature folder, which
  the maintainer judged would be lost; or the host's memory, which on
  Codex is per user rather than per project (§ Why).
- **Archiving the workspace**: archives would pile up even on a small
  project (§ Why).
- **Living specs** kept true after the feature ships: a shipped spec is a
  forensic record, and durable knowledge goes to documentation (§ Why).
  The rejection covers a feature's spec once its feature ships. An
  umbrella is edited in place after it lands, because it holds an open
  effort's current state, and is frozen once it closes, but for its
  closing review's corrections (`docs/decisions/umbrellas.md`).
- **A configuration file under `.crucible/`**: no repository crucible
  ran on ever used one, and instruction files already outrank skills
  (§ Why).

## What a project may change

- The feature folder's root, named in its instruction files.
- Its pull-request conventions (template, commit-message rules, sign-off,
  hooks), which override crucible's defaults.
- Its merge gate, which SDD Finish and finishing run in place of the full
  suite.
- How its work integrates, a local merge or a pull request, named in its
  instruction files or recorded there from the landing ask's answer. With
  none named, the landing ask asks.
- Where open items go, named in its instruction files, a user-level
  file's line naming the project counting: an in-repository home on the
  branch, or an outside tracker as the instructions say. With none named,
  the operator is asked each time open items leave a workspace.

## Changes

- 2026-12-07: the close readout and finishing end on the landing ask: where the project's instructions say how work integrates, a go-ahead to land now by that path with no menu, recommendation or case against, naming anything unusual against landing now; where they don't, an ask how the project integrates, with no pick, offering to record the answer; keep-as-is is no longer an option, an answer that lands nothing leaving the branch and worktree in place; because where the project says how work integrates, landing is a matter of when, and a landing ask's case against had to be made up.
- 2026-12-03: a spec campaign or plan phase whose directory holds records naming another file first renames that directory `campaigns/spec-<n>/` or `plan-<n>/`, and what they left open reaches Setup's ledger or an umbrella's landing; because a later campaign wrote over the earlier one's records, a re-audit finding one round record lost.
- 2026-11-28: where the answer chose a local merge and the base already holds commits the branch lacks, Finish brings the base in before its suite, the fast-forward's refusal staying the guard; because a base already moved cost a suite run on a tree that never lands, and a controller set the binding order aside for it.
- 2026-11-24: SDD Finish deletes the feature workspace after finishing, no longer before it, a discard taking finishing's own typed confirmation, and finishing's local merge is a fast-forward, a moved base coming into the branch first and Finish's suite running again; because a conflict or a red merged result at finishing's merge surfaced on the base, where no review reads, after the workspace was gone.
- 2026-11-19: the close readout gives the controller's call to keep or drop each deferred minor, lead and `## Questions` item, which the operator's answer may change, in place of a proposal; parked BLOCKER or MAJOR findings, unruled premise asks and open `unstated break` asks keep a proposal and are never the controller's to drop; because in a read of sixteen sessions of one code project 29 such choices drew one departure.
- 2026-11-05: a feature reads the repository's commit conventions before its first commit, and hands implementers those beyond the instruction files, since meeting them only at a pull request made a sign-off a history rewrite.
- 2026-11-04: the rewrite route's basis says who raised what: the review of the lane that added it found both credited to an agent.
- 2026-11-04: the never-commit mode is closed, no project needing it being known; the record keeps rewriting a copy of the branch at push time as the route to try first, with its measured limits.
- 2026-11-03: SDD's Setup is the only writer that seeds the ledger with what earlier phases left open, contained amendments, open premise asks and `deferred-minor` entries, its forms moved into `skills/subagent-driven-development/references/setup.md`; the plan phase's and the folded campaign's closes no longer seed it; because the same seeding was written twice with no incident behind the second writer.
- 2026-11-02: a red suite at Finish may be ruled not the branch's by
  the controller as well as by the adjudicator; either way it goes to
  the operator with its ruling, and only the operator's acceptance lets
  finishing proceed (`docs/decisions/adjudication.md`).
- 2026-11-02: an umbrella's landing sends its campaign's
  `deferred-minor` entries and its decision asks still unruled, premise
  asks aside, with the work left open, since it has no ledger or branch
  review to take them (`docs/decisions/umbrellas.md`).
- 2026-11-02: what earlier phases left open no longer includes
  `deferred-minor` entries, which the close that seeds the ledger seeds
  under `## Deferred minors` for the branch review's triage; because
  that triage judges each against the code
  (`docs/decisions/fix-verification-and-merge.md`).
- 2026-11-01: the workspace holds the quoted request, `request.md`,
  written at brainstorm exit and deleted with the workspace; because
  quoting it in committed feature folders published the operator's
  messages.
- 2026-11-01: crucible keeps no store of its own for open items. They
  go to the home the project's instructions name or, with none named,
  where the operator's answer sends them, the readout offering to
  record that answer in an instruction file and the workspace kept until
  it comes; items the answer drops are not written; brainstorming reads
  the home; this repository names `docs/backlog/`. The maintainer's
  brainstorm resolved the 2026-10-30 view that the feature folder's
  `open-items.md` would be lost, and that default file is retired. At
  its close readout the maintainer accepted that dropped items are not
  written, and a home recorded in a user-level file counts as named.
- 2026-11-01: § Work left open names the maintainer's 2026-10-30 view
  that open items kept in the feature folder's file will be lost, and
  points to the backlog item that held the question; the file's basis
  reads accepted tentatively. The record had given the default as
  accepted without the maintainer's later doubt.
- 2026-10-30: the close readout is Finish's decision point, before the
  suite: it lists the work left open with a keep-or-drop proposal for
  each item and recommends one of finishing's options or more work; the
  answer's integration runs the open-items file and the umbrella mark,
  the suite, deletion and finishing, which carries the answer out
  instead of presenting a fixed menu; a discard takes finishing's typed
  confirmation before deletion, an unconfirmed one counting as no
  option chosen. Work left open is written to the feature folder's
  `open-items.md` unless the project's instructions name another home,
  and what earlier phases left open reaches Finish through the ledger;
  this reverses the close readout as the only hand-over, filing left to
  the operator, and a committed record of spec, plan and commits alone.
  An umbrella's closing review keeps a workspace of its own. The
  maintainer found finish too rigid, and the audit of the
  hypothesis-specs umbrella found work handed over in chat lost. SDD's
  Setup seeds a carried item or open premise ask the ledger lacks; the
  file's order and pre-suite commit are attributed to the delegated
  final form, and the discard ruling's basis is labelled an agent's
  call the maintainer has not ruled on.
- 2026-10-28: umbrellas (`docs/decisions/umbrellas.md`): an umbrella's
  landing as the workspace's third end, since an umbrella never reaches
  SDD Finish; the umbrella mark in SDD Finish before the suite, so the
  suite runs on the tree that lands; `umbrella.md` kept off the
  pull-request ask, since children read it from the merged tree; and the
  living-specs rejection scoped to a feature's spec after it ships, since
  an umbrella stays open after it lands.
- 2026-10-12: the feature folder: spec and plan committed on the feature
  branch under a default root a project may override, found by an exact
  birth and resolve match, a shipped spec never silently edited, and the
  pull-request ask about the folder's files.
- 2026-10-11: the workspace: `.crucible/<slug>/`, self-ignoring through a
  prose provisioning step checked on a file path, nothing committed or
  archived, found first by SDD Setup, a lost one restarting the
  in-flight phase.
- 2026-10-11: SDD Finish: record checks, the suite on HEAD, the close
  readout, deletion of the workspace alone, then finishing; finishing's
  reuse of a run on the exact HEAD, repository conventions first in a
  pull request, and PR feedback in the kept worktree.
- 2026-10-10: no committed feature summary and none of its record
  machinery; the spec, the plan and the commit messages are the
  committed record.
