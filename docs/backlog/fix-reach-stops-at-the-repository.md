# A fix's reach is searched in the repository, not in the outside system it rests on

## Observation

- The implementer template (§ After Review Findings) asks a fixed answer
  for its reach: every repository site describing or depending on the
  changed behaviour and, for a finding stating an invariant, every
  producer of what it constrains. The re-reviewer re-runs those searches.
  Both work on repository sites, and the second half applies only where
  the finding states the invariant.
- On one code project's branch review (2026-12-28) a finding named one
  resource that an outside system counts across all the workers a feature
  must keep apart, so that one worker could use it up for the rest. The
  invariant behind it was that no worker can use up what the others need.
  The controller sent the fix out in the finding's words, one resource,
  having looked for further ones in a single place of that system.
- The wave limited that one resource. Its scoped re-review found nothing
  open, rightly by its mandate. The full-scope pass after it then found a
  second resource of the same kind, showed by a trial that it did the
  same harm, and named a third. That was a MAJOR past the wave cap, and
  the operator accepted it as a gap.
- No repository search could have found the others: their list belongs to
  the outside system, and the repository named none of them.

## Follow-up

Weigh one clause in § After Review Findings: where what a finding
constrains is owned by a system outside the repository, the fix report
names the invariant, says where that system lists its members and gives
each a disposition, or says that no list was found. The controller's half
could sit in the implementer's slot card, whose fix-wave rule passes
findings on verbatim: a finding on one count, path or field goes out with
the invariant it breaches. Against it: one instance; the text grows for
every fix; and `systematic-debugging` Phase 1, step 6, already has the
fixer name the invariant and check its other sites, which would have been
enough had anyone read it as reaching past the repository.
