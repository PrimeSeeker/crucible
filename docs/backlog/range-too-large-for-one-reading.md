# Nothing says how a range too large for one reading is covered

## Observation

- The branch reviewer's template has the seat read `commits.txt`, then
  `range.diff`, in full (`skills/requesting-code-review/code-reviewer.md`).
  On one code project that could not be met on most of its larger features
  of December 2026: 14 of them, 52 full-scope passes, had ranges of 1.2 to
  4.0 MB, and trimming does not make such a range fit. On one, three context
  lines in place of ten gave 1.3 MB for 1.6, and leaving out tests and
  generated files, at ten, 1.0 MB.
- The seat says what it left out. Each of the branch reviewer's 52 reports on
  those ranges gives an account of what it read, and nearly all name parts
  read only in part or by name; a few say that they read the whole. In two
  reviews the next pass was then asked for the tests left out, and read them
  in full.
- What goes unread is mostly the same kind of file: the bodies of added
  tests, and generated files. Seats read the code and the texts agents read,
  and the removed tests by their lines in some passes, by name alone in
  others. Since 2027-01-01 the template asks for each acceptance criterion
  whether its test replaces what the criterion is about, which sends a seat
  to some of those tests.
- What the rest costs is not known. A comparison of both seats' findings
  (`docs/decisions/branch-review.md` § What the branch reviewer does with
  the extra seat's findings) cannot show it: a defect in code neither seat
  read appears in neither report.

## Follow-up

Look for a defect found after such a branch landed, in code its passes had
not read. With one, weigh a template line that has the seat say, before it
reads, what it will read whole and what it will sample, or a controller's
split of the range across seats. Neither has been tried.
