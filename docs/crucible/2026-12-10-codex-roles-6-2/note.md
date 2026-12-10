Lane: very-small (operator-confirmed 2026-12-10)

# Codex host map: the default and alternate roles move to the 6.2 line

## Intent

The Codex host map names `gpt-6.1-sol` for the default role and
`gpt-6-astra` for the alternate, both of which Codex labels previous
generation; they stay as a standing exception to crucible's own floor,
pending evidence on the 6.2 line as a review seat
(`docs/decisions/model-roles-and-effort.md`,
`docs/backlog/codex-seat-model-trial.md`). The maintainer now rules that
both roles move to the 6.2 line. The goal: the host map names
`gpt-6.2-sol` and `gpt-6.2-astra`, the exception goes from every text that
states it, and the records say what the ruling rests on and what stays
unmeasured.

What a role's model decides: the model of an agent a Codex session
dispatches, and of a seat a Claude Code session starts through `codex exec`
(`skills/using-crucible/references/claude-code-dispatch.md`, Seat on
another host). It never decides the model a Codex session itself runs on,
which its user sets (`docs/codex.md` § Status, "The models"). The
design-gate check of 2026-11-27 measured that session model, so it does
not bear on the seat.

Premise, measured 2026-12-10 from the round records of one code project's
spec campaigns run between 2026-11-27 and 2026-12-09, on which its
operator had a `gpt-6.2-sol` seat added:

- By the controllers' merged finding lists, the 6.2 seat raised 7.6
  findings a seat-round over 12 seat-rounds, 3.2 of them alone; the 6.1
  seat 1.6 over 8, 0.1 alone. In the four first rounds where both read one
  spec revision, 6.2 raised 7, 10, 7 and 7 merged findings and 6.1 raised
  1, 2, 1 and 1. Whether the paired cards matched was not checked.
- The spec changes that followed findings only the 6.2 seat raised (36)
  and findings only Claude seats raised (33) were each judged by two
  judges blind to the source. Of the 72 votes on the 6.2 seat's changes
  one called a change overbuild, and none of the 66 on the others; both
  judges called 7 changes needed in each group. Both judges called 18 of
  the 36 an added case or guard, against 4 of the 33.
- Not measured: how much of either line's reports holds against the files,
  from one card (the backlog item's follow-up); the branch-review passes a
  6.2 seat sat on; `gpt-6.2-astra` as a seat; a Codex session dispatching
  on either 6.2 model. Every one of those campaigns ran under its
  operator's standing caution about the line, so its effect is not
  separated.

The same records bear on the cap item
(`docs/backlog/campaign-early-stop-investigation.md`): in three campaigns
the record states that a round ran, at the operator's request, past the
stop the controller had called. Those rounds merged 3, 1 and 4 major
findings and 4, 9 and 5 minor ones; each record states that the round's
fixes re-shaped no mechanism. Nothing was scored against what the work met
after code.

No break: a seat started from Claude Code takes the new default on the
next dispatch after an install updates; nothing that ran on the old models
stops working.

## Change list

- `skills/using-crucible/references/codex.md` § Model roles: the default
  becomes `gpt-6.2-sol`, the alternate `gpt-6.2-astra`; the bounded role
  stays; the entry is read on codex-cli 0.174.0, and its floor line names
  the models that list labels previous or legacy; the sentence stating the
  exception goes. The default's weak-spots clause stays as written.
- `tests/prose-budget.txt`: `using-crucible` follows the count.
- `docs/decisions/model-roles-and-effort.md`: the Decision loses its
  exception sentence; § Strong models, named by role states the move, the
  maintainer's rulings, the measurements above and what is unmeasured,
  the weak-spots clause among it; a `## Changes` line.
- `docs/decisions/runtime-adapters.md`: § Codex as a host and § Rejected
  no longer call `gpt-6.1-sol` the host map's default or the map's models
  previous generation; a `## Changes` line where a reason changes.
- `docs/codex.md` § Status and `README.md` § Codex: the same two
  statements follow.
- `docs/backlog/codex-host-unmaintained.md`: the exception bullet goes;
  the follow-up's trigger names the model the gate held on.
- `docs/backlog/codex-seat-model-trial.md`: deleted, settled by the
  ruling; the comparison it asked for is recorded as not run.
- `docs/backlog/campaign-early-stop-investigation.md`: the three rounds
  past a called stop join its observations; the item stays open.

## Acceptance

1. Each model the host map's Model roles entry names is on Codex's live
   list and not labelled previous or legacy there (a one-time check, since
   it reads the host's list; fails at `ff794ee`, two models labelled
   previous):
   `codex debug models | python -c "import sys,json,re; ms={m['slug']:m['description'] for m in json.load(sys.stdin)['models']}; roles=re.findall(r'^- \*\*\w+\*\* \S+ \x60([^\x60]+)\x60', open('skills/using-crucible/references/codex.md',encoding='utf-8').read().split('## Model roles')[1], re.M); bad=[s for s in roles if s not in ms or re.match('Previous|Legacy', ms[s])]; print(roles,'bad:',bad); sys.exit(1 if bad or len(roles)!=3 else 0)"`
2. The resolved item is gone and nothing outside the frozen feature
   folders cites it (fails at `ff794ee`):
   `python -c "import subprocess,sys; o=subprocess.run(['git','grep','-l','codex-seat-model-trial','--','.',':!docs/crucible'],capture_output=True,text=True).stdout; print(o or 'none'); sys.exit(1 if o.strip() else 0)"`
3. `python -m pytest tests/` passes.

## Out of scope

- The bounded role's model, and any measurement of the 6.2 models.
- Whether Codex stays a host (`docs/backlog/codex-host-unmaintained.md`).
- The cap of four rounds and the stop rule.
- A review seat's handling rules: how a controller weighs a seat's
  findings, remedies and forecasts is unchanged.
