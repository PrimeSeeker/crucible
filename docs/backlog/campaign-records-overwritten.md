# A later spec campaign overwrites an earlier one's records

## Observation

- A feature's spec campaigns all write to one workspace,
  `.crucible/<feature-slug>/campaigns/spec/`. A successor spec gets its
  own campaign, and "the round counter does not carry over"
  (`skills/redteaming/references/flip-paths.md`, its Supersede path). A feature
  that returns to brainstorming keeps its workspace too: re-running
  provisioning "changes nothing"
  (`skills/redteaming/references/formats.md` § Feature workspace root and
  layout). Nothing says what becomes of the earlier campaign's records.
  The next campaign writes `round-00/`, `round-01/` and so on over them.
- Seen in a re-audit (2026-12-03): one feature ran three spec campaigns
  on one workspace in a day. The second campaign's round-1 record was
  gone, overwritten by the third campaign's, and the read had to rebuild
  it from the seat reports.
- Not observed, but read from the text: rehydration resumes at "the
  highest record number" (`crucible:redteaming` § Inputs and state). If an
  earlier campaign ran more rounds than the current one has reached, a
  resume after compaction lands on the earlier campaign's round and its
  state line.
- What lived only in the earlier records is lost: its deferrals, its
  rulings' trail and its seat reports. The superseded spec stays in the
  feature folder as "the forensic record", but its campaign does not.

## Follow-up

Before a campaign's first record, move any earlier campaign's records
aside, under a name that keeps them and that rehydration does not read
(`campaigns/spec-<n>/`, say). Any open item they still hold carries
over the way a successor's carries.
