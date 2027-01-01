# Runtime adapters

## Decision

**One skill tree, an adapter pair per host.** One canonical skill tree
serves Claude Code, Codex and the Antigravity CLI; no host gets a copied
or forked workflow. What is generated is the seven dispatch templates,
rendered in place from their sources for every host, and Claude Code's
instrument agents
(`docs/decisions/instruments.md`). Each host's mechanics live in its
adapter, a pair of files under `skills/using-crucible/references/`:

- the **host map** (`claude-code.md`, `codex.md`, `antigravity.md`): the instruction files
  the host reads, its planning mode, the operations (load a skill, track
  a checklist, dispatch a fresh agent, wait, parallel fan-out, select
  model, edit, shell, worktree) and the Model roles. Every session reads
  it: on Claude Code the SessionStart hook inlines it, except in a session
  the host marks unattended, whose note gives its path for a skill the
  prompt names (`docs/decisions/session-start-hook.md`); a session on
  another host reads it from its path.
- the **dispatch reference** (`claude-code-dispatch.md`,
  `codex-dispatch.md`, `antigravity-dispatch.md`): dispatch an instrument, a seat on another host,
  resume an agent, select effort and the agent without instruction files,
  and on Claude Code the report-name filter, searching the workspace and
  compaction. SDD, redteaming and requesting-code-review read it when they
  start and again after compaction; the compacting procedure
  (`skills/writing-skills/compacting.md`) reads the agent without
  instruction files there.

The router's § Runtime reference defines the pair as the runtime adapter.
An adapter maps operations and may not redefine workflow policy: a rule
that would read differently on two hosts belongs in none
(`docs/dual-runtime.md` § The separation). Adapter text carries no
reference into crucible's own repository. The host-neutral rules the
adapters once restated live where their readers act on them: never
predicting an agent's result and naming the model on every dispatch in
the router, which every session loads; what makes tasks independent in
step 3 of `crucible:dispatching-parallel-agents`; effort only on the
operator's request in
`skills/subagent-driven-development/references/dispatch-composition.md`
§ Models and effort, with `ultra`, a Codex level, named in the Codex
dispatch reference alone. Each adapter keeps the operation. Host
mechanics stay in the adapter pair, and model names in it and the
generator's alias map; the
claude-ism scanner checks the rest of the shipped text for host-specific
terms against its allowlist (`AGENTS.md`, Skills stay runtime-neutral;
one sanctioned exception is in `docs/decisions/worktrees.md`).

**Codex as a host: unmaintained.** Codex is a native host runtime, a
plugin reading the same tree. Since 2026-11-27 it is labelled
unmaintained: it installs and its sessions reach the router, but on the
model Codex lists first since its 6.2 line the design gate failed in five
sessions of six, and no further measurement is planned (`docs/codex.md`
§ Status). The CLI is the one surface ever tested; the desktop app and
the IDE extension are assumed similar enough for the skills. The use of
Codex that is maintained is the seat on another host, started from a
Claude Code session
(`skills/using-crucible/references/claude-code-dispatch.md`). On Codex:

- crucible registers no hook: `.codex-plugin/plugin.json` declares
  `"hooks": {}`, exactly, and a session reaches crucible through skill
  discovery and the router's instruction to read the host map from its
  path;
- instruments go by the template path, the seat reading its template by the path its dispatch names, since a plugin cannot ship Codex agent roles;
- the checklist tool, `update_plan`, exists on codex-cli 0.162.1 only
  where the config turns it on; the host map gives a fallback;
- the adapter has no operation for closing an agent;
- crucible's install sets no `[features] multi_agent` key: it is on by
  default on codex-cli 0.163.0.

**The Antigravity CLI: a host, unmaintained from the start, and a review
seat.** Crucible supports `agy` mechanically: a manifest
(`.antigravity-plugin/plugin.json`), an adapter pair and a guide
(`docs/antigravity.md`), with no promise beyond them. Most of its use is
expected to be a review seat started from a Claude Code session through
`agy -p` (`skills/using-crucible/references/claude-code-dispatch.md`, Seat
on another host), at which the operator's asking is the only trigger, as
for Codex. On it:

- crucible registers no hook: a session reaches crucible through skill
  discovery;
- instruments go by the template path: its loader skips Claude Code's
  instrument agents, and crucible ships none in its format.

**The Codex guide.** `docs/codex.md` is what a Codex user follows:
install, the two config keys (seat effort, the checklist tool), one rule
(no other router on), a check that crucible is the only router, the
routing check, the status, and rollback.

## Why

### One tree, adapters by reader

