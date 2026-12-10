Lane: very-small (operator-confirmed 2026-12-10)

# A fix list takes a MINOR that corrects a false statement of fact

## Intent

A campaign's fix list takes BLOCKER and MAJOR findings and MINORs against
binding text; any other accepted MINOR that names no mechanism and is no
design judgment is `deferred-minor`, left unfixed in the artifact until the
branch review's triage
(`skills/redteaming/references/fix-application.md`,
`merge-and-finding-hygiene.md`). The rule keeps fix lists small because fix
waves were found the main source of the defects the process introduces
(`docs/decisions/fix-verification-and-merge.md` § Small fix lists).

That routing leaves a plainly false sentence in a spec's non-binding
sections where a finding has shown it false. The goal: a fix list takes a
MINOR whose fix corrects or deletes a statement of fact the finding's
evidence shows false, wherever in the artifact the statement sits, in every
fix list a campaign writes; a MINOR of wording, emphasis or completeness is
routed as before.

Premise, measured 2026-12-10 by reading the round records of one code
project's campaigns:

- Two features' controllers, in the same week, took such MINORs into a fix
  list as a departure written into the record: ten corrections in one
  feature's round 0, five fix-list items in the other's. The reasons
  recorded: every seat of the next panel finds a false sentence again, and
  the operator's approval reads the premise. A third feature's round 0
  followed the rule and left two MINORs deferred.
- By a script's count over twelve campaigns' merged finding lists, 247 of
  265 MINORs were applied. How many of those were against binding text was
  not separated, so the count does not say how often the rule is departed
  from.
- The branch review's triage judges a deferred MINOR by its effect on the
  code (`docs/decisions/branch-review.md`); a false sentence in a spec's
  premise has none, and a shipped spec is not edited, so under today's rule
  the sentence stays.
- A read of 2026-12-03 found no later BLOCKER or MAJOR on the text of the
  27 fix-list items with no design content, against 15 of the 37 that added
  a mechanism (`docs/decisions/fix-verification-and-merge.md` § What a fix
  adds). Whether a correction of a sentence behaves as those 27 did is an
  inference, not measured.

The cost accepted: a MINOR of this kind that a terminal pass raises now
takes that pass's one further fix wave, with its blind verifier and second
read, where today it is deferred. Not measured: how often a terminal pass
raises one and nothing else a fix list takes.

No break: no record written under the old rule becomes invalid, and a
campaign in flight takes the clause at its next fix list once its install
updates.

## Change list

- `skills/redteaming/references/fix-application.md`, the sentence naming
  what a fix list takes: it gains the third kind of finding.
- `tests/prose-budget.txt`: `redteaming` follows the count.
- `docs/decisions/fix-verification-and-merge.md`: the Decision's Small fix
  lists position gains the clause; § Small fix lists in Why gains the
  reasoning and figures above; a `## Changes` line.
- `docs/backlog/false-statement-minors-stay-in-the-artifact.md`: replaced
  by an item under a name that fits what stays open, the plan's file census
  and each task's Files.

## Acceptance

1. The backlog item whose question this settles is gone (fails at
   `bcac786`, where the file exists):
   `python -c "import os,sys; sys.exit(1 if os.path.exists('docs/backlog/false-statement-minors-stay-in-the-artifact.md') else 0)"`
2. `python -m pytest tests/` passes.

## Out of scope

- Whether a plan's file census and each task's Files count as text a fix
  list takes: one feature's instance, kept in the backlog.
- The other routes of an accepted MINOR (Interfaces & boundaries,
  `deferred-to-implementation`, `parked`), the `deferred-minor` disposition
  and its seeding into the ledger.
- What a second read leaves open after the terminal pass's wave is spent.
- Any check on a fix item against its finding's evidence
  (`docs/backlog/fix-item-contradicting-its-finding.md`).
