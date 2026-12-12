# A dispatch passed the controller's commit attribution line to a seat on another model

## Observation

- The implementer's card has the controller put "the repository's commit
  conventions (`crucible:using-git-worktrees`), where they go beyond its
  instruction files" in [CONTEXT]
  (`skills/subagent-driven-development/implementer-prompt.slots.md`).
- On Claude Code the host gives each session a commit attribution line
  that names the session's model. It is not a convention of the
  repository, and a dispatched seat on another model has its own.
- On one project's very-small-lane run (2026-12-13) the controller, on
  the alternate role, wrote its own attribution line into [CONTEXT] as a
  commit convention. The implementer ran on the default role. It
  committed twice with the line it was given, then found the line named
  a model it was not, reset its two unpushed commits and committed them
  again with its own line, the tree unchanged. It reported this, and the
  ledger carries it as a departure.
- Nothing was lost. The cost was a rewrite of branch history by a seat
  and a departure line that had nothing to do with the change. No text
  the implementer reads says whether it may rewrite its own unpushed
  commits; the shared-tree rules
  (`skills/subagent-driven-development/references/dispatch-composition.md`)
  bind the controller.

## Follow-up

Weigh one clause where the dispatch for this host is composed
(`skills/using-crucible/references/claude-code-dispatch.md`, or the
card's [CONTEXT] line if it can be said without naming a host): an
attribution line the host gives a session is that session's own and is
never passed in a dispatch. Weigh against it that this is one run and
the slip was the controller's reading of "commit conventions"; a clause
pays only if the reading recurs. Separately, whether a seat may rewrite
its own unpushed commits could be answered in a clause of the
implementer's template; look for a second case first.
