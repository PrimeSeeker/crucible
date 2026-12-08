Lane: very-small (operator-confirmed 2026-12-08)

# Backlog items join the reference scanner

## Intent

Backlog items cite skill sections (`crucible:<skill> § <heading>`), decision
records and other files, and those headings move. The reference scanner
(`tests/test_references.py`, `iter_scan_files`) reads `skills/`, `hooks/`,
`docs/decisions/*.md` and `docs/upstream.md`, not `docs/backlog/`, so a
reference that goes stale in an item is caught only by a reader. The goal:
the scanner reads every `docs/backlog/*.md`, and the tree passes it.

Premise, measured on 2026-12-08 at `e62ac93` by running the scanner's six
checks over `docs/backlog/*.md` with the file list widened, nothing
committed: five checks found nothing; the anchor check found two.

- `docs/backlog/visual-companion.md` cites `crucible:brainstorming` § Context
  gathering; the heading is "Context gathering (before any question)". A
  stale citation.
- `docs/backlog/codex-host-unmaintained.md` cites `AGENTS.md` § Authoring
  rules, which exists. The scanner resolves a bare basename it does not map
  against the citing file's directory, so it looked for
  `docs/backlog/AGENTS.md`. A scanner gap, not a stale citation.

Backlog items read as the decision records do: a bare `README.md § <heading>`
cites the root `README.md`. In the records, the map and the backlog, a bare
`AGENTS.md § <heading>` cites the root `AGENTS.md`; no record or the map
cites it today.

Non-goals: the other unscanned docs (`docs/*.md` beyond the map, the root
`README.md` and `AGENTS.md`). Measured the same way, `docs/authoring.md`
gives four false hits: its tables cite sibling files by bare basename
(`seat-rules.md`, `review-terms.md`), which the scanner cannot place, and
placing them is a decision of its own.

No break: an existing citation in a scanned surface keeps its meaning.

## Change list

- `tests/test_references.py`: `iter_scan_files` adds `docs/backlog/*.md`;
  `_is_docs_surface` covers it; `_DOCS_SURFACE_BASENAMES` maps `AGENTS.md`
  to the root file; `_DOCS_SURFACES` (the seeded docs-surface tests' list)
  gains a backlog item; a seeded test shows a bare `AGENTS.md §` citation
  from a docs surface resolving to the root file. The module docstring and
  the comments stating the scanned surfaces follow.
- `docs/backlog/visual-companion.md`: the citation names the full heading.
- `docs/authoring.md` § Reference convention: its opening names the backlog
  among the scanned surfaces, and § 4 states that backlog items follow it
  and that a bare `AGENTS.md` cites the root file.
- `docs/decisions/authoring-crucible.md`: the Decision's "How records cite"
  paragraph says the scanner also checks backlog items, with a `## Changes`
  line, since what the scanner checks is the recorded position.
- `docs/backlog/backlog-references-unchecked.md`: deleted, resolved.

## Acceptance

1. Every `docs/backlog/*.md` is a scan target (fails at `e62ac93`, 24
   unscanned):
   `python -c "import sys; sys.path.insert(0,'tests'); import test_references as t; from pathlib import Path; r=t.REPO_ROOT; s={t._rel(r,p) for p,_ in t.iter_scan_files(r)}; m=[p.as_posix() for p in sorted(Path('docs/backlog').glob('*.md')) if p.as_posix() not in s]; print('unscanned:',len(m)); sys.exit(1 if m else 0)"`
2. Seeded tests exercise a backlog surface:
   `python -m pytest tests/test_references.py -q -k backlog` collects at
   least one test and passes (at `e62ac93` it collects none, exit 5).
3. `python -m pytest tests/` passes, with
   `docs/backlog/codex-host-unmaintained.md`'s `AGENTS.md` citation as
   written: the scanner resolves it, the item is not reworded to suit.
4. The suite holds a seeded test in which a docs surface's bare
   `AGENTS.md § <heading>` resolves to the root `AGENTS.md`: a real heading
   passes and a missing one fails.

## Out of scope

- Scanning `docs/*.md` beyond the map, the root `README.md` or `AGENTS.md`,
  and how bare sibling basenames resolve there.
- The frozen feature folders under `docs/crucible/`.
- Any change to what the six checks test.
