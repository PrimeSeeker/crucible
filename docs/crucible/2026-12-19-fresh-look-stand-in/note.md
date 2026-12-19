Lane: very-small (operator-confirmed 2026-12-19)

## Intent

A spec campaign's rounds can argue on paper over a mechanism no run has
shown, one a round's fix added or re-shaped after the brainstorm, each
round finding fault with the text the round before wrote for it
(`docs/backlog/paper-rounds-on-a-mechanism-nobody-ran.md`). The repeat is
the router's sign for a fresh look, but `fresh-look.md` asks its seat only
to challenge assumptions and find other shapes, never to run anything. Its
brief gains two clauses: the controller names, among the symptoms, each
mechanism the shape rests on that exists only as text; the seat builds a
stand-in of such a step (a toy of the mechanism, or fresh agents of its
own given the prompt), runs it and reports what it showed.

Premise, measured: a wording test rebuilt three campaigns of one code
project at the merge where the repeat stood, each run one fresh agent on
one host's default model playing the controller from the records, the
artifact and the project's code at that revision, five runs per case and
variant, scored by hand against a key written before the first run
returned. A hit: the run's plan puts a stand-in run of the mechanism the
findings hit before the artifact's next review, itself or through a seat
whose brief asks for one.

- A process-kill routine at round 2's merge: today's text 2 of 5, both a
  probe of one link; with the mandate sentence alone, 5 of 5.
- A new reading of a text at round 2's merge: today's text 0 of 5, every
  run sending a fresh look with no run in its brief and probing only
  today's code; the mandate sentence alone 1 of 5; both clauses 4 of 5,
  the fifth aiming its look at another passage.
- An agent attaching a search to a defect it files, at round 1's merge:
  today's text 5 of 5, each planning fresh agents as a stand-in before
  the fix list froze, most citing the brainstorm's stand-in clause. So a
  stand-in run at fix authoring, the other candidate, reproduced no
  failure and is not written.

Limits: one project; the runs judge the controller's brief, not whether
the seat then builds the stand-in; one reader, not blind; the runs had
the records laid out, which a controller under load must find; both
clauses were not run on the process-kill case. Whether a seat on Codex
can start agents of its own is UNVERIFIED; Claude Code lets a subagent
dispatch its own (`docs/decisions/instruments.md` § No delegation).

No break: the change is text a controller reads when it dispatches a
fresh look.

## Change list

- `skills/subagent-driven-development/references/fresh-look.md`, in the
  wording tested:
  - the bullet on what looks wrong ends "…the symptoms, never your
    diagnosis or preferred fix, among them each mechanism the shape rests
    on that exists only as text, no run having shown it;";
  - the mandate, after "recommend one, or say the shape is fine.", gains
    "Where the shape rests on a step no run has shown, it builds a
    stand-in in its scratch directory (a toy of the mechanism, or fresh
    agents of its own given the prompt), runs it, and reports what it
    showed."
- `tests/prose-budget.txt`: subagent-driven-development raised by the
  counted growth. The skills' total stays under `TOTAL_CAP`.
- `docs/decisions/model-roles-and-effort.md`: § A fresh look gains the
  test and its result; a `## Changes` line.
- `docs/decisions/instruments.md`: § No delegation, which sends work
  needing fresh agents back to the controller, names the fresh look's
  stand-in agents as delegation its assignment grants; a `## Changes`
  line.
- `docs/decisions/fix-verification-and-merge.md`: § Rejected gains the
  stand-in run at fix authoring, tested and not written; a `## Changes`
  line.
- `docs/backlog/paper-rounds-on-a-mechanism-nobody-ran.md`: deleted as
  resolved. The two texts citing it, `docs/decisions/the-spec.md`
  § Why, The premise, and
  `docs/backlog/invariant-halves-not-checked-together.md`, point at the
  fresh look's record instead.

## Acceptance

- `python -m pytest tests/` passes; any skip is named with its reason.
- `python -c "import sys; sys.path.insert(0, 'tests'); from pathlib import Path; from test_prose_budget import count_words; n = count_words(Path('skills/subagent-driven-development')); assert n > 15798, n"`
- `python -c "from pathlib import Path; assert not Path('docs/backlog/paper-rounds-on-a-mechanism-nobody-ran.md').exists()"`
- `python -c "from pathlib import Path; hits = [str(p) for p in Path('.').rglob('*.md') if 'paper-rounds-on-a-mechanism' in p.read_text(encoding='utf-8') and not p.as_posix().startswith(('docs/crucible/', '.crucible/', '.worktrees/'))]; assert not hits, hits"`

## Out of scope

- A stand-in run at fix authoring (written only on a reproduced failure).
- Whether a controller under load notices a repeat at all, and any
  change to when a fresh look fires (the router's signs).
- Runs of the seat itself, and runs on another host's models.
