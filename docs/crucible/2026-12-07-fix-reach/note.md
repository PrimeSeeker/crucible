Lane: very-small (operator-confirmed 2026-12-07)

# Fix reach: a fix covers what its change reaches

## Intent

A fix wave's fix closes its finding wherever the changed behaviour or the
breached invariant reaches, not only at the site the finding named.

Premise, from records (nothing to probe): four fixes closed the named site
and left others.

- On one code project's branch review (2026-12-05), a cleanup-wave fix
  changed a computation and left two prompts describing the old one. A
  wave-1 fix bounded the two producers a finding named and left two more
  breaching the same absolute bound, found at MAJOR with the cap spent.
- In this repository (2026-12-07), a lane's cleanup-wave fix changed what
  a card carries and left the template reading it describing the old
  content.
- Each time the fix report's sibling line, which names instances of the
  defect pattern in the diff, and the scoped re-review, which reads the
  fix diff and the files its dispatch lists, were not placed to see the
  other sites. Spec-campaign fix lists already run a consumer sweep for
  each item (`skills/redteaming/references/fix-application.md`, **Trace**);
  code fix waves have none.

Outcomes, for the reviewer to judge:

1. A fix report's `fixed` answer owes, beside the pattern's sibling
   instances: where the fix changes behaviour, every site that describes
   or depends on that behaviour (code, tests, prompts, documents), found
   by search across the repository; where the finding states an invariant
   (a bound, an ordering, "every X is Y"), every producer of what the
   invariant constrains, found the same way, and a test stating the
   invariant rather than the site, where a test seam reaches it. Each site
   is listed with what the fix did there, and each search is named so it
   can be re-run. The contract stays in one place, the implementer
   template's § After Review Findings, which the very-small lane's inline
   waves and inline mode already point at.
2. The scoped re-reviewer re-runs the searches the fix report names and
   reads each hit the fix left unchanged; a hit still describing the old
   behaviour or still breaching the invariant leaves the finding NOT
   ADDRESSED. The exception names each limit of the template it passes
   (the opening line's "the fix diff — nothing else", § Read Scoping's
   enumeration and search scope, § Scope's bar on re-reviewing code the
   fix did not touch), and collides with no other limit there or in the
   very-small lane's passage under § Tests.
3. The fix-wave boundary in `review-terms.md` § Around the diff admits the
   sites the sweep finds.
4. The controller's check of a task fix report before its re-review
   (`references/task-loop.md`, Every wave) names the sweep.
5. The decision records carry the change and why (`task-loop.md`,
   `the-spec.md` where it restates the sibling rule), and `branch-review.md`
   why the one-cleanup-wave rule stays: the re-review now catches what a
   wave's fix left undone inside that wave.
6. Every site stating the fix-report contract or the re-review's check of
   it agrees with outcomes 1 and 2.

No break: nothing the base does today stops working.

## Change list

- `skills/subagent-driven-development/implementer-prompt.source.md`
  § After Review Findings: the `fixed` answer's sweep.
- `skills/subagent-driven-development/re-review-prompt.source.md`
  § Tests, § Read Scoping, § Scope: the re-run and its exception.
- `skills/subagent-driven-development/references/review-terms.md`
  § Around the diff: the fix wave's reach.
- `skills/subagent-driven-development/references/task-loop.md`, Every
  wave: the controller's check.
- `docs/decisions/task-loop.md`, `docs/decisions/the-spec.md`,
  `docs/decisions/branch-review.md`: the positions and their `## Changes`
  lines.
- `docs/backlog/`: delete `fix-leaves-texts-describing-old-behaviour.md`,
  `invariant-fix-leaves-sibling-producers.md` and
  `cleanup-wave-incomplete-fix.md`; repoint the references to them in
  `fresh-look-change-spends-the-last-wave.md` and
  `cross-file-invariants-outlive-their-spec.md`.
- Regenerate templates and agents: `python tools/instrument_agents.py write`.
- `tests/prose-budget.txt`: the grown counts; `TOTAL_CAP` in
  `tests/test_prose_budget.py` raised to the number the operator rules,
  in a commit whose body quotes the ruling.

## Acceptance

- `python tools/instrument_agents.py check` exits 0.
- `python -m pytest tests/` passes, with any skip's reason printed.
- None of the three deleted backlog files exists, and
  `git grep -n -e cleanup-wave-incomplete-fix -e fix-leaves-texts-describing-old-behaviour -e invariant-fix-leaves-sibling-producers -- docs skills ':!docs/crucible'`
  prints nothing.

## Out of scope

- The wave cap and the one-cleanup-wave rule, unchanged.
- `fresh-look-change-spends-the-last-wave.md` and
  `cross-file-invariants-outlive-their-spec.md`, beyond repointing their
  references.
- Spec-campaign fix lists, which already trace their items.
- What the full-scope branch reviewer and the task reviewer read.
