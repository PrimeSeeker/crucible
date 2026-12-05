# A second-host seat in the branch review found what the branch reviewer left

## Observation

- A full-scope pass of the branch review is one `branch-reviewer` seat
  (`skills/requesting-code-review/SKILL.md` § The branch-review loop).
  Nothing there adds a seat on another host.
- On one code project's branch review (2026-12-05; sixteen tasks, each
  with its task review), the operator's standing instruction added a
  time-boxed seat on another host, given the branch reviewer's template
  and no request file, to passes 1, 3 and 4. Pass 2 ran with the branch
  reviewer alone.
  - Pass 1: the branch reviewer raised no BLOCKER or MAJOR; the second
    seat raised two MAJORs and an intent gap, all confirmed, one of them a
    lead the branch reviewer had triaged as left.
  - Pass 2, one seat: no BLOCKER or MAJOR. It ended the review.
  - Pass 3, after a cleanup wave and a fresh-look wave: the branch
    reviewer said ready to merge; the second seat raised one MAJOR and two
    MINORs, all reproduced by the controller, all leftovers of wave-1
    fixes (`invariant-fix-leaves-sibling-producers.md`).
  - Pass 4: the branch reviewer raised nothing; the second seat raised
    four MINORs, three reproduced with its probes.
- The second seat wrote and ran probes on generated input in each pass;
  its reports' findings held against the files, its proposed fixes were
  treated as suggestions. Each of its seats was time-boxed at about 25
  minutes.
- So the pass that ended the review was the one without the second seat,
  and the review had not in fact converged. The operator's limit on the
  second host is a weekly quota, not the review's cost.

## Follow-up

Weigh whether the skill should say anything about a second seat on
another host in full-scope passes where the project's instructions provide
one: at the least, that a pass ends the review only with the seats the
first pass had, so a review is not ended by its weakest pass. One feature;
the comparison of the two seats from one card on one tree is three passes.
