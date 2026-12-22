# Git steps

## Decision

**Single invocations.** `crucible:finishing-a-development-branch`, and
`crucible:using-git-worktrees` in Steps 0–1 and its git fallback, run
every command as a single invocation: no shell program, no command
substitution, no captured variable, and in those worktree steps, whose
every command is a Git one, no pipe. The agent keeps each output itself,
compares the absolute paths `git rev-parse` prints, and substitutes
values into the next command;
finishing finds the main checkout from `git worktree list --porcelain`.

**Seats' git conduct.** An implementer stages changed paths by name,
never runs `git add -A`, `git add .` or a bare `git stash`, commits only
to its worktree's branch, and commits with the identity git already has,
setting none and reporting BLOCKED where none is configured
(`skills/subagent-driven-development/implementer-prompt.md` § Where You
Work). The controller commits nothing in a worktree while a dispatched
agent works there (`docs/decisions/shared-tree.md`).

**Finishing's guards.** A `git branch -d` that refuses after a local
merge means the merge did not take: the agent investigates and never
reaches for `-D`. A `git worktree remove` that refuses because the
worktree holds modified or untracked files is reported to the operator,
never forced past with `--force`. The local merge is a fast-forward
(`git merge --ff-only`): where the base has moved it refuses and changes
nothing, and the agent brings the base into the branch, merging it or
rebasing onto it where the project prefers, an umbrella's child always
merging, and tests the result before
landing it (`docs/decisions/records-and-workspace.md` § Finish). Force-deleting
a branch belongs to an explicitly requested, typed-out discard
(`crucible:finishing-a-development-branch § Step 5: Execute Choice`,
§ Step 6: Remove the Worktree), and a force-push to the operator's
explicit request (`crucible:finishing-a-development-branch § Step 5:
Execute Choice`, Option 2).

**Crucible's own repository.** Contributors work on a feature branch in
a worktree under `.claude/worktrees/`
(`docs/decisions/worktrees.md` § Why, Crucible's own worktrees), never
commit on `master` directly, and land on `master` by merging, each landing
on the maintainer's go-ahead, and bring a moved `master` into the branch by
rebasing onto it (the Git section of `AGENTS.md`). Line endings are LF
(`docs/decisions/authoring-crucible.md`).

## Why

### Single invocations

Upstream's two skills computed their values in POSIX shell, for instance
`GIT_DIR=$(cd "$(git rev-parse --git-dir)" 2>/dev/null && pwd -P)`
(`superpowers/skills/finishing-a-development-branch/SKILL.md`,
`superpowers/skills/using-git-worktrees/SKILL.md`), which does not run
where the agent's shell is PowerShell or no POSIX shell exists. The
design for crucible's Codex support (2026-08-09) required core
coordination to run without bash on Windows, and its worktree and
finishing skills to express individual Git operations; the rewrite landed
on 2026-08-15. On 2026-10-08 finishing's rule widened from a single Git
invocation to a single invocation, because one of its steps then ran a
Python script; that script is gone, and the steps still run the
project's test command and the forge's tooling. (Basis: external, for
upstream; judgment, accepted by the maintainer.)

### Seats' git conduct

The index is shared inside a worktree, so `git add -A`, `git add .` or a
bare `git stash` takes another party's work along with it; the staging
rule followed three such incidents in crucible's runs, recorded on
2026-10-04, and landed on 2026-10-05 trimmed to what they support. On
2026-08-23 an implementer committed under an identity taken from its
session context in place of the configured one; the rule against setting
one followed on 2026-10-07.
(Basis: measured, from three incidents; a single incident, for the
identity.)

### Finishing's guards

Git's own refusals name the flag that overrides them: checked on
2026-10-20 with git 2.56.0, a refused `git branch -d` hints
`git branch -D`, and a refused `git worktree remove` says to "use
--force to delete it". An agent that follows the hint throws away the
commits or the files the refusal protected. Upstream's flow ran both
commands with nothing said about a refusal; crucible's guards arrived
with the single-invocation rewrite on 2026-08-15. On 2026-10-15
`git merge --abort` was narrowed to a conflicted merge: after a merge
that completed, git refuses it ("There is no merge to abort"), and a
completed merge that fails its tests is, as upstream says, local and
recoverable. (Basis: measured, for git's behaviour; judgment, accepted
by the maintainer.) Both cases went on 2026-11-24 with the fast-forward,
after which the base never holds a merge nobody tested or reviewed.

### Crucible's own repository

Landing on `master` only on the maintainer's go-ahead for that landing
is the maintainer's own rule. `master` is where everything lands first:
a trial moves `testing` to a commit on it, and a release is cut from what
`testing` has run and merged back (`docs/decisions/releases.md`). (Basis: the maintainer's preference.)

A moved `master` comes into a feature branch by a rebase, the maintainer's
own practice, which finishing's local merge, a fast-forward since
2026-11-24, asks of a project that prefers one. Until then `master` had
not moved under a running feature, so every landing could fast-forward.
The cost: a rebase rewrites the commits a plan's spec pin and a feature's
records name, so those pins name commits that never reach `master` and
stop resolving once git collects them (`docs/decisions/records-and-workspace.md`
§ Finish). (Basis: the maintainer's preference.)

## Rejected

- **Shell one-liners or POSIX scripts for the Git flow**: the flow has to
  run where no POSIX shell exists (§ Why).
- **Forcing past a Git refusal** (`-D`, `--force`, a force-push) on the
  agent's own initiative: the refusal is protecting work (§ Why).
- **A staging rule for two sessions sharing one branch**: declined, with
  its reason, in `docs/decisions/rejected-machinery.md`.

## Changes

- 2026-12-22: crucible's own feature worktrees move from `.worktrees/` to `.claude/worktrees/` (`docs/decisions/worktrees.md` § Why, Crucible's own worktrees).
- 2026-11-24: crucible's own repository brings a moved `master` into a feature branch by rebasing onto it, on the maintainer's word, accepting that a rebase leaves spec pins naming commits that never reach `master`.
- 2026-11-24: finishing's local merge is a fast-forward, a refusal sending a moved base into the branch (merged, or rebased where the project prefers) before the result is tested; `git merge --abort` and the investigated red merge on the base went with it; because a conflict or a red merged result on the base surfaced where no review reads, and a red merge committed there had to be undone on the shared base (`docs/decisions/records-and-workspace.md`).
- 2026-11-03: the worktree skill's single-invocation rule covers Steps 0–1 and its git fallback, no longer its setup and baseline steps, which run the project's own commands: a minor loss under the maintainer's compaction mandate.
- 2026-11-02: finishing's Step 6 is named Remove the Worktree, so it is
  told apart from the step of SDD's Finish that deletes the feature
  workspace, both reached at one Finish; the force-push rule, which only
  a rationalization row stated, is stated in Option 2's body, which the
  record now cites (judgment, accepted by the maintainer).
- 2026-10-27: the identity incident no longer says whose address the
  seat used, which is private context.
- 2026-10-15: finishing's guards: no `-D` past a `branch -d` refusal, no
  `--force` past a `worktree remove` refusal, and `git merge --abort`
  for a merge stopped on a conflict only.
- 2026-10-11: git conduct: implementers stage by name with no
  `git add -A`, `git add .` or bare `git stash`, set no identity and
  report BLOCKED without one; no controller commit while a seat works;
  crucible's own repository on feature branches in `.worktrees/`,
  landing on `master` by merge on the maintainer's go-ahead.
- 2026-10-08: worktree and finishing steps as single invocations, with no
  shell program, command substitution or captured variable.