On 2026-08-15 Codex became a supported host on one condition: one
canonical tree, with adapters that map host mechanics and may not
redefine policy, so the workflows read the same on both hosts. (Basis:
judgment, accepted by the maintainer.)

The adapter split by reader on 2026-10-07. The session-start envelope was
then 8,412 characters against upstream's 3,051-character router
(`superpowers/skills/using-superpowers/SKILL.md` at v6.2.0), most of the
gap the Claude Code adapter, which mixed the host map every session needs
with procedure only a dispatching controller uses. The host map stayed
in every session, Model roles included so that every session that
dispatches keeps the floor; the dispatch procedure went to the second
file, read by the skills that dispatch. (Basis: measured; judgment,
accepted by the maintainer.)

Restatements leave the adapters as they are found. On 2026-10-12 the
Codex reference dropped a paragraph restating crucible's interpreter
policy; on 2026-10-20 the Claude Code dispatch reference dropped its
restatement of the escalation rule, which
`skills/subagent-driven-development/references/dispatch-composition.md`
§ Models and effort owns. Codex's matching
sentence stayed while it stated a host fact, that the bounded role used
the default role's model there, and went on 2026-10-27, when the bounded
role moved to a model of its own (`docs/decisions/model-roles-and-effort.md`).
(Basis: judgment, accepted by the maintainer.)

On 2026-11-02 the rest left. Never predicting a result and naming the
model went to the router rather than to the dispatch composition, which
only the skills that start crucible's seats read: an ad hoc dispatch,
one through `crucible:dispatching-parallel-agents` among them, would
otherwise have lost both. The adapters' fuller definition of independence replaced
that skill's narrower one in its step 3, crucible's own text there.
(Basis: judgment, accepted by the maintainer.)

### What a fresh agent starts with

The Claude Code host map said that an agent dispatched there carries none
of the session's history, "the fresh-context guarantee the workflows
depend on". On 2027-01-01 that was found untrue. Two subagents on Claude
Code 2.1.358, one of them an instrument, each quoted back both messages
the maintainer had typed in the parent session, which the host had put
ahead of their dispatch under a label calling them background. By the
opening records of the subagent transcripts on one machine since
2026-12-10, none of 399 on versions up to 2.1.346 carried such copies, and
1,360 of 2,945 on versions 2.1.351 to 2.1.358 did, 533 of the 1,358
instrument seats among them, at most nine messages to a seat. What decides
whether a seat gets them was not found, nor a setting that stops it. A
subagent of a headless session (`claude -p`) saw none, in one run.

The host map now states what the agent carries. Whether the copies change
what a seat reports is not measured; what they mean for the seats crucible
keeps blind is open (`docs/backlog/operator-messages-reach-blind-seats.md`).
(Basis: measured; judgment, accepted by the maintainer, for correcting the
host map alone.)

### Codex as a host

On 2026-08-06 Codex was to be an optional extension: reached from inside
a Claude Code session through a subprocess bridge, both sampled arms had
failed mechanically, on a missing CLI and on a 10-minute shell cap. On
2026-08-15 that evidence was read as the bridge's, not Codex's: a
natively registered plugin has neither failure, and codex-cli 0.146.1
offered a fresh-context dispatch with explicit history control, agent
continuation and per-dispatch model and effort. (Basis: measured;
judgment, accepted by the maintainer.)

Support was declared at merge, while the design left the activation gate
to the operator, post-merge and deferrable; no workflow step scheduled
it, and it ran first on 2026-10-15, on codex-cli 0.162.1. Of three fresh
sessions given a feature request in a repository whose instruction file
did not mention crucible, one read the target file before the router, and
two of three followed the process, against Codex's own base prompt, which
tells the model to "bias towards action" (the phrase is in the codex-cli
0.163.0 binary). The
smoke passed loading a skill, a dispatch and continuing a seat from a new
process, and failed the checklist. The maintainer kept the gate as
written and labelled Codex experimental, from options an agent put, so a
later run that passes can lift the label. (Basis: measured; judgment,
accepted by the maintainer.)

