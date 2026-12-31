# A micro-test may give an agent its text in another place than real use does

## Observation

- `crucible:writing-skills` § Micro-test wording first, step 2, gives each
  fresh agent "the whole skill or template the guidance will live in". It
  does not say where in the agent's context the text must sit. An
  instrument on Claude Code carries its template in its system prompt; an
  agent told to read the template from a file gets it as a tool result.
- Two micro-tests of § Report file's wording (2026-12-31, 28 agents on
  Opus 5.6, about 3M tokens) used general-purpose agents reading the
  template from a file. Under the wording in use, 3 of 11 named the clash
  with the host's note. Of the real redteam seats on that model, 103 of 140
  had. The tests could not tell the wordings apart
  (`docs/decisions/instruments.md` § Why › Report files).
- Placement is the likely cause, not a shown one: the real seats also
  worked on another project and on other artifacts.
- The signs were there before the second test. General-purpose agents
  given crucible's cards had named the clash in 0 of 21 runs, and the first
  test's control had come out low.
- The failure misleads: step 3 says to write no guidance where the control
  does not show the failure, so a control that is quiet only because of the
  setup reads as a failure that does not exist.

## Follow-up

Weigh two changes to the section. Step 2: the agent gets the text where
its real reader does, an instrument's in the system prompt. Step 3: where
the failure's rate in real use is known, run the control arm first and
go on only if it comes near that rate; a quiet control then means the
setup is wrong, not that the guidance is unneeded. On Claude Code the
`--agents` and `--plugin-dir` options look able to load a variant
instrument for a headless session; neither has been tried for this.

The recount that `docs/decisions/instruments.md` names for § Report
file's wording needs no micro-test: it reads real seats once an install
carries the wording.
