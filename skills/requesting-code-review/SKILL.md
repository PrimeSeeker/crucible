---
name: requesting-code-review
description: Use when a branch's tasks are complete or before merging.
---

# Requesting Code Review

Dispatch a whole-branch reviewer: a fresh seat handed precisely crafted context, never your session's history. Mandatory when `crucible:subagent-driven-development` hands over a branch whose tasks are all complete, and before merging any branch; optional, in standalone mode, when stuck, before refactoring or after fixing a complex bug. After an SDD run, run § The branch-review loop; on a branch with no SDD run, § Standalone mode.

**When this skill starts and after compaction, read** `skills/subagent-driven-development/references/dispatch-composition.md` and your adapter's `skills/using-crucible/references/<runtime>-dispatch.md`; both bind as if written here.

## Dispatch the branch reviewer

The range is MERGE_BASE..HEAD, MERGE_BASE = `git merge-base main HEAD` or the recorded branch point; once the base has been merged into the branch, `git merge-base` alone: from the branch point, the range would carry every change that merge brought in. The reviewer builds the diff itself; it never enters your context.

Dispatch instrument `branch-reviewer` from its card, [code-reviewer.slots.md](code-reviewer.slots.md) (template [code-reviewer.md](code-reviewer.md)), on the role the card names.

Confirm each seat's report file as the dispatch composition's item 5 states. Its § Shared-tree rules bind every seat this review dispatches, the status check every review seat (in standalone mode, its `tree-check.txt` in the host's temporary directory).

## The branch-review loop

Severities: BLOCKER / MAJOR / MINOR.

Where the spec's preamble (on the lane, the note's) carries an `Umbrella:` line, take the receiving step of `skills/brainstorming/references/umbrella-children.md` § Under an umbrella before each full-scope pass builds its range and before each fix wave records FIX_BASE.

Where the operator's instructions or request ask for extra seats in the review, read [extra-seats.md](extra-seats.md) in full before the next full-scope pass and after compaction.

1. **A full-scope pass** reads the whole branch. One that leaves no open or new BLOCKER or MAJOR ends the review; one that raises one opens a fix wave. A premise finding, or an `unstated break` put to the operator (below), is a decision ask, not an open BLOCKER or MAJOR (`skills/redteaming/references/premise-asks.md` § Premise findings): a pass leaving only those open ends the review too. The pass that ends it is **the branch review's terminal pass**, a `branch-reviewer` dispatch, never the campaign's terminal-pass instrument; earlier passes are not terminal.
2. **A fix wave**, one fix dispatch plus its scoped re-review, takes what a pass left open. Record FIX_BASE (`git rev-parse HEAD`) as it opens. Dispatch one fresh instrument `implementer` with the complete findings list, its card `skills/subagent-driven-development/implementer-prompt.slots.md` filled by its branch-review fix-wave rules: never per-finding fixers, and off the very-small lane never your own fixes. It answers each finding fixed or NOT CONFIRMED, and each labelled change applied or declined.
   - Findings answered fixed, and changes applied, get the scoped re-review: instrument `re-reviewer`, its card `skills/subagent-driven-development/re-review-prompt.slots.md` filled for a branch-review wave. New BLOCKER or MAJOR breakage joins the open findings; out-of-scope observations go to the ledger as deferred minors.
   - Findings answered NOT CONFIRMED go to Disputes (below). A wave that only disputes has no re-review but counts as a wave; its fix report's concerns become leads for the next full-scope pass.
   - Once the re-review, if any, and the rulings on its disputes are in, append the wave's ledger line (below). After compaction, read the cap from these lines.
3. **After a wave** that leaves no BLOCKER or MAJOR open, each fixed and re-reviewed or dismissed by ruling, run a full-scope pass: scoped re-reviews verify waves, only a full-scope read clears the branch. Skip it where nothing changed since the last full-scope pass: that pass left no BLOCKER or MAJOR open, or a ruling dismissed every one it raised.
4. **Cap: 3 waves**; a dispute's ruling adds no wave. A BLOCKER or MAJOR that would need a fourth is BLOCKED: escalate it to the operator as a decision ask, and enter the answer in `brainstorm-decisions.md` (status: `crucible:brainstorming` § Workspace provisioning). Where the cap is spent, the operator's answer or ruling is the escalation's answer and may open the wave.

