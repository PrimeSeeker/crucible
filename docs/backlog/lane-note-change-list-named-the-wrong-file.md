# A lane note's change list named the wrong file for a function it changes

## Observation

- A lane note's change list says "what changes, at file or behavior
  level", and the note takes the spec's self-review "with its evidence
  check (claims verified at writing, the consumer sweep)" before it is
  committed (`skills/brainstorming/references/lane-note.md`).
- On one code project's lane feature (2026-12-13) the change list named
  three functions to change, each with its file. For one of them the
  file was wrong: the controller had found, by search, a neighbouring
  function that works with it, and wrote that function's file. The
  function to change is defined in another module.
- The self-review did not catch it. Its evidence check verified claims
  about behaviour, and its consumer sweep looked for readers of what
  changes; neither asks where each named function is defined.
- The implementer found the right file and logged a departure, and the
  branch reviewer ruled the departure consistent. Nothing shipped wrong:
  the change list is advisory. The cost was one departure line and a
  note that stays wrong in the feature folder, since it is frozen once
  committed.

## Follow-up

Where a second note shows the same slip, weigh one clause in the lane
note's rule: each function or symbol the change list names is looked up
at its definition as the list is written, and the file written is the
one the lookup returned. One case is thin ground for words in a
reference every lane reads; it joins
`docs/backlog/consumer-sweep-finds-names-not-readers-of-a-state.md` as a
second gap in what the self-review's searches cover.
