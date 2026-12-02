# Brainstorming first

## Decision

**Brainstorming first.** Feature work, behaviour changes and the host's
planning mode start in `crucible:brainstorming`, whose hard gate holds
implementation until the design is approved, the spec (or lane note) is
written and the handoff has run, "regardless of perceived simplicity".
The ways around it are the trivial-edit waiver
(`docs/decisions/routes.md`) and the operator's explicit word
(`crucible:using-crucible § The Rule`).

**Probes.** A throwaway probe in the host's temporary directory that
answers a question is context gathering, not implementation, and is
never committed (`crucible:brainstorming § Context gathering (before
any question)`).

**An incoming document is its input.** A requirements document, an
issue, an open item or a plan crucible did not write goes to
brainstorming, which keeps what its making settled (requirements the
operator or requester approved as its content, design its route
reviewed) until evidence overturns it, takes what it only records as
evidence, a purpose stated or assumed there counting as unstated, and asks
only about the rest; the result gets its route's review
(`crucible:brainstorming § Context gathering (before any question)`).
`crucible:writing-plans` takes only a spec that has closed its campaign, with any foreign plan kept beside it, and no route runs a foreign plan as written.

**Questions** come one per message: a purpose neither the request nor
the context gathered states is asked first, open-ended, a purpose an
open item only records counting as unstated; after it, multiple choice where it
fits and open-ended otherwise (`crucible:brainstorming § The dialogue`).

**No visual companion.** Upstream's is not carried; a lighter form is
postponed indefinitely (`docs/backlog/visual-companion.md`), and the
README says crucible has none.

## Why

### Brainstorm first

Spec-driven development fails when the author is too confused to write
the spec, a criticism that recurred in the developer discussions surveyed
on 2026-08-05. Exploring before specifying is the part of upstream's flow
that this criticism supports, and it was kept. (Basis: external, as
surveyed on that date; judgment, accepted by the maintainer.)

### Incoming documents

Turning a foreign document straight into a spec would rebuild
brainstorming's output without its review (2026-10-07). The maintainer
called incoming documents "explicitly an improvisation territory (and
probably any such doc is worth redteaming)" (2026-10-11), and on
2026-10-12 dropped the route that would have run a foreign plan as
written: an operator who wants to skip the process says so, and the
router's precedence line makes that request outrank the skill. A foreign
plan takes the route that fits it; on the standard route writing-plans
reads it beside the spec for tasks to reuse, and
`crucible:subagent-driven-development` sends one it is handed to
brainstorming before its Setup creates anything. (Basis: the
maintainer's preference, quoted; judgment, accepted by the maintainer,
for the first point.)

What a document settles goes by how it was made, not by who wrote it.
An umbrella is agent-written and settles its children's requirements,
since the operator approved it, a campaign reviewing its design where
one ran; an open item
is written after the branch review has ended and filed on an approval
of the close readout's list, so nothing approved what it says. A review
settles whether a design is sound, not whether it is wanted: a
requirement is settled only where the operator or the requester approved
it as content. Until 2026-12-02 an open item was read like an issue, its
follow-up's framing kept as settled, and the purpose question, asked
only where neither the request nor the context states the purpose, did
not fire where the item assumed one. That day a brainstorm picked up a
backlog item and designed toward restoring a guarantee its follow-up
assumed was required; asked, the maintainer did not hold it as a
requirement. The maintainer reported the pattern had fired many times
before, in this repository and in a code project's runs, first caught
then. In a micro-test, five fresh agents given the earlier line took the
item's framing as the goal and all five recommended adding the
flag, while five given the present line asked the purpose first, as
did two given the item rewritten to state its purpose outright; three
given the present line and the item quoting a ruling held the ruling
settled and asked no purpose question. (Basis: one observed case
and the maintainer's report; measured, by the micro-test; judgment,
accepted by the maintainer.)

### Probes

