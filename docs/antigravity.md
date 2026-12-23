# Crucible on the Antigravity CLI

Crucible on Google's Antigravity CLI (`agy`) as a host is unmaintained: it
installs, and its sessions reached the router and held the design gate in
the few runs made, but no further measurement is planned (§ Status). This
guide covers installing it, checking that it is the one router and that
sessions reach it, and rolling back. It was written on agy 1.6.2.

Companions: `docs/dual-runtime.md` (what the hosts share; releases and
versions), `hooks/README.md` (why crucible registers no hook here).

## One router at a time

Crucible's router, the `using-crucible` skill, decides which workflow a
session follows, and two routers in one session fight over that. Before
installing, turn off any other process router (superpowers, for one):
`agy plugin list` shows what is installed, and `agy plugin disable <name>`
turns a plugin off.

## Install

```bash
agy plugin install https://github.com/PrimeSeeker/crucible
```

The repository's default branch, `stable`, holds the latest release. To
take a tag or another branch, add it to the URL, as in
`https://github.com/PrimeSeeker/crucible/tree/v<version>`; to try a local
checkout, give its directory. To update, run the install again.

agy loads crucible's skills and skips the files under `agents/`, which are
written for Claude Code; `agy plugin validate` reports each as an error,
and nothing depends on them here. Crucible registers no hook on agy: a
session reaches it by reading the router.

**Start sessions on the default role's model** in crucible's host map
(`skills/using-crucible/references/antigravity.md`, Model roles), with
`/model` or `--model`: the agents it starts take their models from there,
but your session's is yours to set.

**Headless runs.** agy marks no `agy -p` run as unattended for crucible,
so one given feature work with crucible on stops to ask questions nobody
answers. Run `agy plugin disable crucible` before such a run and
`agy plugin enable crucible` after it. A review seat crucible itself
starts needs no switch: its prompt names its task, which held on the one
run checked.

## Check: routing

1. Open a fresh session and ask for a piece of feature work.
2. Watch its tool calls, not its own account of them. It reads
   `skills/using-crucible/SKILL.md` before its first task action, and
   `skills/using-crucible/references/antigravity.md` before it plans or
   dispatches.
3. Stop once you have seen it; the work need not be finished.

Routing is a rate, not a switch: repeat the check over several fresh
sessions. A session whose first task action comes before the router read
ran without crucible.

## Status

Unmaintained. What follows is one `agy -p` session each, on agy 1.6.2,
Windows 11, 2026-12-23, on `gemini-4-neon-high`, with a draft of this
port, and ages as agy changes.

- **Routing and the design gate.** Given one small feature request, the
  session read the router and brainstorming before any task action, and
  stopped to ask before changing a file.
- **A review seat,** the use expected to be common: given a filled
  branch-reviewer card, it read its template, found both planted defects
  and returned the whole report. Nothing but its prompt keeps such a seat
  read-only: an earlier session asked to write outside its repository was
  not refused. Started from Claude Code by crucible's own command, a seat
  also reviewed a real branch in a worktree and returned a whole report;
  its `git` needed agy's leave to run outside the sandbox, which agy gave
  unasked, no mode being set.
- **Dispatch.** A session started an agent, which had none of the
  session's context, received its result and resumed it.

Untested: an interactive session, anything past the design gate, agents in
parallel, compaction, a seat stopped by a usage limit, the alternate
role's model, the desktop app and the IDE.

## Rollback

1. Turn crucible off with `agy plugin disable crucible`, or remove it with
   `agy plugin uninstall crucible`.
2. Turn your previous router back on with `agy plugin enable <name>`.

Make both changes before starting a session. Going back to an earlier
crucible version is an install from that version's tag (§ Install), but
releases up to 0.38.0 carry no agy manifest: agy would convert them as
Claude Code plugins, which has not been tried.
