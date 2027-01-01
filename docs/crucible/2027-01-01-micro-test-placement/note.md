Lane: very-small (operator-confirmed 2027-01-01)

## Intent

A micro-test is to meet its guidance as the real reader meets it. Today
`crucible:writing-skills` § Micro-test wording first says what a test agent is
given and not where the text sits in its context, and it reads any quiet
control as a failure that does not exist. A setup that hides a real failure
then passes for evidence that no guidance is needed.

After the change, an author places the text where its real reader has it and
keeps the test's purpose out of the agent's context. A control that stays
quiet on a failure real use has shown is read as a fault of the setup first.
An author on Claude Code knows how to do both. And crucible no longer states
as a fact that an agent dispatched on Claude Code carries none of its
session's history, which has stopped being true.

Premise, measured on 2027-01-01 on Claude Code 2.1.358 and Opus 5.6:

- Redteam seats on one template wording, one card and one spec, six to an
  arm, launched together: with the template in the system prompt 5 of 6 named
  a clash that real seats named in 103 of 140 cases; reading it from a file,
  0 of 6.
- Two subagents, one of them an instrument, each quoted back the messages the
  operator had typed in the parent session. By the transcripts on one machine,
  none of 399 subagents on versions up to 2.1.346 carried such copies, and some
  on every version from 2.1.351 on did.
- One headless session given an agent definition on its command line gave its
  subagent that text in the system prompt, beside the host's own notes, and no
  copied message.

Not measured: another model, another host, text whose real reader meets it in
another place than a system prompt, and whether the copied messages change
what a seat reports.

No break.

## Change list

- `skills/writing-skills/SKILL.md`: § Micro-test wording first, steps 2 and 3;
  § The host's own tooling, the Claude Code entry, on loading a variant.
- `skills/using-crucible/references/claude-code.md`, **Dispatch a fresh
  agent**, and the same claim in `docs/dual-runtime.md`'s table.
- `tests/prose-budget.txt`: the two directories' counts.
- `docs/decisions/authoring-crucible.md`, `docs/decisions/instruments.md`,
  `docs/decisions/runtime-adapters.md`: the positions, the measurements and
  `## Changes` lines.
- `docs/backlog/`: `micro-test-seat-placement.md` deleted;
  `seat-artifact-tools.md` updated with an instrument seat's own list of its
  tools; a new item on what the copied messages mean for seats meant to be
  blind.

## Acceptance

- `python -m pytest tests/` passes; any skip is named with its reason.
- `test ! -e docs/backlog/micro-test-seat-placement.md` succeeds.

## Out of scope

- What blind seats should do about the copied messages: the new open item.
- The wording of § Report file, and a further test of it.
- The other steps of the micro-test method.
- A micro-test of this change's own wording: it states facts of the host and
  an action no agent is known to lean against.
