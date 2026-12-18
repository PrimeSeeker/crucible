Lane: very-small (operator-confirmed 2026-12-18)

# Umbrella edit paths: a ruled change with no sibling in flight, and the closing review's corrections

## Intent

Two umbrella rules were built for children in flight side by side and for a
closed umbrella nobody needs to touch. Where neither holds, agents ask for a
move or drop a finding that the operator then approves or would approve.

1. **A ruled binding change with no other child in flight.** A binding change
   to an umbrella lands on a branch of its own so that every child in flight
   takes it in at once (`docs/decisions/umbrellas.md` § Binding changes off
   the child's branch). Where the child that raised it is the only one in
   flight, that landing protects nobody. On one code project's umbrella the
   operator twice ruled such a change, each a sentence, to ride the raising
   child's branch in a commit of its own (2026-12-06 and 2026-12-11), with no
   other child in flight either time.
   After this change: a binding change ruled while no child but the raising
   one is in flight, at any depth of the open umbrellas above it, rides that
   child's branch in a commit holding nothing else, its sentence
   operator-approved and its ruling stated in the child's spec, lane note or
   folded document, unless the ruling sends it to a campaign. Review seats
   and the campaign fix list treat such a change as they treat one a merge
   takes in from the base. Raised by no child, or with another child in
   flight, it lands on its own branch as before.
2. **The closing review's findings against the umbrella's own text.** The
   closing review writes nothing into `umbrella.md`, and a closed umbrella is
   frozen (`skills/brainstorming/references/umbrellas.md` § Closing, §
   Closing review), so a finding that the umbrella misstates what landed,
   where the children's specs and code show what did, can only be dropped.
   One umbrella's closing review (2026-12-12) dropped three such findings
   while its children's own records held the facts.
   After this change: the readout may propose correcting such a statement,
   giving the corrected wording; on the operator's yes the controller makes
   that correction and nothing more, never touching a mark, on the branch
   the review's kept findings take, landed on the operator's go-ahead.

Premise: measured from the project's history. The two commits record the
operator's rulings in their bodies; the children's folder births and landed
marks show no other child in flight at either; the closing review's filing
commit records the three dropped findings "against the closed umbrella's own
wording".

Break: none; both changes open a path where the rules had none.

## Change list

- `skills/brainstorming/references/umbrella-children.md`: § Edits states
  where a ruled binding change lands by its condition (above); § Children's
  sentence on what in a reviewed range is not a finding, and § Under an
  umbrella's Raising sentence, follow it.
- `skills/subagent-driven-development/references/seat-rules.md` § Binding
  changes: the not-a-finding item for a change taken in from the base also
  covers one the child's document states the operator ruled to ride its
  branch; regenerate with `python tools/instrument_agents.py write`.
- `skills/redteaming/references/fix-application.md`: the sentence limiting a
  child's fix list to its own entry also lets such a ruled change through.
- `skills/brainstorming/references/umbrellas.md`: § Closing's freeze and §
  Closing review's "writes nothing" give way to the corrections § Its
  records lets the operator approve; § Its records gains the disposition.
- `docs/decisions/umbrellas.md`: the Decision paragraphs on editing by
  weight, marks and the closing review; § Why on the two rulings and the
  dropped findings; the clause-sized exemption's Rejected entry kept, its
  test (size) still rejected; a `## Changes` line.
- `tests/prose-budget.txt`: the counts of the skill directories that grew.
- Delete `docs/backlog/umbrella-reference-correction-costs-a-landing.md`
  and `docs/backlog/closing-review-findings-on-the-umbrella-text-have-no-home.md`.

## Acceptance

- `python -m pytest tests/` passes on the branch's head; it covers the
  generated templates and agents matching their sources, the prose budget,
  the skill size and resolving references.
- `docs/backlog/umbrella-reference-correction-costs-a-landing.md` and
  `docs/backlog/closing-review-findings-on-the-umbrella-text-have-no-home.md`
  do not exist.
- The two outcomes the Intent states hold in the shipped text, read as a
  controller and a review seat would read it: the reviewer's judgment.

## Out of scope

- Each child re-reading its entry against what it landed at its Finish (the
  operator chose the closing review's correction instead).
- Updating other mentions of a child's slug when its entry splits.
- A sibling that starts while a ruled change rides an unlanded branch, and a
  discarded child taking its ruled change with it: accepted, recorded in the
  decision record.
- Closing-review corrections of any other kind (a rewording, a change of
  scope): those stay keep or drop.
