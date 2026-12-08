# Upstream skills kept close

## Decision

Two craft skills keep superpowers' text (v6.2.0) and change it only
where it names one host's mechanics or crucible's own machinery, points
at an upstream skill crucible folded, or prints a secret, where a
shipped script or example needs its platform limit stated, where
upstream's text is defective, where it takes in a check from an
upstream skill crucible folded that nothing else covers there, and where
runs showed a gap that upstream's procedure leaves open. Since 2026-11-03 both carry it compacted: one statement of each step, gate and rule, without upstream's session examples, impact figures, quick-reference tables, repeated lists or partner signals. A third,
receiving-review, rewrites upstream's skill for feedback from outside
crucible's loops, keeping its core.

**dispatching-parallel-agents** is upstream's procedure except step 3: start
every independent agent before waiting for any of them, through the
host's parallel fan-out operation, starting the rest as capacity frees;
tasks are independent only where they share no state, need no ordering
and neither reads the other's output, and tasks that are not
independent run one at a time, whatever the host permits; and its
review steps, where each agent's diff is checked, not only its summary, a check from upstream's verification-before-completion.
It carries none of crucible's seat machinery, and crucible's own seat dispatches do not use it: the router's Skill Index scopes it to fan-outs outside them, and redteaming's panels state the one rule they need, every seat the host admits started before waiting for any (`crucible:redteaming § Panels`).

**systematic-debugging** is upstream's procedure except three lines of its
`SKILL.md`, a note in each of two references, and root-cause-tracing's
script invocation and dead-end edges. Test-first reads "Write
the failing test before the fix; where no test or script can reproduce
the bug, say why", with a pointer to
`skills/subagent-driven-development/writing-good-tests.md`, and
upstream's unconditional "MUST have before fixing" beside it is gone;
and the verify
step asks for evidence before done without naming an upstream skill. `skills/systematic-debugging/root-cause-tracing.md` says
`find-polluter.sh` is POSIX/Bash-only and what to do on Windows instead,
runs it through `bash` by its path from the plugin root (upstream's `./`
form resolved against the user's project), and sends a trace that
dead-ends to instrumentation and then to `SKILL.md`'s "No Root Cause"
section, where upstream's two diagrams disagree (one fixes at the symptom
point, the other forbids it);
`skills/systematic-debugging/condition-based-waiting.md` says its example
is a pattern to copy, not a runnable script. On the ground of a gap runs
showed, the root-cause phase names the invariant a defect breaks and
checks its other touch sites as far as it reaches, not always wide; a
breach found at one is answered by the defect's one fix or named left
open, and the failing test of a fix whose invariant
spans sites also states it over its class
(`crucible:systematic-debugging § Phase 1: Root Cause Investigation`,
step 6, and `§ Phase 4: Implementation`, step 1).

**receiving-review** takes the place of upstream's receiving-code-review,
for review feedback from outside crucible's own loops: the operator, a
pull request's reviewers and bots, the findings
`crucible:requesting-code-review`'s standalone mode hands back, any other
reviewer. Task review, the branch-review loop and redteam campaigns keep
their own rules. It keeps upstream's core: read every item first and
restate each in your own words, an item you cannot restate counting as
unclear, and ask about every unclear item before implementing any; verify
each item against the codebase; say when one cannot be verified; the
YAGNI check on "do it properly"; push back with evidence, naming the
tension where pushback is uncomfortable; correct a wrong pushback in one
line; reply in the comment's own thread; implement one item at a time,
testing each. It departs from upstream in three ways: the operator's
feedback is checked like anyone's, and the operator rules after the
pushback; an outside reviewer never rules, so a disagreement that
survives the evidence, or an item that conflicts with an earlier operator
decision, becomes a decision ask; and feedback that is new scope goes to
`crucible:brainstorming` (`crucible:receiving-review § Who rules`). It
drops upstream's anti-gratitude rules and its role-play examples. Where
pull-request feedback is handled after a branch finishes:
`docs/decisions/records-and-workspace.md`.

## Why

### Generic craft stays upstream's

Fanning out agents and finding a root cause are craft any project uses,
not crucible's process, and each line crucible changes in upstream's
text is a difference to carry past later upstream releases. So on
2026-10-08 both skills went back to upstream's text, changed only where
a line could not serve crucible's two hosts as written, named a folded
skill, or printed a secret. (Basis: judgment, accepted by the
maintainer.)

