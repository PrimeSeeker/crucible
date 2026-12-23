# Runtime reference — Antigravity CLI

This host reads the user-level `AGENTS.md` and `GEMINI.md`, in `~/.gemini/` and `~/.gemini/config/`, and the project's, from the directory the session started in up to the repository root.

Its planning mode is plan mode (`/plan`, or `plan` among the modes).

## Operations

- **Load a skill** — read the listed skill's `SKILL.md` completely before any task action.
- **Track a checklist** — `update_steps`, one step per item. Where your tool list lacks it, keep the checklist in your messages; `manage_task` manages background processes, not a checklist.
- **Dispatch a fresh agent** — `invoke_subagent` with `TypeName` `self`: it starts with a clean context.
- **Wait** — end your turn: each agent's result arrives as a message that starts your next one. Never poll or sleep.
- **Parallel fan-out** — start each, then wait.
- **Select model** — `Model` on the dispatch; omitted, the agent inherits yours. Roles below.
- **Edit** — your file-writing and file-editing tools.
- **Shell** — `run_command`, PowerShell on Windows.
- **Worktree** — individual Git invocations through the shell. Leave a dispatch's `Workspace` unset: `branch` puts the agent in a worktree of its own, without the feature workspace.

## Model roles

Read on agy 1.6.2. A name carries its thinking level, so naming a model sets the effort too.

- **Default** — `Gemini Neon (High)`; `gemini-4-neon-high` to the command line's `--model`.
- **Bounded** — `Gemini Neon (High)`: nothing qualifies between it and the fast tier.
- **Alternate** — `Gemini Carbon (High)`; `gemini-4-carbon-high` to `--model`.

Never a fast tier (Gemini Helium, Gemini Hydrogen, the `flash` aliases), an Orchestrator, which hands work to one, nor a model this host lists as previous or legacy. Every model named as a role here qualifies.
