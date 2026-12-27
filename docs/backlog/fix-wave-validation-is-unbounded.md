# Nothing bounds the validation a fix wave runs

## Observation

- A fix wave's implementer runs the tests that cover its change and quotes
  them (`skills/subagent-driven-development/implementer-prompt.source.md`).
  The suite bound
  (`skills/subagent-driven-development/references/review-terms.md` § Suite
  bound) keeps a check a seat runs focused, and it speaks to the review
  seats. Nothing in the fix loop
  (`skills/subagent-driven-development/references/task-loop.md`, step 5) says
  how much validation the controller may order for a wave, or that it
  follows from what the fix can affect.
- On one code project's task (2026-12-24 to 2026-12-25) the second fix wave
  took 11.6 hours. By the implementer's transcript, about 10 of them were
  waits for its own background runs: a set of about 110 mutations, run over
  again on successive versions, and about a dozen generators of test input.
  The project's own test selection and its queue were a small part.
- The runs were ordered. For the first wave the controller had asked for
  "the whole mutation set once", and for the second it listed the earlier
  generators, both reviewers' scripts, the mutation set, the selected tests
  and the linters. The mutation runner was the implementer's own, from the
  task's first run; the test guide asks for a mental mutation check only
  (`skills/subagent-driven-development/writing-good-tests.md` § The Mutation
  Check), and crucible has no mutation gate (`docs/decisions/test-rules.md`
  § Adequacy and the mutation gate).
- For the third wave the same controller asked for validation "kept to what
  this change can affect": a few generators at a fixed count and mutations of
  the changed lines only. It took 1.7 hours, and its re-review found nothing
  open. That wave's fix was also smaller, so the two times do not compare
  the orders alone.
- The runs were not idle work. One generator caught a wrong change that the
  mutation set and another generator had both passed.

## Follow-up

Weigh one sentence in the fix loop, or in the implementer card's fix-only
rules: a wave's validation is named by what its fix can affect, and a wider
run is ordered once, on the code to be committed, with the reason. The other
side: a wave that breaks something elsewhere is what the wide runs are for,
and the scoped re-review does not look there. One instance.
