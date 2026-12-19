Lane: very-small (operator-confirmed 2026-12-20)

## Intent

A wording micro-test (`crucible:writing-skills` § Micro-test wording
first) compares variants of a text over fresh agents' samples, and where
scoring takes judgment, a scorer who knows which variant it reads leans
the way it expects; at five samples a cell, a lean of one or two samples
decides the result. The section asks for hand-reading of flagged matches,
a control and repetitions, but neither for a key fixed before the samples
nor for blind scoring (GitHub issue #1). Item 4 is rewritten so that
judgment scoring runs against a key written before the first sample
returns, by a fresh agent told only the key and the outputs, the outputs
under neutral names with the text they quote from the guidance stripped
from every arm alike, each grade quoting the line it rests on, and the
controller checking each quote against the output its row names.

Premise, measured on the thirty samples of the 2026-12-19 wording test
recorded in `docs/decisions/the-spec.md` § Why, The premise (three cases,
two variants, five samples each), which that record calls not blind:

- The outputs gave the variant away: 29 of 30 wrote their run id into
  their text, and all 15 samples of the clause variant quoted it ("no run
  has shown"), against none of the 15 others.
- The stripping the issue proposes leaks by construction: replacing the
  variant's own text with a placeholder left the placeholder in all 15
  clause samples and none of the others. Replacing every run of four or
  more words copied from the whole skill, in both arms, left no literal
  echo of the clause; a paraphrase ("unshown") stayed in 2 clause samples
  and no other.
- A stand-in of the blind scorer: one fresh agent on the default role,
  given only the key and the thirty outputs stripped that way, under the
  shuffled names, graded each with a quote. It swapped the grades of two
  case-1 rows, which a search for each quote in its named file showed;
  corrected, its hits matched the hand scores exactly, 13 of 15 for the
  clause (5, 4 and 4) and 0 of 15 for the control. It cost about 208,000
  subagent tokens. A scorer swapping rows is on record once before, 2 of
  20 (`docs/decisions/fix-verification-and-merge.md` § Repeat hits).

Limits: one test, of one project, with a large effect, so the blind and
the hand scores could not differ much; one scorer run; one model.

No break: the change is text an author reads when it runs a micro-test.

## Change list

- `skills/writing-skills/SKILL.md` § Micro-test wording first: item 4
  rewritten in about this wording: "Score against a key written before
  the first sample returns. Where scoring takes judgment, a fresh agent
  scores blind, given only the key and the outputs: neutral names, and
  every run of four or more words quoted from the skill or template
  replaced in every arm (a placeholder in one arm marks it). Beside each
  grade it quotes the line the grade rests on; check each quote is in the
  output its row names, as scorers swap rows. Read every flagged match by
  hand, since template echoes and quoted counter-examples pass for hits;
  score programmatically if you like."
- `tests/prose-budget.txt`: writing-skills raised by the counted growth.
  The skills' total stays under `TOTAL_CAP`.
- `docs/decisions/authoring-crucible.md` § writing-skills: a paragraph
  with the premise's measurement and its limits; a `## Changes` line.
- `docs/decisions/the-spec.md` § Why, The premise: beside "The scoring
  was by one reader and not blind", one sentence that a blind re-score
  (2026-12-20) reproduced the hits; a `## Changes` line.

## Acceptance

- `python -m pytest tests/` passes; any skip is named with its reason.
- `python -c "import sys; sys.path.insert(0, 'tests'); from pathlib import Path; from test_prose_budget import count_words; n = count_words(Path('skills/writing-skills')); assert n > 2190, n"`
- `python -c "from pathlib import Path; import re; bad = [f for f in ('docs/decisions/authoring-crucible.md', 'docs/decisions/the-spec.md') if not re.search(r'^- 2026-12-20: ', Path(f).read_text(encoding='utf-8').split('## Changes')[-1], re.M)]; assert not bad, bad"`

## Out of scope

- A shipped stripping script: one sentence lets an author write its own.
- Programmatic scoring, which needs no blinding.
- Closing GitHub issue #1, after landing and on the operator's word.
