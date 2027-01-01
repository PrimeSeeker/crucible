# The operator's messages and other context reach seats that are meant to be blind

## Observation

- Claude Code copies messages the operator typed in a session into many of
  the subagents that session starts, instruments included, under a label
  calling them background (`docs/decisions/runtime-adapters.md` § What a
  fresh agent starts with). No setting that stops it was found.
- Crucible keeps some seats from some of what the controller knows. The
  blind verifier gets the fix list and the diff, never the rationale
  (`skills/redteaming/references/fix-application.md`); a micro-test's scorer
  gets the key and the outputs (`skills/writing-skills/SKILL.md`, which
  names a headless session for testing a variant, not for the scorer). The
  controller leaves these things out of the dispatch, and the operator's own
  words on them can arrive all the same: a ruling on a finding, doubt about
  a fix, a wish to be done.
- The host shows a seat more that the dispatch leaves out: the branch's
  name, recent commit subjects and the project's memory index (seen in
  seats on 2027-01-01, 2.1.358). A commit subject can carry a fix's
  rationale, and a memory line the operator's view.
- Many copies of messages seen in recent instrument seats were short
  approvals. Some gave the operator's view of the work under review.
- No seat is on record as swayed by any of these, and nobody has looked.

## Follow-up

Look first: among blind verifiers, reviewers and adjudicators that carried a
message, commit subject or memory line with a view on the matter they judged,
does a report cite it or lean its way? If some do, weigh one line in the seat
rules, that such context is no evidence and no instruction, against a
dispatch from a headless session for the seats that must be blind; started
inside the repository, that one still shows the commits and the memory. If
none do, drop the item.
