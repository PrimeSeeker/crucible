# Working on crucible

Instructions for agents (and people) changing this repository. Crucible is a
process plugin for Claude Code, Codex and the Antigravity CLI: one canonical
skill tree serves every host, and per-host adapters map the host mechanics. What it is and how
to install it: `README.md`; the layout: `docs/dual-runtime.md`.

## Where things are

- `docs/dual-runtime.md` — the runtime separation, adapter references, model
  floor, upgrades and rollback.
- `docs/authoring.md` — rules for writing crucible's own files: anchor
  stability, the paired texts and the reference convention.
- `docs/decisions/` — the decision records: why crucible is as it is, one
  record per family of decisions, named by slug. A record states the
  current position and is edited in place when the decision changes. An
  edit that changes a decision or its reasoning adds a line to its
  `## Changes` in the same commit, `<YYYY-MM-DD>: <what changed, and why>`,
  which the branch reviewer checks; an edit that changes neither, such as
  a citation, wording or a cut of restated text, adds none, and its commit
  says what it did. A Decision points at procedure rather than restating
  it, and a position not yet cut takes that shape when an edit rewrites
  it. Git history is the log. The record shape and the rest of the rules:
  `docs/decisions/decision-records.md`.
- `docs/backlog/` — deferred work, one file per item, and the home for
  open items, the work a feature or an umbrella leaves open. Copy the
  shape of an existing item: title, observation, follow-up, and a link to
  the GitHub issue where one exists. An item states the current state,
  not a progress log. An item is a record, not a ruling: only a ruling it
  quotes from the maintainer is settled. A resolved item is deleted; a
  partly resolved one keeps only what remains open. What a run noticed
  about the process becomes an item unless the next agent would
  probably notice it and handle it cheaply. An open item joins
  the item it belongs to, or takes a file of its own; before committing
  open items, the controller checks them against the no-local-context
  rule (below).
- `docs/crucible/<date>-<slug>/` — one folder per feature: its spec, plan or
  lane note, or, for an effort of several features, its umbrella
  (`umbrella.md`). Frozen once the feature ships; follow-ups go to the
  backlog. An umbrella is edited in place until it closes
  (`skills/brainstorming/references/umbrella-children.md`).

## You are editing the process you run under

- The crucible your session runs is an installed copy, not this checkout.
  An edit here reaches no session until the install picks it up, so the
  current session never shows whether a skill change works.
- A skill change can change the rules under a feature in flight elsewhere.
  Update an install only when no feature is between its brainstorm and its
  finish.

## Authoring rules

- **Skills stay runtime-neutral.** Host mechanics (tool names, dispatch,
  model names) live only in the adapter pair
  `skills/using-crucible/references/<runtime>.md` and
  `<runtime>-dispatch.md`. Skills name a model role; the host map's
  **Model roles** entry names the models, and the one other site naming
  them is the agent generator's alias map (`MODELS` in
  `tools/instrument_agents.py`). `skills/writing-skills/SKILL.md` routes
  to each host's own skill tooling and guidance, so it names the hosts,
  and no model. The claude-ism scanner (`tests/claudeism_scanner.py`, run
  by `tests/test_claudeism_scanner.py`) checks shipped text for
  host-specific terms, Claude, Codex and Gemini model names included; its
  allowlist is `tests/claudeism-allowlist.txt`.
- **The seven dispatch templates and `agents/` are generated.** Never edit
  either by hand: edit the template's source beside it (`seat-prompt.md`'s
  is `seat-prompt.source.md`) or a shared reference
  (`skills/subagent-driven-development/references/seat-rules.md`, or `review-terms.md` beside it for the sections controllers also read), then
  run `python tools/instrument_agents.py write`. The suite runs its `check`
  mode.
- **Interpreters.** A hook's script is bash: a hook runs with no agent
  around it to recover from a missing interpreter. A script a workflow step
  runs may be stdlib Python, since the agent running it sees a failure and
  stops.
- **Always-loaded text has a budget.** The SessionStart envelope (router
  plus host map) stays under 10,000 characters, Claude Code's threshold for
  hook output (`hooks/README.md`; `tests/test_session_start.py`).
- **Every `SKILL.md` fits the compaction cut.** After compaction Claude
  Code re-attaches each invoked skill cut at about 20,000 characters, so
  each `SKILL.md` body stays at or under 18,000 characters
  (`tests/test_skill_size.py`): long step bodies move into references
  read at their step, the spine staying in `SKILL.md`
  (`docs/decisions/authoring-crucible.md`).
