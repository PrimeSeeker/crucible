Lane: very-small (operator-confirmed 2026-12-02)

# An incoming document settles what its making settled

## Intent

Brainstorming takes an incoming document as settled: "what it settles stays settled, the dialogue asks only what it leaves open" (`skills/brainstorming/SKILL.md` § Context gathering). Open items are written by agents, after any review has ended, and filed on an approval of the list; read as incoming documents, an item's proposal becomes the requirement. Since 2026-12-02 (`docs/decisions/brainstorming-first.md` § Changes) the purpose question also stays silent where gathered context, a backlog item included, states a purpose, so nothing asks whether the item's assumed purpose holds. On 2026-12-02 a brainstorm picked up a backlog item and designed toward restoring a guarantee its follow-up assumed was required; the maintainer, asked, did not hold it as a requirement. The maintainer reports the pattern fired many times before, in this repository and in another project, and was first caught then.

After this change, a brainstorm reading an incoming document holds settled, until evidence overturns it, what the document's making settled: requirements the operator or requester approved as its content, and design its route reviewed. What the document only records (an agent's observation or proposal, as in an open item) is evidence: its observations are rechecked and a purpose it assumes counts as unstated, so the purpose question fires. Approving the work an item names, or a list of items, approves none of its content. An umbrella entry the operator approved still settles its requirements.

The rule is general, every project's open items and records alike. In this repository, the backlog's description in `AGENTS.md` says an item is a record, not a ruling, for agents who act on an item outside brainstorming.

Premise: one observed case and the maintainer's report of earlier ones; not measured further. Break: none. A brainstorm started from an open item that quotes no ruling asks one purpose question more.

The skills' total grows, and `TOTAL_CAP` rises to the new total exactly, on the maintainer's ruling.

## Change list

1. Micro-test the wording first (`crucible:writing-skills` § Micro-test wording first): 5 fresh default-role samples on the current `SKILL.md`, 5 on the rewritten line, each picking up the backlog item `codex-read-only-writes` as it stood before its deletion. A control that does not show the failure stops the lane: return to the operator.
2. `skills/brainstorming/SKILL.md` § Context gathering: rewrite the incoming-document line as the Intent states.
3. `AGENTS.md`, the `docs/backlog/` bullet: one sentence, an item is a record, not a ruling.
4. `docs/decisions/brainstorming-first.md`: § Incoming documents and the Questions position take the criterion and its basis; a `## Changes` line.
5. `tests/prose-budget.txt` and `TOTAL_CAP`: the new counts, the cap commit quoting the maintainer's ruling.

## Acceptance

- `python -m pytest tests/` passes, the prose budget among it.
- The micro-test's samples are kept in the workspace and its result is in the close readout, for the reviewer and the operator to judge.

## Out of scope

- Marks of provenance on open items or records; a rule on how follow-ups are phrased.
- Rechecking existing backlog items or decision records.
- The purpose question's own wording.
