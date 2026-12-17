# The lane's inline fixes twice fell short of the reach contract

## Observation

- On the very-small lane the controller applies each wave's findings
  itself and writes the fix report, answering each finding as
  `skills/subagent-driven-development/implementer-prompt.md` § After Review
  Findings asks (`skills/subagent-driven-development/references/very-small-lane.md`).
  That section asks a fixed finding for its reach: every repository site
  describing or depending on the changed behaviour, and the searches run.
- On one code project's lane (2026-12-14) the controller's fix reports fell
  short of it twice, and the scoped re-review caught both:
  - Wave 1's report named no reach search for a changed gate. The
    re-reviewer ran its own and remarked: "One thing was off in my
    instructions: the fix report gives no reach searches and no sibling
    instances for the M2 fix, so I ran my own and recorded them in the
    report."
  - The cleanup wave's report named its searches, but each searched one
    wording of the change. The prompts state the rules in one natural
    language and the documentation in another, and four statements
    written in other words survived. The re-review ruled two findings not
    addressed on those lines alone.
- The fixer here is the controller, who writes the fix report itself and
  is checked only by the re-review; on other routes an implementer seat
  writes it under the template's own reminder.
- The same shortfall showed off the lane, in a spec campaign
  (2026-12-15): the controller's rulings list for an operator ruling that
  narrowed one rule named nine sites stating it and missed a tenth, a
  bullet in the spec's list of breaks. The blind verifier caught it as a
  residual. The sites had been gathered by reading, not by searching the
  rule's key terms, the consumer sweep brainstorming asks of the spec's
  author.

## Follow-up

The contract exists; it was not met. Weigh, in the reach clause, that the
searches cover each way the repository states the behaviour (other
wordings, other languages, a symbol and its prose name), not one phrase.
On the lane, weigh having the controller check its fix report against
that section before dispatching the re-review. One feature is
thin ground for either.
