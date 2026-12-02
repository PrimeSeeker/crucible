# Defects only the controller's runs on real data found

## Observation

- In the read of 2026-11-30, three defects of one feature on a code
  project, which the review passes before them had missed, were found by
  the controller's own runs on real data, two of them at a process boundary
  the test suite mocks (`docs/decisions/branch-review.md` § The last line
  of defence); they opened three of that read's branch-review waves
  (§ An iterative loop with a floor and a cap).
- No reviewer may make such a run (§ The last line of defence), and no
  skill asks for a run on real data at any stage. The controller made these
  on its own initiative.

## Follow-up

Once a later read of real runs finds such defects again, or finds none
where a run on real data was made, weigh whether a stage should ask for
one (the implementer's evidence, the branch review, Finish), and who runs
it. One feature's three defects are no ground for a step every feature
would take.
