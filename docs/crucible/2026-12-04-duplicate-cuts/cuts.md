# The cut list

Each row is one removal. "Keeper" is the site that still states the cut content to the same reader, with why that reader has it loaded; "none" marks text no reader acts on, with the reason. Paths are from the repository root; `SDD` abbreviates `skills/subagent-driven-development`. Line numbers are those of master `7c76eb2`.

## Brainstorming and redteaming

| # | Site | What goes | Keeper |
|---|---|---|---|
| 1 | `skills/redteaming/references/folded-lane.md:3` | "Entry is the route entry recording the preset the approved design carried at brainstorming's present-the-design step;", the sentence then opening "Nothing folds a feature later." | `skills/redteaming/SKILL.md` § The folded lane: the condition that sends the controller to this file is that route entry. |
| 2 | `skills/redteaming/references/folded-lane.md:9` | "The workspace and record formats are unchanged; the absent plan-phase record is the fold, not a gap." | Same file, line 3: "The spec campaign otherwise applies unchanged." The folded lane's controller never looks for a plan-phase record. |
| 3 | `skills/redteaming/references/folded-lane.md:13` | "The close hands off directly to SDD. SDD and the branch review run with standard caps and inputs; the plan pointer names the combined document, so seats read all of it, by design." | `skills/redteaming/SKILL.md` § Exit (the handoff, the document being the plan); `skills/writing-plans/SKILL.md` (the pointer `Spec: this document`, seats reading the whole document). The second sentence is about phases this file's reader does not run. |
| 4 | `skills/brainstorming/references/proposing-the-arrangement.md:23-26` | The "Route-specific:" list, both items. | Very-small: `skills/brainstorming/SKILL.md` § Proposing the arrangement (the lane is entered only by approval of the design proposing it) and § The very-small lane (the note's read trigger). Folded: none; the item says where another skill keeps its rules, which that skill's own read trigger loads. |
| 5 | `skills/redteaming/references/plan-phase.md:7` | "Its report, `campaigns/plan/round-01/seat-p0.md`, is a seat report for every purpose." | `skills/redteaming/references/round-record.md`, the plan-phase entry of its Special records list; `skills/redteaming/seat-prompt.slots.md` names the file at dispatch. |
| 6 | `skills/redteaming/references/plan-phase.md:10` | ", running its two mandates in their order (`skills/redteaming/terminal-pass-prompt.md`)" and "Its report lands as `campaigns/plan/round-01/terminal-pass.md`." | The mandates and their order are the seat's, in its template, which the controller does not read; the report path is on `skills/redteaming/terminal-pass-prompt.slots.md`, filled at dispatch, and in `round-record.md`'s layout. |
| 7 | `skills/redteaming/references/plan-phase.md:22` | "`confirmed` written last; the pass's `Record corrections: <N>` outcome and any line on a misleading record go under its `## Terminal pass`." | `round-record.md`, the plan-phase entry, which the line's remaining pointer names. |
| 8 | `skills/redteaming/references/round-record.md:27` | "Stop-rule inputs, cap arithmetic, parked and deferred minors and quorum status are computed from the round records." | `skills/redteaming/SKILL.md` § Overview ("every judgment is computed from the records") and its cap-arithmetic line. |
| 9 | `skills/redteaming/references/round-record.md:37` | ", each written only after its phase's outputs are on disk" | `skills/redteaming/SKILL.md`, the State line paragraph. |
| 10 | `skills/redteaming/references/round-record.md:56` | "It is the blind verifier's sole mandate input: fix list + diff, never rationale." | `skills/redteaming/references/fix-application.md`, first paragraph and the verifier step, which field 6 itself points to; `skills/redteaming/verifier-prompt.slots.md` ("Blind by design"). |
| 11 | `skills/redteaming/references/round-record.md:65` | "It runs no blind verifier, and with no merge has no question dispositions: its agent's questions are answered in its readout." | `skills/redteaming/SKILL.md` (round 0 gets no blind verifier); `skills/redteaming/references/merge-and-finding-hygiene.md` (round 0's questions, answered in its readout); the entry's own field list omits fields 5 and 7. |
| 12 | `skills/redteaming/references/round-record.md:66` | "Field 8, the close, is recorded before any second read and delivered after it, its corrections recorded first." | `skills/redteaming/SKILL.md` § Stop rule and terminal pass, the After the pass paragraph. |
| 13 | `skills/redteaming/references/fix-application.md:19` | ", writing `verifier-recheck.md`; a spec campaign's rulings list's verifier and re-check write `verifier-rulings.md` and `verifier-rulings-recheck.md`" | `skills/redteaming/verifier-prompt.slots.md`, the report-path slot, which the sentence's "filled as its card states" already names; `round-record.md`'s directory listing. |
| 14 | `skills/redteaming/references/panels.md:15` | ", its one-line description in the lens slot as for a roster lens" | `skills/redteaming/seat-prompt.slots.md`, the lens slot. |
| 15 | `skills/redteaming/references/formats.md:74` | "- Nothing but the birth creates a feature folder." | The bullet above it: Resolve covers "every other consumer" and creates nothing. |
| 16 | `skills/redteaming/seat-prompt.source.md:13` | "Write only your own report path." | § Read-only seats, spliced into the same template, which states what the seat may write: its report file and scratch material in the directory its card's scratch slot names. The cut sentence left the scratch material out. |
| 17 | `skills/redteaming/terminal-pass-prompt.source.md:32` | "; write only your own report path" | As row 16. |
| 18 | `skills/brainstorming/SKILL.md:77` | "A child of an umbrella carries the umbrella line in its preamble on every route (§ Umbrella children)." | `skills/brainstorming/references/umbrella-children.md`, The umbrella line, read in full before a child's brainstorm. |
| 19 | `skills/brainstorming/references/lane-note.md:18` | "Under an umbrella the note's preamble carries the umbrella line (`skills/brainstorming/references/umbrella-children.md`)." | As row 18. |
| 20 | `skills/brainstorming/SKILL.md:113` | "; its records live under `<workspace>/campaigns/spec/`. After it converges, its own close readout names the next handoff (`crucible:redteaming` § Exit)." | `skills/redteaming/SKILL.md` (where its records live; § Exit). Brainstorming's terminal state is the invocation; it acts on neither. |
| 21 | `skills/brainstorming/references/umbrella-children.md:7` | "A child's brainstorm takes its entry as an incoming document (§ Context gathering)." | `skills/brainstorming/SKILL.md` § Context gathering, the incoming-document paragraph's last sentence. |
| 22 | `skills/brainstorming/references/umbrellas.md:3` | "When to propose one: `crucible:brainstorming` § Umbrellas; sub-features that fail its test are separate features." | `skills/brainstorming/SKILL.md` § Umbrellas and the scope-decomposition check, the only route into this file for the reader who proposes one. |

## Subagent-driven development

| # | Site | What goes | Keeper |
|---|---|---|---|
| 23 | `SDD/references/seat-rules.md:3` | "Redteam seats, the terminal pass, the branch reviewer, an umbrella's closing-review seats and implementers raise premise findings; a task reviewer raises none." | None: the preamble is spliced into no template, and which seats raise premise findings is set by which templates take § Premise findings. |
| 24 | `SDD/references/review-terms.md:3` | "Each site applying an arrangement question says what its answer decides there." | None: a statement about how other files are written. |
| 25 | `SDD/references/seat-rules.md:53` | "A firm decision shown wrong is a premise finding instead." | § Premise findings, spliced into every template that takes § Binding items and unrecorded choices: a firm decision shown wrong is a premise finding, and any other binding item keeps its route. |
| 26 | `SDD/references/what-a-report-voices.md:5` | "Those of a fix report no re-review reads, from a wave that only disputes, become leads." | `SDD/references/task-loop.md` (the dispute-only wave) and `skills/requesting-code-review/SKILL.md` § The branch-review loop, step 2: the two places such a wave is run. |
| 27 | `SDD/references/what-a-report-voices.md:10` | "; what the branch reviewer's ruling on one opens is `crucible:requesting-code-review` § The branch-review loop's to say" | None: it says where a rule lives. The branch review's controller has that skill loaded. |
| 28 | `SDD/references/task-loop.md:31` | "; the status check applies (`crucible:subagent-driven-development § Rules every route shares`)" | `SDD/SKILL.md` § Rules every route shares, which lists the task reviewer among the status check's windows. |
| 29 | `SDD/references/task-loop.md:31` | "Never accept a review missing a verdict (`crucible:subagent-driven-development § Rules every route shares`); an unruled concern is one." becomes "An unruled concern is a missing verdict." | `SDD/SKILL.md` § Rules every route shares (a review missing a verdict goes back to its seat). |
| 30 | `SDD/references/very-small-lane.md:7` | ", and enter the answer in `brainstorm-decisions.md` (status: `crucible:brainstorming` § Workspace provisioning)" | `SDD/SKILL.md`, Disputes and adjudication: an operator's answer to any decision ask is entered there, a rule every route shares. |
| 31 | `SDD/references/very-small-lane.md:12` | ", and commit nothing while it works" | `SDD/references/dispatch-composition.md` § Shared-tree rules, read when the skill starts. |
| 32 | `SDD/references/very-small-lane.md:29` | "Adjudications go under `## Adjudication rulings`, as everywhere." | `SDD/SKILL.md` (every ruling is a ledger entry; the ledger's sections) and `SDD/references/disputes-and-adjudication.md` (Outcomes). |
| 33 | `SDD/references/disputes-and-adjudication.md:20` | "The status check applies." | `SDD/SKILL.md` § Rules every route shares, which lists the adjudicator among the status check's windows. |

## The other skills

| # | Site | What goes | Keeper |
|---|---|---|---|
| 34 | `skills/requesting-code-review/SKILL.md:16` | "Every deferred minor and lead in the ledger reaches it." | `skills/requesting-code-review/code-reviewer.slots.md`, the ledger-minors slot, filled at this dispatch. |
| 35 | `skills/requesting-code-review/SKILL.md:54` | "With no defect to confirm, none is answered NOT CONFIRMED or disputed." | Same file: the change's own form ("apply it, or decline it with a reason") and step 2 ("each labelled change applied or declined"). |
| 36 | `skills/requesting-code-review/SKILL.md:54` | "An applied one goes to the re-review, which checks it landed and broke nothing." | Same file, step 2 (changes applied get the scoped re-review); `SDD/re-review-prompt.slots.md`, the findings slot. |
| 37 | `skills/requesting-code-review/SKILL.md:81-85` | § Common Rationalizations, its one row. | Same file, § Dispatch the branch reviewer: the reviewer builds the diff itself, and it never enters the controller's context. |
| 38 | `skills/requesting-code-review/code-reviewer.source.md:15` | "Never move HEAD here." | § Read-only seats, spliced two lines above. |
| 39 | `skills/writing-plans/SKILL.md:47` | "; its implementer attributes, and its task reviewer (or the branch reviewer, for a marked task without one) checks, each position's basis from its entry's proposer and status" | The three seat templates, each telling its own seat. The plan author acts on the half that stays: naming the record among the task's inputs. |
| 40 | `skills/writing-plans/SKILL.md:81` | "; on its close, invoke `crucible:subagent-driven-development`, as the close readout states (`crucible:redteaming` § Exit)" | `skills/redteaming/SKILL.md` § Exit, loaded by the invocation the sentence keeps. |
| 41 | `skills/systematic-debugging/root-cause-tracing.md:5` | "Never fix only where the error appears, which treats a symptom: trace backward through the call chain to the original trigger and fix there." | `skills/systematic-debugging/SKILL.md`, Phase 1 step 5, the only route into this file. |
| 42 | `skills/systematic-debugging/condition-based-waiting.md:41` | "It is not a runnable script, so it carries no platform requirement." | None: it explains why the file has no platform note. |
| 43 | `skills/using-git-worktrees/SKILL.md:43` | "The user has asked for an isolated workspace (Step 0 consent)." | Same file, Step 0, the only way to reach Step 1a. |
| 44 | `skills/using-git-worktrees/SKILL.md:66` | The rationalization row "The trailing slash is cosmetic". | `skills/using-git-worktrees/references/git-fallback.md`, Safety Verification, read before the one command the slash matters to. |
| 45 | `skills/writing-skills/SKILL.md:79` | "For an agent that knows a rule and breaks it; other failures take the table's forms." | Same file, the table of § Match the form to the failure, whose first row sends the reader to the toolkit. |
| 46 | `skills/using-crucible/references/claude-code-dispatch.md:3` | "the model named explicitly, " | `skills/using-crucible/SKILL.md` (dispatching any agent: name its model) and `SDD/references/dispatch-composition.md` § Models and effort. |

## Candidates left in place

The search proposed 137 removals; these 46 are the ones whose keeper was checked and found to cover the cut. The rest stay, for one of these reasons:

- a rationalization or red-flag row whose quoted excuse the body does not name;
- a repeat placed at the point of action for a rule with an incident behind it (the verifier's blindness, naming the model, the lane's overrides in the dispute reference, the quorum and `degraded` rule);
- a clause that is its rule's only reason;
- a `SKILL.md` line that survives compaction where its reference is not re-read;
- a second site that adds a condition, a case or an actor, and so is no duplicate.

One pair was cut in one direction only: the dispute-only wave's concerns were proposed for removal both in `what-a-report-voices.md` and in `skills/requesting-code-review/SKILL.md`, each naming the other as keeper. Row 26 cuts the first; the second stays.
