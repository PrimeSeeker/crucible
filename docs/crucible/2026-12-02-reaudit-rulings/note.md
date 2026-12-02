Lane: very-small (operator-confirmed 2026-12-02)

# Reaudit rulings

## Intent

The read of 2026-11-30 reopened four questions and listed observations nobody
had ruled on (`docs/backlog/skill-rewrite-reaudit.md`). The maintainer has now
ruled on the four, and on what the item keeps. This lane records those rulings
where each question lives, cuts the backlog item to what stays open, closes
the report-file item, and corrects one false sentence in the Codex host map.

- **The full-scope pass after every wave stays**, and the question closes:
  1 of 24 later passes raised a MAJOR, present at the first pass, and two
  exemptions were built and rejected before.
- **The terminal pass's wait stays**, and the question closes: 4 of the 6
  answers it waited for changed the artifact.
- **The ledger's questions stay as they are**: later passes may read the
  earlier passes' questions, with no file of their own. The question closes
  on the maintainer's reasons: the threat is anchoring, its impact is unclear,
  it is probably not actionable without a randomized trial, and no further
  machinery is wanted speculatively; on priors it should not matter much.
- **Process notes' unused parts** get a backlog item of their own, for the
  maintainer to look at the notes further; nothing is ruled.
- **The reaudit item keeps** the threads neither read reached and the
  calibrations. Of the observations nobody had ruled on, the real-data
  defects move to an item of their own, and the rest are dropped: slips
  against rules that exist, and process notes outliving their workspace,
  which the maintainer had answered already.
- **The report-file item closes, the misses accepted.** Blind verifiers
  already receive their report path absolute, so the item's suggested fix is
  in place. Of the four bounded-role blind verifiers in the read of
  2026-11-30 whose transcripts show no write of their file, three said they
  had no usable Write tool, and none of those three called Write in its run;
  the fourth followed the host's note. The controller's resume or marked
  save loses nothing.
- **The Codex host map stops saying that every model it names qualifies**
  without the exception the maintainer ruled on 2026-11-27: Codex labels the
  default and alternate roles' models previous generation, and they stay.

Premise: the figures are the read of 2026-11-30's, already in the records
(measured); the report-file claim was measured for this lane from the four
seats' transcripts. Break: none. Nothing shipped behaves differently except
that a reader of the Codex host map is told the exception.

## Change list

- `docs/decisions/branch-review.md`: § An iterative loop with a floor and a
  cap records ruling 1 with its basis; § The ledger's questions records
  ruling 3 with the maintainer's reasons, in place of "has not ruled";
  Rejected gains a file of their own for the ledger's questions; a Changes
  line.
- `docs/decisions/spec-campaign.md`: § Stop rule and cap records ruling 2
  after the paragraph on the wait's 31 hours; a Changes line.
- `docs/decisions/operator-steering.md` § Process notes and
  `docs/backlog/retirement-candidates.md`: their pointer moves to the new
  process-notes item.
- `docs/backlog/process-notes-unused-parts.md`, new: what the read found
  unused, the lapse of the offer at a local merge, the maintainer's words,
  and the follow-up.
- `docs/backlog/real-data-defects.md`, new: the three defects only the
  controller's own runs on real data found.
- `docs/backlog/skill-rewrite-reaudit.md`: the reopened questions and the
  unruled observations go; the unreached threads and the calibrations stay.
- `docs/backlog/review-seat-report-write.md`: deleted.
  `docs/decisions/instruments.md` § Why › Report files and Rejected record
  the finding and the closing in place of their pointers to it; a Changes
  line.
- `skills/using-crucible/references/codex.md` § Model roles: the floor's
  last sentence names the exception; `tests/prose-budget.txt` moves with it.
- `docs/decisions/model-roles-and-effort.md`: its sentence that the host
  map's text is unchanged is corrected. `docs/backlog/codex-host-unmaintained.md`
  loses its floor-sentence bullet and the follow-up's clause on it.

## Acceptance

- `python -m pytest tests/` passes, the prose budget and the generated-file
  check included.
- No document outside the frozen feature folders cites
  `docs/backlog/review-seat-report-write.md`: `git grep -n
  review-seat-report-write -- docs/decisions docs/backlog skills README.md`
  prints nothing.
- `docs/backlog/process-notes-unused-parts.md` and
  `docs/backlog/real-data-defects.md` exist.

## Out of scope

- Any change to the branch-review loop, the terminal pass's wait, the
  ledger's questions or the process-notes rule.
- The blind verifier's model role, and any seat-facing wording on report
  files.
- The Codex roles' models themselves, and the other Codex items.
