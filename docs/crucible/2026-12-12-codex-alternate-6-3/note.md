Lane: very-small (operator-confirmed 2026-12-12)

# Codex host map: the alternate role moves to `gpt-6.3-astra`

## Intent

The Codex host map names `gpt-6.2-astra` for the alternate role. Codex now
lists `gpt-6.3-astra` first and describes `gpt-6.2-astra` as previous
generation, so the map names a model crucible's own floor excludes. The
maintainer rules that the alternate moves to `gpt-6.3-astra`. The goal:
the host map names it and counts `gpt-6.2-astra` among the models the host
labels previous, the texts that state which models the roles name follow,
and the decision record says what the move rests on and what is
unmeasured.

The default and bounded roles stay: Codex lists no 6.3 model of the
default's line, and labels neither `gpt-6.2-sol` nor `gpt-6.1-terra`
previous or legacy.

What the alternate decides: the model of an agent a Codex session
dispatches on that role. A seat a Claude Code session starts on Codex
takes the default role
(`skills/using-crucible/references/claude-code-dispatch.md`, Seat on
another host), and Codex as a host is unmaintained (`docs/codex.md`
§ Status), so no run the maintainer makes changes model with this landing.

Premise, measured 2026-12-12 with `codex debug models` on codex-cli
0.177.1: `gpt-6.3-astra` is first on the list, described "Our most capable
and intuitive model."; `gpt-6.2-astra` is described "Previous generation
model for complex coding and professional work."; `gpt-6.2-sol` and
`gpt-6.1-terra` carry no previous or legacy label; the list holds no other
6.3 model. Not measured: `gpt-6.3-astra` in any role.

No break: nothing that ran on the old model stops working.

## Change list

- `skills/using-crucible/references/codex.md` § Model roles: the alternate
  becomes `gpt-6.3-astra`; the entry is read on codex-cli 0.177.1; the
  floor line's examples gain `gpt-6.2-astra` and drop the version the
  entry's first line already states, so the skill's word count does not
  rise.
- `tests/prose-budget.txt`: `using-crucible` follows the count.
- `docs/decisions/model-roles-and-effort.md` § Strong models, named by
  role: states the move, the maintainer's ruling, the measurement above
  and what is unmeasured; a `## Changes` line.
- `docs/codex.md` § Status, "The models", and
  `docs/backlog/codex-host-unmaintained.md`: each says the default and
  alternate roles name the 6.2 line's models; they follow.
- `docs/backlog/`: a new item. A model move edits every text that restates
  which models the host map's roles name; the follow-up is to have those
  texts point at the host map. The maintainer agreed to the direction and
  deferred it (2026-12-12).

## Acceptance

1. Each model the host map's Model roles entry names is on Codex's live
   list and not labelled previous or legacy there (a one-time check, since
   it reads the host's list; fails at `2bf7f63`, `gpt-6.2-astra` labelled
   previous):
   `codex debug models | python -c "import sys,json,re; ms={m['slug']:m['description'] for m in json.load(sys.stdin)['models']}; roles=re.findall(r'^- \*\*\w+\*\* \S+ \x60([^\x60]+)\x60', open('skills/using-crucible/references/codex.md',encoding='utf-8').read().split('## Model roles')[1], re.M); bad=[s for s in roles if s not in ms or re.match('Previous|Legacy', ms[s])]; print(roles,'bad:',bad); sys.exit(1 if bad or len(roles)!=3 else 0)"`
2. `python -m pytest tests/` passes.

## Out of scope

- The default and bounded roles' models, and any measurement of
  `gpt-6.3-astra`.
- The design-gate check's record (`docs/codex.md` § Status,
  `docs/decisions/runtime-adapters.md`): what it measured and left
  unmeasured stays as written, `gpt-6.2-astra` among it.
- Making the texts point at the host map: the new backlog item's
  follow-up.
- Whether Codex stays a host (`docs/backlog/codex-host-unmaintained.md`).
- The version and the installs: a trial follows the landing, separately
  (`AGENTS.md` § Git).
