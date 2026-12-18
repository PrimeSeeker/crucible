Lane: very-small (operator-confirmed 2026-12-18)

# A readout with decision asks quotes the seats' verdict lines

## Intent

The operator answers decision asks from the round readout alone, and the controller writes both the readout and its asks. On one code project, a round's readout (2026-12-13) presented the controller's own judgment, cutting one half of a design, as what the review had found. Two of that round's three seats had closed with verdicts that the design was sound or fit to plan after corrections, and nothing in the readout showed it. The operator answered the ask, and only the terminal pass, after the answer, caught the mismatch (`docs/backlog/record-states-the-controllers-view-as-a-seats.md`).

Goal: a round readout carrying a decision ask quotes, as written and before the asks, the first line of the `## Verdict` of every seat of that round, so the operator sees the seats' own overall read beside the controller's account of it. The rule binds every readout `skills/redteaming/references/round-readout.md` governs; a round whose readout carries no decision ask quotes nothing.

Premise, measured by a wording test on the two recorded cases (20 fresh writers, 5 per case on today's reference and 5 on the new sentence):

- First case (the cut above): with today's reference, 4 of 5 readouts presented the cut as the review's finding, and 1 of 5 let the operator see the seats' verdicts. With the sentence, 0 of 5 and 5 of 5; four of five also set the seats' verdicts against the cut in the ask's case against it.
- Second case (2026-12-15, an ask that dropped half of an earlier premise finding): today's reference did not reproduce the failure (0 of 5, one partial), so the companion sentence tested with it, a premise ask quoting its finding's `## Index` claim, is not written.
- Cost: readouts carrying the sentence ran 16 to 19% longer; the quoted lines are about 150 words for three seats.

Break: none.

Non-goals: the terminal pass's template and what it reports are unchanged; the readout's other items are unchanged; nothing changes outside the spec campaign's and plan phase's readouts.

## Change list

- `skills/redteaming/references/round-readout.md`, the decision-asks item: the sentence above.
- `tests/prose-budget.txt`: `redteaming` raised by the words added.
- `docs/decisions/fix-verification-and-merge.md`: the Decision's readout paragraph gains the rule; § Readouts and the trace records the cases and the wording test; Rejected gains the premise-ask quote (tested, failure not reproduced) and verdict lines from every round an ask's findings come from (four of five writers flagged the earlier rounds a carried ask pulled in; the operator chose the round's own seats); a `## Changes` line.
- `docs/decisions/terminal-pass.md`: Rejected gains a fourth reported kind, a ruling whose stated reason misstates its seat, with its reason; a `## Changes` line.
- `docs/backlog/record-states-the-controllers-view-as-a-seats.md`: deleted.

## Acceptance

- `python -m pytest tests/` passes.
- `python -c "import os,sys;sys.exit(os.path.exists('docs/backlog/record-states-the-controllers-view-as-a-seats.md'))"` exits 0.
- `git diff --quiet 5602f5e..HEAD -- skills/redteaming/terminal-pass-prompt.source.md skills/redteaming/references/premise-asks.md agents/` exits 0: the terminal pass and premise asks are untouched.

## Out of scope

- The terminal pass's mandates, inputs and reported kinds.
- Premise asks and how they are restated.
- The readout's key-findings wording, which the wording test showed still leaning ("the search failed a second time") with the sentence in place; the terminal pass remains the check on it.
- Feature folders, which are frozen records.
