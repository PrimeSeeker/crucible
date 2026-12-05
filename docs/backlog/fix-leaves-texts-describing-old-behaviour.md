# A fix changed behaviour and left texts describing the old behaviour

## Observation

- A fix report answering `fixed` names the sibling instances of the defect
  pattern in the diff the findings are against, or none
  (`skills/subagent-driven-development/implementer-prompt.md`), and the
  re-reviewer confirms the report names them
  (`skills/subagent-driven-development/re-review-prompt.md`). The
  re-reviewer reads the fix diff and what its dispatch lists, nothing else.
- On one code project's branch review (2026-12-05), a MINOR said a figure
  shown to an agent and the prompt describing it disagreed. The cleanup
  wave's implementer changed the code to what the one prompt the finding
  named already said, and reported that no prompt needed an edit. Two other
  prompts, written earlier on the same branch, described the old
  computation.
  - The re-review found the finding addressed.
  - The next full-scope pass found the two prompts, at MINOR.
  - The controller's fix brief had named the code and the one prompt, not
    every text stating the figure.
- So the wave left the defect it was opened for, a text and the code
  disagreeing, standing at two other sites, and neither the report's
  sibling line nor the scoped re-review was placed to see it.

## Follow-up

Weigh whether a fix that changes behaviour, as against text, owes in its
report the texts that describe that behaviour, found by search: the
consumer sweep `crucible:brainstorming` § Spec self-review asks of a
design. Weigh also whether the re-review checks that search or only that
the report carries one. One instance so far. Its cost under the cap is in
`cleanup-wave-incomplete-fix.md`.
