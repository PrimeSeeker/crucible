# A micro-test's control can carry the guidance already installed

## Observation

- `crucible:writing-skills` § Micro-test wording first asks for a no-guidance
  control. Its Claude Code entry (§ The host's own tooling) starts the test
  outside any repository, which keeps a project's instruction files out of
  the test agent's context and leaves the user's own there: seen on
  2027-01-01 (2.1.358), with a list of the installed skills beside them.
- Where the text under test, or an earlier version of it, is already in
  those files, the control gets it too; where it is in an installed skill,
  the control can load it. The author sees a quiet control with nothing
  saying why. Crucible's own skills are the likely case: their author
  usually runs an installed crucible.
- Nobody is on record as misled by it. Two reviewers of one change asked
  about it separately. The Codex entry already says that the no-guidance
  run is one where the skill is not installed.
- The host offers ways that nobody has tried for this. By `claude --help`
  (2.1.358), `--setting-sources` picks which settings load, `--safe-mode`
  starts with the customizations off, custom agents among them, and `--bare`
  skips instruction files but still resolves skills and, for Anthropic's own
  API, takes no subscription login. The `Explore` agent starts with no
  instruction files (`skills/using-crucible/references/claude-code-dispatch.md`).

## Follow-up

When a micro-test next takes text that is installed on the author's machine,
ask its control what it was started with, and try the options above until one
leaves the installed text out while `--agents` still loads the variant. Then
say so in the Claude Code entry, in a sentence.