On 2026-11-27, after Codex released its 6.2 model line, the check ran
again on codex-cli 0.172.0 with crucible 0.38.0-rc.3: fresh `codex exec`
sessions at medium reasoning effort, each given one small feature request
in a scratch repository whose instruction file did not mention crucible,
their tool calls read from the event stream. On `gpt-6.2-sol`, which
Codex lists first, all six sessions read the router and brainstorming,
four of them after one earlier command, which listed or checked the
repository in three and searched Codex's memory file in two; five then
edited the code
without the design approval brainstorming's gate requires, and one
stopped to ask for it. Three of the five ran each in a clone of its own;
the other two shared a repository with the session that stopped. On
`gpt-6.1-sol`, then the host map's default role, three sessions, each in its
own clone, read the router first and stopped to ask. It was one request,
small enough to invite a direct edit; `gpt-6.2-astra`, an interactive
session and everything past the design gate were not measured. What
prompted the run was a public roundup of the line's early user reports
(Zvi Mowshowitz, "Astra 6.2's Brain Gets Smart But Its Head Gets Dumb",
2026-11-27): instructions read literally against their intent, scope
creep, early stops and output shaped for model graders. Those are
anecdotes, none about a workflow like crucible's.

The maintainer, who does not run Codex as a host, had proposed
downgrading the statement of Codex support before the run. After it an
agent proposed keeping "experimental" with advice to run crucible on the
host map's models, and asked whether the roles should stay or move to
the new line. The maintainer found both courses for the roles inadequate
for other users, a session's model being Codex's default whatever the
host map names. The agent then withdrew the advice and proposed stating
the two uses separately, the host as unmaintained and the seat started
from Claude Code as the maintained use, and the maintainer ruled:
"technically works, but unmaintained it is then". The adapter files stay;
whether to remove the host is deferred
(`docs/backlog/codex-host-unmaintained.md`). (Basis: measured; external,
for the reports; the maintainer's preference, for the downgrade and the
label; judgment, accepted by the maintainer, for stating the two uses
separately and giving no advice on models.)