Upstream's step 3 reads "Issue all three subagent dispatches in the same
response — they run in parallel" and "Multiple dispatch calls in one
response = parallel execution"
(`superpowers/skills/dispatching-parallel-agents/SKILL.md` at v6.2.0):
one host's mechanics, while Codex starts agents differently. The
claude-ism scanner flags that phrasing in shipped text
(`docs/decisions/crucible-suite.md`). The same change removed what
crucible had added: a pointer to the dispatch reference, a requirement
that every fan-out carry the dispatch composition, which was built for
crucible's own seats, an instrument sentence, a line about crucible's
own repository, and two anti-patterns drawn from a single run. (Basis:
external, for upstream's text; judgment, accepted by the maintainer.)

Upstream's systematic-debugging sends test-first and verification to its
test-driven-development and verification-before-completion skills, which
crucible folded into its seats' rules (`docs/upstream.md`). Outside
subagent-driven development there is no Decision Log to record a skipped
test in, so the line became "if you skip it, say why" (2026-10-08); on
2026-10-15 the skip was narrowed to an observable condition, a bug no
test or script can reproduce, which the maintainer confirmed. (Basis:
judgment, accepted by the maintainer.) That edit left upstream's "MUST
have before fixing" in the same list, contradicting the condition, and
on 2026-11-02 it went as a defect. (Basis: judgment, accepted by the
maintainer, who left the call to the agent: "Your call, I think".) The
red flag "Skip the test" stays, the compaction having merged the
rationalization row "Test first proves it" into it: it answers a test
that could be written, so it does not contradict the condition. (Basis:
judgment, an agent's call the maintainer has not ruled on.)

The example's `env | grep IDENTITY` printed the variable's value, and so
did `${IDENTITY:+SET}${IDENTITY:-UNSET}`, whose second expansion yields
the value whenever it is set: with `IDENTITY=secret`, bash prints
`SETsecret`. A branch review found the second. (Basis: measured.)

The two reference notes date from 2026-08-15, when each script the
skills ship was sorted by whether a workflow step waits on it: a
diagnostic the operator runs by hand may stay in its own language if its
platform limit is stated where it is invoked, and the TypeScript file is
an example to copy, not a script to run. (Basis: judgment, accepted by
the maintainer.)

The "your human partner" wording stays: a session's human partner is the
operator (`skills/using-crucible/SKILL.md`), and the implementer, which
has none, reports BLOCKED wherever the skill sends it to one
(`skills/subagent-driven-development/implementer-prompt.md`). (Basis:
judgment, accepted by the maintainer.)

Upstream's verification-before-completion lists an agent's report of
success among the claims to check against the VCS diff
(`superpowers/skills/verification-before-completion/SKILL.md`). Crucible
folded that skill into its seats' rules, where the task reviewer reads
each implementer's diff, but agents fanned out by
dispatching-parallel-agents run outside those seats, so the check went
into its review steps at the v7.0.1 review: a clause added to "Read each
summary" and "Review each summary" rewritten as "Check each diff", two
lines to carry past later upstream releases, against a success report
nobody checks. (Basis: external, for upstream's check; judgment,
accepted by the maintainer.)

Until 2026-11-03 redteaming's panels left the rest of the fan-out mechanics to dispatching-parallel-agents, and the router's index line matched any two independent tasks, so a controller starting a panel or a closing review's seats could load the skill's 938 words, whose examples fix failing tests, for the one rule the panels already state. An agent's proposal, on which the maintainer left the call to the agent. (Basis: measured, for the word count; judgment, accepted by the maintainer.)

### Compacted, 2026-11-03

Closeness to upstream's wording had kept duplicates and anecdotes that every load pays for: systematic-debugging stated its rules up to three times (body, red flags, rationalizations, quick reference), and both skills retold sessions with their statistics. The 2026-11-03 compaction kept each rule once and cut the rest: systematic-debugging's four files from 3,417 to 1,898 words, dispatching-parallel-agents from 938 to 409. The cost is a larger difference from upstream's text, so a later upstream release is compared by rule, not by line. Step 4's example, whose secret-printing lines had been fixed, went with the other examples. (Basis: measured, for the counts; judgment, an agent's call under the operator's standing authorization for the compaction, revertible as its own commit.)

### The invariant a defect breaks, 2026-12-08

Upstream's root-cause phase stops at the defect's cause; it does not ask
which invariant the defect breaks or where else that invariant is
touched. On one code project, a whole-record overwrite operation was used
by an agent shown a projection of the record that lacked fields it had to
restate, an invariant never written down. Over about nine months fixes
patched it one field at a time, each making the next look normal, while
later changes added
uses of the operation (`docs/decisions/evidence-and-findings.md` § A new
use of an existing operation). (Basis: measured, by reads of the
project's committed records and history on 2026-12-06 and 2026-12-08.)
Crucible's review fix waves already ask a fix answering an invariant
finding for every producer of what it constrains and a test stating it
(`docs/decisions/task-loop.md` § A fix's reach); debugging outside the
review loops asked nothing of the kind.

None of the departure grounds above covered a gap in upstream's
procedure; the maintainer approved the departure on a new ground:
"basically, we didn't have a reason to rewrite it, now we do". The reach
stays proportional to the invariant's, never always wide, on the
maintainer's view that always-wide "is probably too sharp a personal
preference to deploy as an opinionated rule" (2026-12-06); the simplest
reproduction stays the first test, the test over the class added beside
it, with an exit where the class cannot be enumerated. (Basis: judgment, an
agent's proposal the maintainer accepted, for the ground and the
wording; the maintainer's preference, for the reach.)

### Receiving review

The first design dropped upstream's receiving-code-review: "No human code
review in this philosophy" (2026-08-06). That reason never covered the
pull requests finishing still opens, whose reviewers and bots send
feedback, so on 2026-10-08 the skill returned for feedback from outside
crucible's loops. (Basis: judgment, accepted by the maintainer.)

Upstream trusts the human partner's feedback ("Trusted - implement after
understanding", `superpowers/skills/receiving-code-review/SKILL.md` at
v6.2.0). Crucible checks it like anyone's: the operator steers without
reading code (`docs/decisions/operator-steering.md`), so a wrong premise
about the code is caught only where the agent checks the feedback against
it. The authority stays the operator's: the operator rules after the
pushback, and an outside reviewer, who answers to no one in the session,
never rules. Replies carry content, what changed or the evidence behind a
disagreement, in place of upstream's list of phrases never to write.
(Basis: judgment, accepted by the maintainer, 2026-10-08.)

### The restate step

Upstream's response pattern has an UNDERSTAND step, "Restate requirement
in own words (or ask)" (`superpowers/skills/receiving-code-review/SKILL.md`
at v6.2.0). Crucible's 2026-10-08 rewrite left it out with no recorded
reason, and it returned on 2026-10-20: asking catches only what the agent
knows it did not understand, and restating also catches what it misread.
An agent's call, which the maintainer left to it ("Unsure how would it
play out, your call"); its effect is unmeasured. (Basis: judgment,
accepted by the maintainer.)

## Rejected

- **Crucible's seat machinery in dispatching-parallel-agents**: the
  skills that start crucible's seats carry the dispatch composition
  themselves; generic fan-out does not need it.
- **Upstream's one-response dispatch wording**: one host's mechanics
  (§ Why).
- **Implementing the operator's feedback unchecked**: a wrong premise
  about the code would go uncaught (§ Why).
- **A list of phrases never to write in replies**: replies carry content
  instead.

## Changes

- 2026-12-08: a gap that runs showed upstream's procedure leaves open is a departure ground; on it, systematic-debugging's root-cause phase names the invariant a defect breaks and checks its other touch sites as far as it reaches, a breach found at one is answered by the defect's one fix or named left open, and a fix's failing test states a spanning invariant over its class; because on one code project fixes to a whole-record overwrite patched it one field at a time while nothing asked which invariant they broke.
- 2026-11-03: the rationalization row "Test first proves it" is recorded as merged into the red flag "Skip the test", where the compaction put it.
- 2026-11-03: systematic-debugging and dispatching-parallel-agents keep upstream's procedure, compacted: one statement of each rule, no session examples, impact figures, quick-reference tables, repeated lists or partner signals; closeness to upstream's wording no longer keeps duplicates.
- 2026-11-03: redteaming's panels no longer leave fan-out mechanics to dispatching-parallel-agents, and the router's index scopes the skill to fan-outs outside crucible's own seat dispatches: a panel needs only the rule it states itself, and loading the skill for it cost the skill's whole text.
- 2026-11-03: systematic-debugging's departures are counted as five
  lines, the count having missed the 2026-11-02 removal, and step 3's
  clause on tasks that are not independent says so again: a wording
  correction.
- 2026-11-02: systematic-debugging drops upstream's "MUST have before
  fixing", which contradicted its conditional test-first line: a defect.
- 2026-11-02: step 3 defines independent tasks (no shared state, no
  ordering, neither reading the other's output), the host adapters'
  fuller definition, which left them; the skill's description and its
  other statement of independence stay upstream's.
- 2026-10-27: the Decision admits a check from a folded upstream skill
  that nothing else covers; under it, dispatching-parallel-agents checks
  each agent's diff, not only its summary, from upstream's
  verification-before-completion, which nothing covers outside SDD.
- 2026-10-27: root-cause-tracing runs `find-polluter.sh` through `bash`
  from the plugin root, and the script is committed executable: its `./`
  form failed on every POSIX host. A dead-end trace goes to
  instrumentation, then to "No Root Cause", resolving upstream's two
  contradicting diagrams (still contradicting at v7.0.1).
- 2026-10-20: receiving-review restates each item in the agent's own
  words before implementing, an item it cannot restate counting as
  unclear: upstream's step, restored.
- 2026-10-15: systematic-debugging upstream's but for four `SKILL.md`
  lines (test-first skipped only for a bug no test or script can
  reproduce, the verify step naming no upstream skill, two secret lines
  as presence checks) and the platform notes in two references.
- 2026-10-08: dispatching-parallel-agents upstream's again but for step
  3, every independent agent started before waiting, through the host's
  fan-out operation.
- 2026-10-08: receiving-review for feedback from outside crucible's
  loops, upstream's core kept, the operator's feedback checked like
  anyone's, the operator ruling and an outside reviewer never.
