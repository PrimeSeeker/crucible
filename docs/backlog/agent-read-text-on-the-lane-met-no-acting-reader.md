# A lane change to a project's prompts reached its evaluation only by a reviewer's lead

## Observation

- `crucible:writing-skills` § Evaluating agent-read text owns the check
  of text an agent acts on: a baseline or no-guidance control before
  writing, then samples by fresh agents. Three texts hand it on, and
  none of them reaches the controller of a very-small-lane change to a
  project's own prompts:
  - The router's index names the skill for "text that instructs agents".
    A request for a behaviour change that happens to live in a prompt
    reads as feature work and goes to brainstorming.
  - The implementer's template tells the seat to read the skill and to
    leave "any evaluation or compaction the plan calls for to your
    controller"
    (`skills/subagent-driven-development/implementer-prompt.source.md`).
    The lane has no plan, and neither the lane note's reference
    (`skills/brainstorming/references/lane-note.md`) nor the lane's
    (`skills/subagent-driven-development/references/very-small-lane.md`)
    names the skill.
  - The lane note's Acceptance takes "runnable checks, none searching
    prose for its wording: the Intent states such an outcome, for the
    reviewer to judge". For a change whose whole product is wording,
    that leaves the suite and a reviewer's reading.
- On one project's very-small-lane run (2026-12-13), a change to three
  prompt files, no code, one conditional rule with its bounds:
  - The lane note stated its premise as measured in part and said the
    unmeasured part, whether the agent already does this unprompted,
    needed a paid run. No control was run. The controller did not load
    `crucible:writing-skills` at the brainstorm, at the lane, or when it
    wrote the fix waves' prompt text itself.
  - The project pins prompt rules with tests asserting strings of their
    wording. The controller put that test in the advisory change list,
    so as to write no Acceptance check the note's rule excludes.
  - Full-scope pass 1 (the default-role reviewer and an extra seat on
    another host) raised two MAJORs. Wave 1 answered one by adding a
    sentence to the rule; the scoped re-review ruled it ADDRESSED.
  - Pass 2 raised no finding. It ruled a lane lead ("no agent evaluation
    of the wording was run") RECOMMENDED, where pass 1 had ruled it
    LEFT, and asked whether wave 1's sentence could make the agent
    refuse the rule's commonest case.
  - The controller then ran a probe: three fresh default-role agents,
    each given the prompt passages and seven made-up cases and asked
    what it would write and where it hesitated. All three gave the
    intended answers and all three named wave 1's sentence as pulling
    against the rule's own example. About 78k tokens and under a minute
    each.
  - The operator ruled on the case the sentence left open, the cleanup
    wave reworded it, and five more readers agreed on all seven cases,
    the hesitation on the commonest case gone or slight.
  - Only then, on loading the skill, did the controller run its control:
    two readers of the pre-change prompts. Both did unprompted what the
    rule asks in the three clear cases; the rule changed one case of
    seven (a bound the operator had added) and removed a hesitation. The
    premise went to the operator as a decision ask after two waves.
- So the reviewers read the wording as reviewers and the tests pinned
  strings; the first agent that had to act on the wording came from a
  lead, after two passes and a wave; and the control the skill asks for
  first came last, about two minutes of work that bore on whether to
  write the rule at all.

## Follow-up

Weigh a line where the controller of a change to agent-read text acts:
the lane note's reference (the premise of such a change is measured by
`crucible:writing-skills`' control before the note is committed) and
the lane's reference or the branch-review fix-wave rules (a controller
writing such text itself loads the skill, as the implementer's template
has a seat do). Off the lane the same question stands: the
implementer's sentence assumes a plan that calls for the evaluation,
and outside the skill itself only the router, the implementer's
template and `writing-good-tests.md` name it, so no text has
`crucible:writing-plans` give the evaluation an owning task. Weigh
against it: one run; the router's index did
match and the controller missed it, so the gap may be the trigger's
wording ("prompt" read as crucible's own templates) and not a missing
line; and a project's own rules may be the better home for what counts
as acceptance of its prompts. Also to settle: what the note's "none
searching prose" means for a project that pins prompt wording by tests
(here they went to the advisory change list).
