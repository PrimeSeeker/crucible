# One paragraph was rewritten three times inside one fix wave

## Observation

- A fix wave ends with a scoped re-review, and new BLOCKER or MAJOR
  breakage it finds joins the open findings
  (`skills/requesting-code-review/SKILL.md` § The branch-review loop;
  `skills/subagent-driven-development/re-review-prompt.slots.md`). A
  false sentence in a document the wave wrote is such a finding where
  the document binds; the fix is the controller's to word.
- On one code project's branch review (2026-12-12), wave 6 changed how
  one value is computed, and one paragraph of the project's decision
  record described the rule. Inside that wave the paragraph was written
  three times:
  - first as a list of cases; the re-reviewer generated inputs on which
    a case was missing;
  - then, on the controller's instruction to say what each value is, as
    a restatement of two rules that docstrings in the code already
    state; the re-reviewer generated inputs on which two of its
    sentences were false (48 and 51 places of about 17,600);
  - last as two pointers to the docstrings that own the rules, with the
    restatements deleted. The third check was clean.
- Each rewrite followed the controller's instruction, and each check was
  a full re-review dispatch. What ended the loop was a rule about form:
  a record names a computed rule by pointing to the one statement that
  owns it, and gives instances as instances.

## Follow-up

A hunch, from one wave: where a re-review finds a second false sentence
in prose a wave wrote about computed behaviour, the next fix is a
pointer to the statement that owns the rule, not another rewrite. Its
home may be the project's own documentation rules and not crucible; the
part that could be crucible's is a line in the re-review card or in
`crucible:writing-skills § Reader cost`'s neighbourhood on restated
rules. Look for the pattern in other runs' records first.
