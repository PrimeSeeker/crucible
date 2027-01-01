# Seats the artifact-tool deny list does not reach

## Observation

- Since 2026-11-24 the generated instrument agents deny the host's four
  artifact tools on Claude Code, after eight review agents used the
  artifact tool's publish call with edits on their own reports
  (`docs/decisions/instruments.md`).
- On 2026-12-02 (Claude Code 2.1.334) the generated branch-reviewer and
  re-reviewer agents launched with the list, and the session's agent list
  showed each instrument's tools as all but the four artifact tools.
  Whether the host refuses such a call from one was not tested.
- On 2027-01-01 (2.1.358) the host offered artifact tools from an MCP server
  as well, under names the list does not hold. An instrument asked for its
  tools listed none of them; a general-purpose agent listed them all.
- The list reaches only the generated agents. Seats on the template path
  (Claude Code's fallback when an instrument agent is not offered) and the
  seats a controller composes itself (the pre-pass, adjudicators, a fresh
  look, readers) keep the tools; no incident has involved one.

## Follow-up

- If a template-path or composed seat calls an artifact tool, decide how to
  reach it: one line in the seat rules, or a sentence in the composed
  dispatch.
