# The round-0 pre-pass on spec campaigns

## Observation

- Every spec campaign opens with a round-0 pre-pass: one agent checks the
  artifact's claims about code, the liveness of its mechanisms and its
  regex and CLI claims before any panel reads it. Its fixes get no
  verifier; round 1's panel is meant to check them
  (`crucible:redteaming § Round 0 — mechanical pre-pass`;
  `docs/decisions/spec-campaign.md`).
- A first read (2026-11-23) took five one-round campaigns on the folded
  preset and judged who would meet each of round 0's 17 BLOCKER or MAJOR
  findings if the whole campaign were skipped: the implementer 12, the
  task reviewer 1, the branch reviewer plausibly 3, undetermined 1. It
  did not ask whether round 1's panel would meet them, which is the
  question for round 0 alone.
- A second read (2026-12-03) took every spec round-0 pre-pass of both
  re-audits of one code project: 36 pre-passes (crucible 0.33.1 and the
  0.38 pre-releases; standard and folded routes; one to four rounds) and
  their 118 findings staked BLOCKER (2) or MAJOR (116), each finding
  judged by one of five readers. Had round 0 not run, the campaign
  otherwise as it ran, round 1's panel would have met 103 (26 observed,
  a round-1 seat raising the same defect anyway; 77 judged), a later
  round or the terminal pass 2 and nobody in the campaign 7; 6 were
  undetermined. Round 1 read the corrected artifact, so the judged
  figure is an upper bound.
- Had the whole campaign been skipped, the same read gives: the
  implementer 48, the task reviewer 2, the branch reviewer plausibly 11,
  the plan phase 7, nobody 41, undetermined 9. Of the 41, 22 carry a
  cost by the readers' own cost column, and 19 are reasons or
  attributions that no code reads.
- Every round-1 seat on the controller's host read, grepped or ran code,
  in all 36 campaigns; the other host's seats were not measured.
- Round 1 met round 0's fixes. Three readers counted 7 of 17, 9 of 19
  and 10 of 18 fixes later found wrong, incomplete or drifted, and a
  fourth named 6 of 28; in one campaign 7 of round 1's 10 MAJORs sat on
  text that round 0's fixes had added. In most campaigns round 1 also
  raised MAJORs of round 0's own classes that round 0 had missed.
- The 36 pre-passes took 2.37 million seat output tokens, about 66
  thousand each.
- One reader re-judged the first read's five blind: 13 of 17 after-code
  verdicts agreed. The in-campaign verdicts had no second reading.

- A replay (2026-12-03) took four campaigns rich in round-0 findings
  (0.33.1 and the 0.38 pre-releases; standard and folded routes). Each
  campaign's round-1 host panel (14 seats in all; same models; lenses cut
  back where they carried round-0 knowledge; the current seat template;
  no seat on the other host) read the artifact as it stood before round
  0, against the code of that date. Two scorers compared their reports
  with round 0's and with the round 1 that ran.
- Of round 0's 31 MAJORs, the replay panels raised 28 as the same
  defect: 17 at MAJOR and 11 at MINOR only. They raised 2 more only in
  part and missed 1. The 28 drew 62 seat mentions, about 2.2 per finding
  on panels of three or four.
- The replay's BLOCKER and MAJOR findings of round 0's classes came to 34
  seat mentions over 19 defects, against 15 over 13 in the round 1 that
  ran. Design findings came to 20 over 14, against 24 over 16, but the
  round that ran also judged round 0's own fixes.
- Seat output tokens matched the round that ran. The replay also raised
  two factual MAJORs whose claims round 0 had marked true.

## Follow-up

The maintainer reads the pass's purpose this way (2026-12-03): without
round 0, round-1 seats would raise the same false factual claims, a load
of correlated findings to deduplicate that could crowd out their
attention to the design. The replay bears out the first part. Panels
would have met nearly every round-0 MAJOR, mostly with several seats at
once, so the pass saves duplicate work at the merge more than it finds
what panels miss.

Still untested: whether the duplicates crowd out design findings. At
about 2.5 design MAJORs a seat, detecting a fall of half needs about 20
seats per arm; a fall of a fifth needs about 140. Round 0 stays as it
is.
