# The branch reviewer ran code only when its card named what to try

## Observation

- The branch reviewer's template asks for a full-scope read of the range
  and a ruling per ledger lead (`skills/requesting-code-review/code-reviewer.md`).
  Nothing in it asks the seat to try the code on input the tests were not
  built from.
- On one code project's branch review (2026-12-11), three full-scope
  passes ran with the default-role reviewer and an extra seat on another
  host, on a range of about 75 files:
  - Pass 1: the reviewer returned in about five minutes with no BLOCKER or
    MAJOR and ran no code. The other-host seat generated inputs of its own
    and raised two MAJORs with reproductions.
  - Pass 2: the controller's card added a general host-rule line asking
    that a mechanism be tried on inputs it was not built from. The
    reviewer again ran no code (about eight minutes, no
    MAJOR); the other-host seat raised one MAJOR and three confirmed
    intent gaps, each from a generated input.
  - The scoped re-reviewer of wave 2, on the same model as the reviewer,
    was handed a line naming the mechanism to try and what a find would
    look like. It wrote its own generator and found a MAJOR in the fix
    diff. The fixer had reported the change's stop condition as held, on
    evidence drawn from the same shapes its own test generated.
  - Pass 3: the card named five mechanisms and asked for a generator of
    the seat's own for each. The reviewer ran six probes (about sixteen
    minutes) and reported each, none differing. The other-host seat still
    raised two findings of a kind the card had not named; an adjudicator
    dismissed both as behaviour of the base.
- So on this run the seat's method followed the card, not the model: a
  general line changed nothing, a line naming mechanisms did.
- On another feature of the same project (2026-12-21), six full-scope
  passes ran with the same two seats, and no card named a mechanism to
  try. The reviewer staked no BLOCKER or MAJOR in any pass; by its
  reports it ran the project's checks and some existing tests, never the
  code on input of its own. The other-host seat staked eleven MAJORs, at
  least one in every pass, and each led to a fix. Pass 1's three were
  failures on input the code's own tests never generated, each confirmed
  by a test of the fix wave that failed before the fix.
- On that review the template's "Read `commits.txt`, then `range.diff`,
  in full" could not be met from pass 3 on. The range grew from 96 files
  to about 115, a diff of about 26,000 lines (1.6 MB); the reviewer read
  the last wave's diff whole and files of its choosing, said in pass 4
  that the diff does not fit one reading context, and named what it had
  read. The other-host seat called its own coverage partial in passes 1
  to 3. `docs/decisions/branch-review.md` records the same of one
  earlier branch of 135 files. Nothing in the template says how a range
  too large for one reading is covered, so what a late pass reads is the
  seat's choice, and the pass still counts as full-scope.

## Follow-up

Weigh a slot on the branch reviewer's card in which the controller names
the mechanisms that handle open input, with a template line asking for a
run on input of the seat's own for each and for the result to be
reported, a clean one included. Weigh against it that naming mechanisms
narrows the seat to what the controller thought of, which is where the
other-host seat's later findings came from, and that a project's own
rules may be the better home.

For a range too large for one reading, weigh a template line that has
the seat say before it reads what it will read whole and what it will
sample, or a controller's split of the range across seats. No candidate
has been tried.

Two features of one project so far; look for the pattern in another
project's records before changing the template.