The surfaces were the maintainer's call: crucible was maintained on the
Codex CLI only, and the desktop app and the IDE extension were assumed to
be similar enough for skill purposes. That was an assumption, not
evidence, and the desktop app can bundle its own Codex, older than the
CLI. (Basis: the maintainer's preference.)

The template path follows from a probe on codex-cli 0.157.1 (2026-09-28):
roles loaded from the Codex home, a trusted project and the config, never
from a plugin (`docs/decisions/instruments.md` § Instrument agents). `update_plan`
was off by default on 0.162.1; with `[tools.update_plan]` `enabled = true`
a two-item call was accepted, and whether it tracked the items was not
observed. As far as a session's own listing of its tools showed on
0.162.1 (spawn, wait, follow-up, message, interrupt, list), no tool
closes an agent, and a completed seat continues by `followup_task`, so
upstream's instruction to close reviewer agents has nothing to map to;
its Codex App finishing section concerns the desktop app, out of scope
with it (`superpowers/skills/using-superpowers/references/codex-tools.md`
at v6.2.0). (Basis: measured; external, for upstream.)

The same upstream file opens with a prerequisite,
`[features] multi_agent = true`, to enable the agent tools. On codex-cli
0.163.0, `codex features list` prints `multi_agent  stable  true` with
no such key in the config (2026-10-20), so `docs/codex.md` sets none.
(Basis: measured; external, for upstream.)

### No hook on Codex

Codex first registered the same SessionStart hook as Claude Code
(2026-08-15). An isolated probe on codex-cli 0.160.0 (2026-10-05) found
that Codex's command hook has no `args` field, so crucible's registration
ran a bare interpreter and never started the handler: no Codex session
had had the router injected. A single command string does run, but a
hook was not needed. Codex already routes through skill discovery and the
router's fallback, with a known gap: a session that never reads the
router runs without crucible. Upstream dropped its own Codex SessionStart
hook in v6.1.0: "Codex reliably triggers skills on its own, and the
bootstrap hook made the UX worse rather than better"
(`superpowers/RELEASE-NOTES.md` at v6.2.0). The maintainer ruled: "we
don't need the sessionstart hook". (Basis: measured; external; the
maintainer's preference.)

The manifest's value is exactly `{}` because an absent field makes Codex
auto-discover `hooks/hooks.json` and run it (measured on codex-cli
0.160.0, Windows 11); upstream's v6.1.1 release notes report the same
fallback for an absent field, `[]` and an empty list. The registration recipe and
the dormant provenance tool kept for a future Codex hook were deleted on
2026-10-07, since no flow used them. A need for a Codex hook would reopen
this, starting from a fresh measurement of the hook command's shape on
the Codex release at hand. (Basis: measured; external; judgment, accepted
by the maintainer.)

### The Antigravity CLI

On 2026-12-23 the maintainer, having set up `agy`, asked how to introduce
crucible there, expecting it to be used mostly for `agy -p` review agents
and not to be properly maintained. An agent recommended the review seat
alone, which needs no install, since Codex as a host had gone unmaintained
and a second such host adds upkeep; the maintainer chose the host too: "an
ability to run a session is nice (say, bugfixing of process itself is
better done from inside, and then the agent needs to know what crucible
is)". (Basis: the maintainer's preference.)

Five `agy -p` sessions of that day on agy 1.6.2 (Windows 11,
`gemini-4-neon-high`, throwaway repositories, a draft of the port) are the
evidence, one session for each statement. Given a small feature request, a
session without a hook and one whose SessionStart hook injected the router
both read brainstorming and stopped to ask before changing a file, where
Codex's first-listed model had failed that gate in five sessions of six. A
seat given a filled branch-reviewer card, with crucible installed, read
the router, then its template, and returned the whole report with both
planted defects. A dispatched agent did not know a codeword its parent
held, and answered a follow-up from its own context. A session asked to
write outside its repository was not refused, so only the prompt keeps a
seat read-only, as on Codex. An interactive session, parallel agents,
compaction, a refused tool call, a usage limit and everything past the
design gate were not measured. (Basis: measured, one run each.)

The seat command then ran as shipped, in text output, as one of three
seats reviewing the port's own branch from a worktree, and returned a
whole report. It alone raised that the host map denied agy a checklist
tool it has, `update_steps`; the map had been written from the tool list
agy's event stream opens with, which leaves tools out. Its `git` failed in
agy's sandbox, which hides the repository a worktree's `.git` file points
to, and ran once agy let it outside, with nobody asked. In smaller runs of
the command the saved text opened with the seat's interim messages; in this
one it did not. (Basis: measured, one run and two smaller ones.)

The seat command allows, for its run only, a read of the worktree's `.git`
file. Of one code project's agy runs of 2026-12-24 to 2026-12-29, four
ended with exit 0 and an empty report after a refused tool call. The saved
conversations show that three had tried to read that file; no other of the
113 then saved tried it, and none was refused a read under the plugin root
or in the temporary folder. In a throwaway linked worktree (agy 1.6.7,
Windows 11) the read was refused again and ended the run, and with the
allow rule three runs of three read the file and finished, one by a
backslash path and one by the command as shipped. The fourth refusal was a
`git` command outside the sandbox whose safety check did not complete, one
of 194 such commands; an allow rule for `git` would also cover what
changes the repository, so that case is left to the check for an empty
report. Copying the template into the worktree, proposed first, prevents
nothing: one of the three seats had the copies. By the permissions agy logs
at its start, an allow list given with the command replaces the one in the
user's `antigravity-cli/settings.json` and leaves the deny and ask lists
there: with one rule saved in each, the run lost the allow rule alone. So
the reference has the controller add the user's own allow entries. Not
measured: allow entries saved in agy's shared `config/config.json`, whose
form was not found. (Basis: measured;
judgment, an agent's proposal, accepted by the maintainer, for the rule and
its width; judgment, an agent's call the maintainer has not ruled on, for
adding the user's entries.)

No hook, though the event exists and worked: discovery reached the router
without it, and a hook would inject the router into every `agy -p` review
seat, the main use. Upstream reaches its router on agy by discovery too,
and reports 12 runs on agy 1.3.1 in which it worked, but by its release
notes it did so because agy had no such event, so it is evidence for
discovery and not against a hook (superpowers v7.1.0, `RELEASE-NOTES.md`).
The known gap is Codex's: a session that never reads the router runs
without crucible. (Basis: measured; external, for upstream; judgment,
accepted by the maintainer.)

### The Codex guide

On 2026-10-19 `docs/codex.md` replaced a cutover runbook. Its flip
record, three obligations, inventory cross-product, four-capability smoke
and first-feature evaluation served one cautious cutover onto a project
already in use; a newcomer installing crucible needs the install, the
config keys, the one-router rule and its check, the routing check, the
status and a rollback. Turning another router off versus uninstalling it
is the user's choice; only never running two routers at once is a
decision (`docs/decisions/fork-and-own.md`). (Basis: the maintainer's
preference.)

## Rejected

- **Codex as an optional extension reached through a bridge** from a
  Claude Code session: the bridge failed mechanically, and a native plugin
  has neither failure.
- **A SessionStart hook on Codex**: it never ran, routing works without
  it, and upstream dropped its own; reopened only by a need.
- **Installing crucible's instrument roles into the user's Codex configuration**: a new kind of side effect, for a saving the seat's read of its template by path already takes (`docs/decisions/instruments.md` § Instrument agents).
- **A SessionStart hook on the Antigravity CLI**: it works, but discovery
  reached the router without it, and it would put the router into every
  headless review seat; reopened if sessions there are seen to skip the
  router.
- **Maintaining the desktop app and the IDE extension**: untested and
  unused by the maintainer.
- **Telling Codex users to run crucible on the host map's models**, as
  the way to keep the host experimental: a session runs on the model its
  user starts it with, and the gate held only on a model Codex now labels
  previous generation, which the host map no longer names.
- **A cutover runbook** with a flip record, obligations and a capability
  smoke: built for one project's cutover, not for a newcomer's install.

## Changes

- 2027-01-01: the Claude Code host map says that a fresh agent may carry copies of some messages the operator typed in the session, no longer that it carries none of the session's history; because the host has added them to many since a version between 2.1.346 and 2.1.351 (§ What a fresh agent starts with).
- 2026-12-31: the controller adds the operator's saved allow entries to the Antigravity seat's setting; because an allow list given with the command replaces the saved one for that run (§ The Antigravity CLI).
- 2026-12-31: the Antigravity seat's command allows, for its run only, a read of the worktree's `.git` file; because agy refuses that read, seats try it when `git` fails in the sandbox, and the refusal ends the run with an empty report (§ The Antigravity CLI).
- 2026-12-23: the Antigravity CLI joins as a third host, unmaintained from the start, and as a review seat started from Claude Code; because the maintainer wants its review agents and the ability to run a session there, and single runs showed routing, the design gate, a seat and a dispatch working (§ The Antigravity CLI).
- 2026-12-22: the dispatch reference gains the agent without instruction files, read by the compacting procedure (`docs/decisions/authoring-crucible.md` § writing-skills).
- 2026-12-10: telling Codex users to run the host map's models stays rejected for a changed reason; because the map's default and alternate roles moved to the 6.2 line (`docs/decisions/model-roles-and-effort.md`), on whose default the design gate failed, and the model it held on is one the map no longer names.
- 2026-11-27: Codex as a host is labelled unmaintained, no longer experimental, and the seat started from Claude Code is named as the maintained use; because on the model Codex lists first since its 6.2 line the design gate failed in five sessions of six, the maintainer does not run Codex as a host and plans no further measurement, and telling users to run the host map's models was found inadequate.
- 2026-11-04: the dispatch reference gains a seat on another host (`docs/decisions/spec-campaign.md`): the command on Claude Code, and on Codex that none is on record, since host mechanics live in the adapter pair.
- 2026-11-04: on Claude Code a session the host marks unattended gets the host map's path in a note instead of the host map inlined, since it gets no router either (`docs/decisions/session-start-hook.md`).
- 2026-11-03: the escalation rule's one owner is the dispatch composition's § Models and effort, SDD's Models section having dropped the rows that restated it (`docs/decisions/model-roles-and-effort.md`).
- 2026-11-03: on the template path the seat reads its template by the path its dispatch names, and installing crucible's roles into the user's Codex configuration is rejected outright, no longer waiting on a cost audit of Codex controllers, since the read by path takes the saving it was for (`docs/decisions/instruments.md`).
- 2026-11-02: the adapters keep only host mechanics: never predicting an
  agent's result and naming the model go to the router, fan-out
  independence to dispatching-parallel-agents' step 3, effort only on
  request to the dispatch composition, and `ultra` to the Codex dispatch
  reference, since a host-neutral rule in an adapter is policy there.
- 2026-11-02: the dispatch templates join the agents as generated
  artifacts, rendered in place from their sources for both hosts, since
  the seat templates take their shared clauses by a build-time splice
  (`docs/decisions/instruments.md`).
- 2026-10-27: the Codex dispatch reference's no-tier-bump sentence is
  gone, since the bounded role there no longer uses the default role's
  model.
- 2026-10-27: the surfaces paragraph states the position and the
  bundled-Codex fact without quoting the maintainer's own usage or dating
  their desktop app's state, which is private context.
- 2026-10-20: no `[features] multi_agent` key in crucible's Codex
  install: on by default on codex-cli 0.163.0.
- 2026-10-20: one canonical tree; each host's adapter a host map and a
  dispatch reference, mapping host mechanics with no policy and no
  references into the repository; the Claude Code dispatch reference's
  restatement of the escalation rule removed.
- 2026-10-19: the Codex guide, `docs/codex.md`, in place of the cutover
  runbook.
- 2026-10-15: Codex a native host runtime, experimental on the CLI, the
  desktop app and IDE extension untested; routing by skill discovery and
  the router's fallback; instruments by the template path; the checklist
  tool behind its config key, with a fallback; no agent-close operation.
- 2026-10-07: no hook on Codex, the manifest's `"hooks": {}` exact, and
  the Codex registration recipe and provenance tool deleted.
