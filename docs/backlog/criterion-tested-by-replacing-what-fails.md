# A criterion's test replaced the step that broke it, and three full reads passed it

## Observation

- The branch reviewer's template asks that tests "verify real behavior, not
  mocks" (`skills/requesting-code-review/code-reviewer.source.md`), and the
  task reviewer's asks the same. Neither asks, for each acceptance
  criterion, whether its test leaves in place the part the criterion is
  about.
- On one code project's feature (2026-12-26) the spec promised that an
  output is still delivered where an outside program cannot finish its
  input. The code handed that input to the program a second time, for
  another form of the output, and failed there. The criterion's test
  replaced that second step with a stand-in, so it was green.
- The task's review and three full-scope passes, the first with seats on two
  other hosts and the second with one, did not report it. Two readers given
  the spec alone had staked it as a finding against the design; it reached
  the branch review only when their list was compared with the finished
  code.
- The next pass's card asked the reviewer to take the criteria and
  constraints one by one, name the code that meets each on the real path,
  and report any whose only evidence is a test that replaces, stubs or
  steers the part concerned. That pass found a second case by the
  default-role reviewer: an event that never reached the log it was written
  for, which the test hid because its fixture listened elsewhere. That pass and the two after it, which carried the same words, each
  listed the criteria that rest on a stand-in.

## Follow-up

Weigh putting those words into the branch reviewer's template, beside the
testing questions, and perhaps into the task reviewer's, where the test is
first seen. What speaks for it is one feature, two cases. What it costs: a
criterion-by-criterion account in each report. Some criteria can only be
shown by a stand-in (a missing program, a crash), so the question asks for
it to be named, not removed.
