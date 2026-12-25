# Nothing says how a range too large for one reading is covered

## Observation

- The branch reviewer's template has the seat read `commits.txt`, then
  `range.diff`, in full (`skills/requesting-code-review/code-reviewer.md`).
  On one code project's review (2026-12-21) that could not be met from
  pass 3 on: the range grew from 96 files to about 115, a diff of about
  26,000 lines (1.6 MB). The branch reviewer read the last wave's diff
  whole and files of its choosing, said in pass 4 that the diff does not
  fit one reading context, and named what it had read. The extra seat on
  another host called its own coverage partial in every pass.
  `docs/decisions/branch-review.md` records the same of one earlier
  branch of 135 files.
- On another branch (2026-12-25) it could not be met from pass 1: about
  100 files, 19,300 lines, also 1.6 MB. In all three full-scope passes
  the branch reviewer read the code, the texts agents read and the
  documents, and took part of the changed tests by the names of the added
  and deleted ones, so a further fresh pass largely skipped the same
  kind of file again. Of two extra seats on other hosts, one said that it
  had not finished the diff and so gave no clearance; the other said that
  it had read it all, which nobody checked.
- Trimming does not make such a range fit. On that branch three context
  lines in place of ten gave 1.3 MB, and leaving out tests and generated
  files, at ten, 1.0 MB.
- What such a pass reads is the seat's choice, and the pass still counts as
  full-scope. The template's Coverage line asks for what was read beyond
  the diff, not for what of the diff was left unread; the seats above said
  that unasked.
- What it costs is not known. A comparison of both seats' findings
  (`docs/decisions/branch-review.md` § What the branch reviewer does with
  the extra seat's findings) cannot show it: a defect in code neither seat
  read appears in neither report.

## Follow-up

Three candidates, none tried: the Coverage line also asking what of the
diff was not read whole, which the controller can hand to the next pass;
a template line that has the seat say, before it reads, what it will read
whole and what it will sample; or a controller's split of the range across
seats. The first is the cheapest and makes the gap visible without closing
it. Look first for a defect found
after such a branch landed, in code its passes had not read.
