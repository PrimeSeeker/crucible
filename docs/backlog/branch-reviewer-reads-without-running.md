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

## Follow-up

Weigh a slot on the branch reviewer's card in which the controller names
the mechanisms that handle open input, with a template line asking for a
run on input of the seat's own for each and for the result to be
reported, a clean one included. Weigh against it that naming mechanisms
narrows the seat to what the controller thought of, which is where the
other-host seat's later findings came from, and that a project's own
rules may be the better home. One feature so far; look for the pattern in
other runs' records before changing the template.
