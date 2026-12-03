Lane: very-small (operator-confirmed 2026-12-03)

# Overturn read results

## Intent

Two reads of one code project's runs (the re-audit of 2026-11-23 on
crucible 0.33.1, the read of 2026-11-30 on 0.38.0-rc.1 to rc.3) left open
whether any campaign stop was overturned after code: the first did not
classify the post-close amendments in 13 ledgers, the second did not read
the branch reviews for it (`docs/backlog/campaign-early-stop-investigation.md`).
A read on 2026-12-03, one reader per earlier read, classified every
post-close change or serious finding of the 31 campaigns that went to code
(spec commits after the close, ledger amendments and rulings, implementer
and task-review findings, branch-review findings and their waves, the
operator's later messages) under the overturn question's definition of a
major mechanism (`skills/subagent-driven-development/references/review-terms.md`
§ The arrangement questions). This lane records the result where the
question lives and cuts the backlog to what stays open.

What the read found, from its tables:

- After code began: one overturn, borderline, a decision the close had
  carried open, settled by a run's evidence; two undetermined, one a rule
  left to the first real run, one an umbrella phrase a child's spec
  narrowed, an overturn of the umbrella's stop only on one reading of the
  phrase.
- After the close, before code: three overturns. Two settled questions
  the campaign had carried open to the operator; the terminal pass found
  the third from the spec, and a scoped amendment closed it.
- 112 additions or corrections. In the readers' judgment no further panel
  round would have caught the after-code cases, whose deciding input was a
  run or the operator; some borderline additions, mostly a rule patched
  again after the close (one at its fifth edit), a further round plausibly
  would have.
- In the second read's branch reviews, the one finding aimed at the design
  corrected a rule's stated reason and left the rule standing.

The operator chose to run the extra fresh-panel round past a valid stop on
coming campaigns, not on past ones: a retrospective run is too costly to
build for a pure test, and context bleedthrough is likely. The item's
"routine at-cap escalation" definition goes: the recalibration clause it
served is in no current record or skill, and the cap's escalation reaches
the operator as a decision ask whatever its rate.

Premise: the figures are the 2026-12-03 read's (measured, one reader per
read, classifications a reader's judgment). Break: none; no skill text
changes, so nothing shipped behaves differently.

## Change list

- `docs/decisions/spec-campaign.md` § Stop rule and cap: a paragraph with
  the read's figures and limits, after the paragraph on the read of
  2026-11-30; the two earlier paragraphs' "not determined" and "the branch
  reviews were not read for it" point to it; a Changes line.
- `docs/backlog/campaign-early-stop-investigation.md`: cut to its current
  state: the observation that stops are now read after code, with the
  pointer to the record; the follow-up is the extra round on a sample of
  coming campaigns on real code, as the operator chose; the "routine"
  definition and the amendment classification go; the open question
  whether a child's change to its umbrella's decision counts against the
  umbrella's stop, umbrellas letting children flip their decisions.
- `docs/backlog/skill-rewrite-reaudit.md`: the bullet "Whether a stop was
  overturned after code" goes from what neither read reached.
- `docs/backlog/tension-closing.md`: one bullet, the post-close re-patching
  the read saw.

## Acceptance

- `python -m pytest tests/` passes.
- The committed text names no project, feature or session of the reads
  (the no-local-context rule), for the reviewer to judge.

## Out of scope

- Any skill text, the stop rule, the cap and the terminal pass.
- Running any extra round, past or future.
- The process slip the read saw in one project run (an amendment committed
  and built before the operator answered the close ask proposing it).
