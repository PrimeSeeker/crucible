# Nothing bounds the review a wave past the cap sets off

## Observation

- The branch-review loop caps fix waves at three. A BLOCKER or MAJOR that
  would need a fourth is a decision ask, and the operator's answer may
  open the wave (`skills/requesting-code-review/SKILL.md` § The
  branch-review loop, steps 3 and 4). A wave opened that way runs as any
  wave: its scoped re-review, then a full-scope pass with every seat the
  review carries (`skills/requesting-code-review/extra-seats.md`).
  Nothing says what a pass after such a wave reads, and nothing ends the
  review but a pass that leaves no BLOCKER or MAJOR open.
- On one code project's branch review (2026-12-11 to 2026-12-12), on a
  range of about 80 commits, six full-scope passes and six fix waves ran.
  Each of waves 4, 5 and 6 was opened by the operator's answer to a
  decision ask at the spent cap, and each brought its re-review and a
  full pass. Every pass ran the default-role reviewer and an extra seat
  on another host.
  - The other-host seat staked a MAJOR in every pass, eight in all (two,
    one, one, two, one, one). Five led to fixes; adjudicators dismissed
    three as MAJORs, in passes 3, 4 and 6.
  - The default-role reviewer staked no MAJOR in any pass, and its
    verdict was Yes in passes 3 to 6, with probes of its own.
  - Of the four MAJORs staked past the cap (passes 4 to 6), two led to
    fixes: one was in the diff of the wave just run, the other in code
    that wave had not changed. Of the two dismissed, one had its cause in
    the base, unchanged by the branch, and the other needed input that
    spells the output format's own marks; an adjudicator established
    that each time, at a seat's cost per pass.
  - The review ended when the sixth pass's one MAJOR was dismissed.
- The later passes' MAJORs came from input further and further from what
  the project's own writers produce. Nothing in the rules tells a
  controller when an extra seat's findings have moved from the branch's
  defects to the limits of the format the branch works in; the dispute
  path does that work after the fact.
- On another feature of the same project (2026-12-16), five passes and
  four waves ran, both seats in every pass. The other-host seat staked
  one MAJOR in each of passes 1 to 4, the first three fixed in waves 1
  to 3; the default-role
  reviewer staked none and said Yes from pass 2 on. Pass 4's MAJOR, at
  the spent cap, restated a change a fixer had declined in wave 2
  (`declined-change-returns-as-a-major.md`); the operator's ruling
  opened wave 4, and pass 5 ended the review with no BLOCKER or MAJOR.
- On a third feature of the same project (2026-12-14 to 2026-12-17), six
  passes and five waves ran, both seats in every pass; waves 4 and 5 were
  opened past the cap by the operator's answers. The other-host seat
  staked a BLOCKER or MAJOR in every pass (four, five, two, two, two,
  two; pass 2's five include one restating an open decision ask). The
  default-role reviewer staked two in pass 1 and none after, its verdict
  Yes in passes 4 to 6. Past the cap the other-host seat's MAJORs were
  ever narrower edges: a simulated mix of call costs, a native call
  started just past a deadline, a race already latent in the base path,
  most staked as drift against literal binding text. Pass 4's was the
  fourth on one invariant and was settled by amending the spec
  (`invariant-halves-not-checked-together.md`). The review ended by the
  operator's ruling with pass 6's two MAJORs open: one accepted under the
  spec's own allowance, one parked to an open item. A hunch from it: the
  controller weighs how a run reaches a MAJOR (its reach) before it puts
  a wave past the cap to the operator.
- Related: `fresh-look-change-spends-the-last-wave.md` (how the cap's
  last wave was spent on this review and an earlier one).

## Follow-up

Two candidates, each a hunch from one review:

- A pass after a wave opened past the cap reads the wave's diff and what
  it touches, unless the operator's answer asks for full scope. Against
  it: one of the two fixed MAJORs past the cap stood in code the wave
  before it had not changed, so a scoped pass would have lost it; and
  step 3's reason (only a full-scope read clears the branch) does not
  weaken past the cap.
- An extra seat's MAJOR whose cause the branch did not introduce, or
  that rests on input no writer of the project produces, is staked with
  that fact, and takes the adjudicator before it can be put to the
  operator as a wave past the cap. Against it: the seat cannot always
  tell either, and each of the three dismissed findings still left an
  open item worth filing.

A third, a definition of each severity keyed on what must change before
landing (a defect on input the project meets, a requirement missed),
was tested on 2026-12-18 on 42 findings of these reviews and one more,
and not written (`docs/decisions/branch-review.md` § A severity
definition, tested and not written). Codex's model staked all
42 BLOCKER or MAJOR on the template before the census sentence and moved only omission-only findings
under the definition, treating any breach of binding text as a missed
requirement, reachable or not. A lever on these passes, if there is one,
is not in how severity is worded.

Look for the pattern in other runs' records before changing the loop.