A review missing a verdict (a pass that leaves a lead it was handed unruled, a re-review that leaves a fix-report concern unruled) is handled as `crucible:subagent-driven-development § Rules every route shares` states.

**What a wave is for.** Every wave costs a fixer, a re-review and a full-scope pass. One opens for what must change before landing: a BLOCKER or MAJOR, by your grade where it is higher than the reviewer's;  a red suite at Finish (`crucible:subagent-driven-development § Finish`, step 5); a change you adopt from a fresh look; a premise ruling; or work the operator's ruling or answer asks for within the work's scope, anything beyond it being a feature of its own. What the re-review finds incomplete its fixer completes once within the wave, the same re-reviewer checking again in its report. After that a BLOCKER or MAJOR still open, like new BLOCKER or MAJOR breakage, needs the next wave, and a minor is deferred.

Whatever else is worth fixing rides a wave that is open anyway. Once the review has ended with a wave left under the cap, you may open one more, the cleanup wave, for minors, leads and improvements worth that cost to you; polish that changes nothing a reader would do or believe is not. One per branch.

Each change you send beside the findings is labelled `Change (<kind>): <the change> — apply it, or decline it with a reason`, `<kind>` being `improvement`, `ruling` or `requested`. A declined ruling or requested change goes back to the operator. What rode no wave becomes a line under `## Deferred minors`, which the close readout lists with your reason for leaving it.

**An `unstated break`** you can restore to what the base did without giving up anything the operator approved is a fix like any other, named in the close readout. Any other outcome, leaving it broken included, is a decision ask, written open under `## Adjudication rulings`.

**Corrections without a wave.** Once the review has ended and no wave is to follow, a false statement that a review seat's evidence exposes, in a document that neither instructs an agent nor belongs to a feature (its folder, or an open item one in flight builds on), is yours to correct: that statement and nothing more, with the checks that read the document passing, its `## Deferred minors` line marked `— corrected (<commit>)`, named in the close readout. Nobody reviews this edit, which is why it stays that small.

**Disputes** follow `crucible:subagent-driven-development § Disputes and adjudication`. Raise a finding you judge wrong before the next wave opens or with a wave's disputes. Never drop a BLOCKER or MAJOR, nor park one on your own ruling; each dismissed one reaches the operator with its ruling in the close readout.

**Ledger lines:**

- under `## Progress`, per wave: `Branch wave <n>/3 (<X> fixed, <Z> disputed — <one-liners>; commits <a7>..<b7> or none)`; the cleanup wave's, `Branch wave <n>/3 (cleanup, <X> fixed, …)`, so a resumed controller sees it spent. On the lane, the lane ledger's `Wave <n>:` line or its cleanup form instead.
- under `## Deferred minors`, a dispute-only wave's fix-report concerns: `Branch wave <n>: lead: <one-liner>`; and ` — gone (pass <k>)` appended to a line one of pass <k>'s reports triages GONE, where no report of that pass promotes it, confirms it or sends it into a wave.
- under `## Questions`, each Questions item with your disposition, which carries it to the operator or rules on it (the close readout lists them): a pass's as `Branch review pass <k>: <item> — <your disposition>`, a fix report's as `Branch wave <n>: <item> — <your disposition>`; and each declined change, `Branch wave <n>: <the change> — declined: <its reason>`.

When the review ends, return to `crucible:subagent-driven-development § Finish`.

## Standalone mode

For a branch with no SDD run: no ledger, no workspace, no wave loop, no cap.

1. Dispatch the branch reviewer as above, its card filled by its standalone-mode rules. It returns its report as its final message, the record of everything it raises, questions included.
2. Handle the findings yourself, under `crucible:receiving-review`. Fix the BLOCKER and MAJOR findings you confirm, and after substantial fixes run this mode again. A premise finding, or an `unstated break` the loop above puts to the operator, goes to them as a decision ask, never to a fix on your own. The operator decides what remains open.
