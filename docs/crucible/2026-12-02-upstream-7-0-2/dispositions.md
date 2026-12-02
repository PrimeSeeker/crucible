# Upstream review, v7.0.1 → v7.0.2: dispositions

superpowers' changes from v7.0.1 to v7.0.2 (one release, 61 files), read
against crucible at 6a769c5 from the release notes and the diff. Upstream's
default branch held nothing beyond v7.0.2 on 2026-12-02. The dispositions
are those of the v7.0.1 review: **adopt**, **adapt**, **covered**,
**decline** (with the reason), **out of scope**.

The maintainer ruled on 2026-12-02: adopt the purpose question; the rest
stands as recommended below. The adoption is this feature's note.

## Brainstorming

| upstream change | disposition |
|---|---|
| ask the reason behind a request first, open-ended, with no example answers (#2644) | adapt: a purpose neither the request nor the context gathered states is asked first, open-ended; multiple choice where it fits stays for the questions after it (`docs/decisions/brainstorming-first.md`) |
| ask only where the answer would change what gets built and nothing answers it; otherwise state the call as a proposal; process steps are the agent's calls (#2644) | decline: crucible's runs on 0.38 showed no such failure (72 of 75 brainstorm-phase asks substantive), and the router's decision-ask test already leaves process choices to the controller |
| a nameable choice comes as options with a recommendation (#2644) | covered: 61 of the same 75 asks carried an explicit recommendation and 13 an implicit one; the router's decision ask requires one |
| a one-message short design when nothing is open (#2644) | decline: step 4 closes on the arrangement and the worktree, and the very-small lane is crucible's short path |
| read from how the person talks whether they want the technical choices (#2644) | decline: crucible's decision-ask test, not an inference from tone, decides what reaches the operator |
| recon done rather than offered; reopen nothing already decided (#2644) | covered: context gathering before any question; an incoming document's settled points stay settled; reversing an operator's ruling is a decision ask (`crucible:using-crucible` § Decision asks), and the brainstorm decision record holds what was settled in the dialogue |
| a text sketch of anything visual; pick and state the spec's location (#2644) | decline: crucible has no visual companion and its specs are read by agents; the feature folder's location is fixed |
| `start-server.sh --project-dir .` resolved (#2608) | out of scope: the visual companion is not carried |

## Hooks, helpers and the rest

| upstream change | disposition |
|---|---|
| the SessionStart hook starts no child processes (#2593) | covered: crucible's hook runs builtins only and no external command |
| `emit_json` ignores SIGPIPE and drops a failed write's error and status (#2593) | decline, as at v7.0.1: it hides a failed write, which crucible's hook reports |
| `run-hook.cmd` falls back to zsh; a PowerShell form of the hook command (#2594, #2592) | out of scope: crucible has no launcher, and the PowerShell form is for Copilot's hosts |
| SDD and executing-plans helpers: `-C DIR`, absolute paths, `task-brief` IDs and fences, Windows paths, the new `sdd-repo` (#2602, #2604–#2607) | out of scope: the helper scripts are not carried (`docs/upstream.md`) |
| systematic-debugging's creation log and pressure tests moved out of the skill, with a layout test (#2654) | covered: crucible never carried them |
| Copilot, Pi, Hermes, OpenCode and Muse fixes; Codex packaging scripts from a linked worktree (#2609) | out of scope: other hosts; crucible installs on Codex from its own marketplace |
