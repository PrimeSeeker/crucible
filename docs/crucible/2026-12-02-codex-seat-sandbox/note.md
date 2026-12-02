Lane: very-small (operator-confirmed 2026-12-02)

# The seat on another host follows the read-only rule, not a forced sandbox

## Intent

A seat on another host is started with `codex exec -C <worktree> -s
read-only`, and its stdin tells it the sandbox refuses writes
(`skills/using-crucible/references/claude-code-dispatch.md`, **Seat on
another host**); the spec-campaign record says its sandbox enforces
read-only where a prompt cannot. Neither holds under a Codex config that
turns approval on.

Premise, measured on 2026-12-02 (codex-cli 0.172.0, Windows): the
2026-11-27 sessions that wrote under `-s read-only` ran with sandbox
`read-only`, but with approval policy `on-request` and the automatic
approvals reviewer, which their Codex config had set; the model requested
escalation, a reviewer session approved it, and the write ran outside the
sandbox. A probe with today's seat command reproduced it (the patch tool
wrote a file); with `-c approval_policy="never"` added, both a shell write
and a patch write were refused, and `-o` still saved the final message.

The rule a seat is under is that it does not change the shared tree, not
that its sandbox refuses writes: every seat on this host follows it as a
conduct rule, backed by the status check after each window, and runs
probe code under the workspace's `scratch/` (`docs/decisions/shared-tree.md`).
Forcing read-only on the Codex seat was stricter than that rule and cost
it those probes. So the seat on another host takes the rule every seat
takes: the dispatch stops forcing a sandbox and stops telling the seat
that one refuses its writes, and its sandbox and approvals are whatever
the operator's Codex config sets. The dispatch still tells it that its
final message, which `-o` saves, must be its full report.

No break: no path anyone reaches stops working. A seat under a config
that refuses writes behaves as before; under one that grants them, a
stray write into the tree voids the window, as any seat's does.

## Change list

- `skills/using-crucible/references/claude-code-dispatch.md`, **Seat on
  another host**: drop `-s read-only` from the command; the stdin line
  says the seat's final message is saved as its report, so must be the
  full report, in place of saying the sandbox refuses writes. The
  directory's word count does not rise (`TOTAL_CAP` has no headroom).
- `docs/decisions/spec-campaign.md`: the sentence on the seat's sandbox
  becomes the position above, with the measured bypass as its reason and
  the maintainer's choice as its basis; a `## Changes` line.
- `docs/backlog/codex-read-only-writes.md`: deleted, resolved.
- `tests/prose-budget.txt`: `using-crucible` lowered if the count falls.

## Acceptance

- `python -m pytest tests/` passes, its prose budget and total cap
  included.
- `test ! -e docs/backlog/codex-read-only-writes.md && ! grep -rln
  codex-read-only-writes README.md docs skills --exclude-dir=crucible`
  exits 0 (frozen feature folders keep their references).
- The one-time check is the probes above, made before this note; the
  reviewer judges the dispatch and record text against the Intent.

## Out of scope

- Enforcing the rule by sandbox for the Codex seat (pinning approval, or
  a sandbox writable only at scratch): offered and declined.
- The Codex host's own seats under `spawn_agent`, and the Codex dispatch
  reference.
- Whether a Codex seat's scratch probes succeed under a given config.