- **Where text goes.** `crucible:writing-skills § Reader cost` states
  the general rules. Their homes here: how a rule was learned (incidents,
  measurements, accepted trade-offs) goes in the decision records
  (`docs/decisions/`); host mechanics in the adapter pair (above); text
  about crucible's own text (where a rule lives, why a template omits
  something) in `docs/`. A seat template holds what its seat does and
  produces; rules seats share go in a shared reference (`seat-rules.md`, or `review-terms.md` for those controllers also read), each
  template taking by splice the sections its seat follows. Two exceptions, passages only some seats of an instrument take, live outside the template: the redteam seat's right-sizing and pre-pass duties (`skills/redteaming/references/panels.md`) and the branch reviewer's very-small-lane text (`skills/requesting-code-review/very-small-lane-review.md`); how each reaches its seat: `docs/decisions/instruments.md`.
- **The prose budget.** `tests/prose-budget.txt` holds each skill
  directory's word count of hand-edited text (a rendered template is not
  counted; its source is), and the suite fails when a count rises above it
  or falls more than 50 words below it. A commit that grows a skill raises
  its number, and its body says what the words buy or what went in
  exchange; one that shrinks a skill lowers it. The suite also fails when
  the skills' total passes `TOTAL_CAP` in `tests/test_prose_budget.py`,
  which sits 3,000 words above the total at its last move: stop and ask
  the operator whether to compact first or move it now. Either way it
  moves to the total then plus 3,000, and a compaction's landing moves it
  the same way, its go-ahead being the operator's word. Only the
  operator's word moves it, in a commit whose body quotes it. The branch
  reviewer checks it. A review of text that agents read counts excess as a
  finding (`crucible:writing-skills § Reader cost`).
- **No local context in committed text.** What this repository commits
  carries no personal paths, account names or email addresses, no
  description of a private install or setup, and nothing from the
  authors' other projects; examples use generic names and paths. The one
  exception: about a project, aggregate figures (its language, model
  family, sizes and duration, and measurements of crucible's own runs on
  it, such as token costs, rates, ratios and counts) and a description of
  what crucible itself did in a run on it may be published, never the
  project's name, domain, content or implementation details. Notes private
  to one machine go in the user-level instruction files. The branch
  reviewer checks it.
- **Tests assert text only where code or the host reads it,** and name that
  reader in a comment beside the assertion. Everything else is a structural
  check (a file, heading or anchor exists; references resolve; generated
  files match their source) or no test at all.

## Tests

`python -m pytest tests/` from the repo root: Python 3.10 or newer with
pytest, stdlib otherwise. The hook tests need bash; without it they skip and
print why. A skip is not a pass. The suite launches no model.

## Git

- Work in a worktree under `.claude/worktrees/` (gitignored), created with
  `git worktree add` from `master` on a branch named for the feature; never
  commit on `master` directly. A Claude Code session then enters it
  (`EnterWorktree`, its path as `path`), which keeps its agents' file edits
  out of the main checkout, and leaves it (`ExitWorktree`, `keep`) to land.
- One commit per logical change: a short subject, and a body saying what
  changed and why.
- Land on `master` by merging the branch, and only on the operator's
  go-ahead for that landing. Where `master` has moved, bring it into the
  branch by rebasing onto it, not merging.
- A feature's landing changes no version and updates no install.
- A trial puts landed work on the maintainer's installs, which follow
  `testing`: set the version in the four manifests to the next
  pre-release of the version the release will take (`0.38.0-rc.1`, then
  `rc.2`) in a commit landed on `master` as above, fast-forward `testing`
  to it, and update the installs. That version is the next minor once
  anything since the last release changes behaviour, the next patch until
  then. No tag, no GitHub release.
- A release is cut from what `testing` has run: on a branch from its tip,
  set the version in the four manifests to the pre-release's without its
  suffix; tag that commit `v<version>`; fast-forward `testing` and
  `stable` to it and merge it into `master`; publish a GitHub release
  with a few lines of notes. `stable`, the default branch, holds only
  releases.
- `testing` and `stable` each move only on the maintainer's word
  (`docs/dual-runtime.md` § Release metadata).
- Line endings are LF. `hooks/session-start` and `*.sh` must stay LF
  (`.gitattributes`); writers that emit CRLF on Windows will break the hook.
