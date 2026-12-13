# The host's search tool finds nothing in the git-ignored feature workspace

## Observation

- The feature workspace, `.crucible/<feature-slug>/`, is git-ignored
  (`skills/redteaming/references/formats.md` § Feature workspace root
  and layout). Seats read it: the terminal pass reads the round
  records, the branch reviewer the ledger's files, a composed reader
  the whole trail.
- On Claude Code (checked 2026-12-13), the host's content-search tool
  given a directory inside a git-ignored tree reports no match for text
  a file there holds; given that file's own path it finds the text. It
  reports no error either way.
- On one code project's feature (2026-12-13) a composed seat reading the
  trail noticed its searches of the workspace came back empty and
  searched with the shell instead. A seat that does not notice takes
  "no match" for absence.

## Follow-up

Weigh one line in the Claude Code adapter pair, where host mechanics
live: a search of the feature workspace names files, or goes through
the shell, because a directory search skips git-ignored paths. Whether
the other host's search does the same was not checked.
