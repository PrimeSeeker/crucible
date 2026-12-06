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
- A second feature on the same project (2026-12-06; ten tasks, each with
  its task review) ran both seats in all four full-scope passes, from one
  card on one tree.
  - The second seat raised every MAJOR that opened a wave: four in pass 1,
    one in pass 2, one in pass 3. The branch reviewer raised none, only
    MINORs, one of which the controller merged into a second-seat MAJOR.
  - The three waves ran to the cap; pass 4 left no BLOCKER or MAJOR from
    either seat.
  - The spec campaign before it showed the same lean: in its round 1, four
    of the second-host seat's seven MAJORs were found by no other seat.
- What the controller improvised in each pass, with nothing in the skill
  to follow:
  - one card for both seats, handed to the branch reviewer as a file
    pointer so both read the same bytes, a departure from the dispatch
    composition's filled card as the whole prompt;
  - a second seat that writes no report file: its final message saved by
    the controller under a mark;
  - the merge of two reports into one wave's findings list, with ids and a
    severity reconciled where the seats rated one defect differently;
  - ledger lines naming both seats; the status check spanning both
    windows; a guard wait for the second host, which sends no completion
    notice of its own;
  - both seats writing into one report directory: the branch reviewer
    twice found the other seat's in-progress report there and flagged it
    as unexplained.
- The maintainer's ask (2026-12-06): "Please file the need for parallel
  branch reviews support".

## Follow-up

Give a full-scope pass a supported form with several seats, on one host
or two, where the project's instructions provide them:

1. One card for all seats of a pass, and a report path per seat that no
   other seat of the pass is shown.
2. The merge: one findings list per pass, its ids traceable to each
   seat's report, and a rule for two seats rating one defect differently.
3. The ending rule: a pass ends the review only with the seats the first
   pass had, so a review is not ended by its weakest pass.
4. The ledger and status-check lines for a pass of several seats, and the
   wait for a seat whose host gives no completion notice.

Two features on one project are the evidence; the second-host seat's lead
held in both.
