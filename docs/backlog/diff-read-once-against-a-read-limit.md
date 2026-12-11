# "Read the diff once" cannot be followed past the host's read limit

## Observation

- A review seat builds its range's diff into a file and reads it, "each
  once" (`skills/subagent-driven-development/references/seat-rules.md`
  § Building the diff).
- On one code project's branch review (2026-12-11, Claude Code), a
  branch reviewer reported that the instruction could not be followed:
  the host's file-read tool has a size limit per call, so a large hunk of
  the diff had to be read in parts.

## Follow-up

Reword to what the rule is for (the diff is read from the file, whole,
and not rebuilt or re-read to confirm), or say in the adapter that a
read in parts counts as one. One seat's remark.
