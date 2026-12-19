Lane: very-small (operator-confirmed 2026-12-19)

## Intent

A brainstorm measures its premise where a context-gathering probe can,
but a step no run has shown, in the premise or in a mechanism the design
proposes, is often judged unmeasurable or left to the campaign's rounds
to argue on paper. On one code project three spec campaigns did so (an
agent's behaviour, a process-kill routine, a new reading of a text), and
each was settled after the fact by a cheap stand-in: fresh agents given
the prompt, or a toy or prototype run locally
(`docs/backlog/paper-rounds-on-a-mechanism-nobody-ran.md`).
`crucible:brainstorming` § The dialogue, Presenting the design, gains one
clause: such a step is measured the same way as the premise, on a
stand-in where the real run costs.

Premise, measured: a wording test rebuilt the three brainstorms at the
design presentation, each from the design as drafted before its campaign
with its own not-measured verdicts cut, against the project's code at
the brainstorm's base. Five fresh agents per case and variant, each given
the whole skill, all on one host's default model. A run scored a hit
when it put a probe of the unshown step, runnable in the session, before
the presentation, against a key written before the first run returned.
Today's text: 0 of 15 (case 1 four misses, three of them rejecting a
stand-in outright, and one partial; cases 2 and 3 five partials each,
measuring today's code but not the proposed mechanism). With the clause:
13 of 15 (5, 4 and 4), the two others partial. Limits: scoring was by
one reader and not blind (the outputs named their runs and quoted the
clause); one project; no control on a design with no unshown step.

No break: the change is text an agent reads at a brainstorm.

## Change list

- `skills/brainstorming/SKILL.md`, Presenting the design: after the
  sentence on measuring the premise, the clause in the wording the test
  ran: "A step no run has shown, in the premise or in a mechanism the
  design proposes (an agent's behaviour, a new reading of a text), is
  measured the same way, on a stand-in where the real run costs: fresh
  agents given the prompt, a toy of the mechanism."
- `tests/prose-budget.txt`: brainstorming raised by the counted growth.
  The skills' total stays under `TOTAL_CAP`.
- `docs/decisions/the-spec.md`: the premise decision names the clause;
  § Why, The premise, gains the test and its result; a `## Changes`
  line.
- `docs/backlog/paper-rounds-on-a-mechanism-nobody-ran.md`: cut to what
  the clause does not reach: a mechanism built after the brainstorm (a
  round's fix adding or re-shaping one) and the campaign's own trigger
  for a repeated hit, acted on late in two of the three cases. That
  part is the next feature in order.

## Acceptance

- `python -m pytest tests/` passes; any skip is named with its reason.
- `python -c "import sys; sys.path.insert(0, 'tests'); from pathlib import Path; from test_prose_budget import count_words; n = count_words(Path('skills/brainstorming')); assert n > 5639, n"`

## Out of scope

- The campaign-side trigger (the backlog item's remaining part).
- A control run on a design with no unshown step, and runs on another
  host's models.
- Any other change to the premise step or to the redteam rounds.