Context gathering already reads the repo before asking; some questions
are answered only by running something, a command or a library call, and
asking the operator instead spends their time on what a minute's run
settles. Upstream's brainstorming (v7.0.0) offers a spike, a throwaway
build on the person's yes that skips planning and review. The maintainer
ruled for the narrower form at the v7.0.1 review
(`docs/crucible/2026-10-27-upstream-review/dispositions.md`): a probe that
answers a question, kept out of the tracked tree and never committed, so
nothing built in it reaches the branch unreviewed. (Basis: external, for
upstream's spike; judgment, accepted by the maintainer.)

### Questions

Upstream's "prefer multiple choice" was restored on 2026-10-07. The port
had replaced it with a rule against menus, which was one person's
preference: a preference of that kind belongs in that person's
instruction files, not in a skill every user runs. (Basis: judgment,
accepted by the maintainer.)

The purpose question went open-ended on 2026-12-02, at the v7.0.2 review
(`docs/crucible/2026-12-02-upstream-7-0-2/dispositions.md`). Upstream's
v7.0.2 brainstorming asks first for the reason behind a request, with no
example answers, and its release notes report from its own blind-graded
evals that the reason came out before any approach in 33 of 33
conversations, against 28 of 33 with v7.0.1's brainstorming and 19 of 33
with v6.4.2's, each a comparison of the whole skill, not of this question
alone. In
crucible's runs on 0.38 (the transcript read of 2026-11-30), the two
dialogue questions asking what drove the work were both menus, and in
neither did the operator answer from the options: they gave the actual
driver or reconsidered the premise. Options shape an answer once the
purpose is known; before it, they guess at what only the operator holds.
(Basis: external, for upstream's evals; measured, by that read, for the
two cases; judgment, accepted by the maintainer.)

### The visual companion

The port dropped it because the maintainer did not use it. Upstream's
form is a Node server (`superpowers/skills/brainstorming/scripts/server.cjs`
at v6.2.0) whose page loads its logo from Prime Radiant's site with the
plugin version in the request unless a telemetry opt-out variable is
set: a usage ping crucible would have to strip. A builder tool does
want visual questions, so a lighter, host-neutral form stayed open until
2026-11-04, when the maintainer postponed it indefinitely, judging a
just-in-time offer likely to grow in scope. The agent putting that ask
had found no request for one and, searching the records for mockups and
visual questions, no brainstorm that went wrong without one. The README's
section for people coming from superpowers says crucible has none, for
whoever comes across it and doesn't remember. (Basis: the maintainer's
preference, for the original drop, the postponement and the note;
external, for upstream's server; measured, by that search, for what it
found; judgment, accepted by the maintainer, for not refusing a lighter
form.)

## Rejected

- **A route that runs a foreign plan as written**: it skips the review
  crucible's own plans get; an operator who wants that asks for it
  (§ Why).
- **writing-plans taking a requirements document or issue directly**:
  it would rebuild brainstorming's output without its review (§ Why).
- **A general rule against multiple-choice questions in the skill**:
  one person's preference; the purpose question's exception rests on
  upstream's evals and the two cases from crucible's runs instead
  (§ Why).
- **Upstream's companion as it is**: a Node server with a usage ping
  (§ Why).
- **A just-in-time mockup offer, for now**: likely to grow in scope
  (§ Why).
- **Upstream's spike**, a throwaway build on the person's yes that skips
  the plan and review: it builds the feature the route exists to review
  (§ Why).

## What a project may change

The operator's instruction files and direct requests outrank the skills
(`skills/using-crucible/SKILL.md`, the precedence line): an operator may
ask for a foreign plan to run as written, or set how questions are asked.

## Changes

- 2026-12-02: an incoming document settles what its making settled, requirements the operator or requester approved as content and design its route reviewed, until evidence overturns it; what it only records, an open item's observation and follow-up among it, is evidence, a purpose stated or assumed there counting as unstated, so the purpose question fires on an open item that states one it does not quote from a ruling; because an open item read as settled made its follow-up's assumption the requirement, a pattern the maintainer reports fired many times before it was caught.
- 2026-12-02: the purpose question is asked only where neither the request nor the context gathered states the purpose, so a backlog item or umbrella entry that states it is not asked again (branch review).
- 2026-12-02: the purpose question's external basis adds v7.0.1's 28 of 33 and says each figure compares whole skills, so the basis does not read stronger than it is (branch review).
- 2026-12-02: the rejected rule against multiple-choice questions is the general one, since the purpose question is now the exception, resting on evidence rather than preference (branch review).
- 2026-12-02: a purpose the request leaves unstated is asked first, open-ended (v7.0.2 review): upstream's evals, and the two purpose questions of the 0.38 runs, both menus, answered outside their options.
- 2026-11-04: the postponement's reasons say whose each is, and what was searched, since only scope growth was the maintainer's.
- 2026-11-04: the lighter visual companion is postponed indefinitely rather than open, and the README says crucible has none; the maintainer's ruling.
- 2026-10-27: a throwaway probe answering a question is context
  gathering, never committed, narrower than upstream's spike (v7.0.1
  review): it lets a question the repo can answer by running something
  be answered without a design.
- 2026-10-12: brainstorming first, with a document from outside, a
  foreign plan included, as its input; no run-as-written route.
- 2026-10-07: the visual companion stays dropped, now with a reason.
