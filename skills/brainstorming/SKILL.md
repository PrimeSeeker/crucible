---
name: brainstorming
description: Use before any feature work — creating features, building components, adding functionality, or changing behavior.
---

# Brainstorming Ideas Into Designs

Turn an idea into an intent-weighted design spec (§ Spec contract) through collaborative dialogue. Terminal state: invoke `crucible:redteaming`, never an implementation or planning skill; § Handoff states the exceptions, none a planning skill.

<HARD-GATE>
Do NOT invoke any implementation skill, write any code (a context-gathering probe aside, § Context gathering), scaffold any project, or take any implementation action until the design is approved, the spec is written (the lane note, on the very-small lane), and the handoff below has run. This applies to EVERY feature regardless of perceived simplicity.
</HARD-GATE>

"Too simple to need a design" is the anti-pattern: simple features are where unexamined assumptions waste the most work. The design can be a few sentences.

**Stubs.** A reference a section names to read in full binds as if written here. Read it when its step comes, unless read since your last compaction; after compaction, re-read the step in progress's reference first.

## Flow

1. Gather context, aggressively
2. Clarifying dialogue
3. Propose 2–3 approaches
4. Present the design in sections, closing on the arrangement (§ Proposing the arrangement) and any umbrella (§ Umbrellas)
5. Write the spec
6. Spec self-review
7. Provision the feature workspace
8. Campaign gate
9. Hand off

## Context gathering (before any question)

Explore the project state: files, docs, recent commits, existing specs and plans, backlog items touching the area, and open items in their home (`skills/redteaming/references/formats.md` § Open items). Ask nothing the repo can answer. A throwaway probe in the host's temporary directory that answers a question (run a command, try a library call) is context gathering, not code the HARD-GATE forbids: it is never committed, and what it showed enters the dialogue.

**An incoming document** (a requirements document, an issue, an open item, a plan crucible did not write) is the brainstorm's input: what its making settled stays settled until evidence overturns it (requirements the operator or requester approved as its content, design its route reviewed), the dialogue asks only what it leaves open, and what you write still gets its route's review. What it only records is evidence: recheck the observations, and treat a purpose stated or assumed there as unstated; approving the work an item names approves none of its content. A foreign plan takes the route that fits it, proposed at step 4; the spec adds the sections reviewers bind to, and the plan's tasks are reused where the route carries a plan. On the standard route, keep the plan in the feature folder under a descriptive name for `crucible:writing-plans` to read beside the spec. A child's entry in its umbrella is such a document, and a session resuming an effort an umbrella holds starts from that umbrella (§ Umbrella children).

## The dialogue

- One question per message. Where neither request nor context states the purpose, ask for it first, open-ended, with no options; then multiple choice where it fits. Break a topic that needs more exploration into successive questions.
- Scope-decomposition check, early: if the request spans multiple independent subsystems, flag it before refining details, help decompose it into sub-features (the independent pieces, how they relate, their order), then brainstorm the first. Each sub-feature gets its own spec → campaign → plan cycle; where § Umbrellas' criterion holds, brainstorm the umbrella first.
- Focus on understanding: purpose, constraints, success criteria.

**Approaches:** propose 2–3 with trade-offs, leading with your recommendation and why. Apply YAGNI ruthlessly: cut unneeded features from every approach.

**Presenting the design:** in sections scaled to their complexity (a few sentences to a few hundred words), asking after each whether it looks right. Cover architecture, component boundaries, data flow, error handling, testing, the premise and any break (§ Spec contract). Measure the premise first where a context-gathering probe can, on each production route that reaches the behaviour, naming any not measured; a probe that fails or settles nothing is reported as not measured, and a measurement that spends money outside the session or touches production is a decision ask. A step no run has shown, in the premise or in a mechanism the design proposes (an agent's behaviour, a new reading of a text), is measured the same way, on a stand-in where the real run costs: fresh agents given the prompt, a toy of the mechanism. Prefer small units with one clear purpose and well-defined interfaces: if internals can't change without breaking consumers, the boundaries need work. In existing codebases, follow existing patterns and include improvements and bug fixes in or beside what the work changes where they are reasonably safe; propose what significantly exceeds that.

Close the presentation with the arrangement (§ Proposing the arrangement) and by naming the feature worktree, and its base where the git fallback sets it: the operator's approval of that message carries the arrangement and is the request `crucible:using-git-worktrees` needs. Choose `<feature-slug>` before the worktree: it names the branch, the feature folder and the workspace. Before the first write, establish the worktree with that skill's Steps 0–1 on a branch named for the slug (its setup and baseline steps wait for SDD Setup). It is this feature's own even inside another feature's worktree, and the spec, the workspace and the records all live there.

### Proposing the arrangement

**As the design presentation closes, before choosing the preset, read `skills/brainstorming/references/proposing-the-arrangement.md` in full.** The preset and, where a spec campaign follows, the campaign's shape are your calls, stated with their reasons; the operator may veto either. The very-small lane is entered only by the operator's approval of the design that proposes it. Record the preset the approved design carries, whatever it is, as the route entry in the brainstorm decision record (§ Workspace provisioning). An entry `accepted` or `firm` enters its preset; a fold or a lane with none is not entered downstream. A feature past step 4 keeps its preset, except through an unfold, a late split (§ Umbrella children) or the lane's upgrade hatch (`skills/subagent-driven-development/references/very-small-lane.md`). The hatch is the one route entry mid-flight: its answer to move is recorded in the same record. Folding a design whose spec is written is a supersede.

### Umbrellas

Where an effort's sub-features share decisions, an order, or both, an umbrella (`<feature-folder>/umbrella.md`) holds it, proposed at step 4 with its review: a spec campaign or the operator's approval. **Before proposing or writing an umbrella, read `skills/brainstorming/references/umbrellas.md` in full, and re-read it after compaction.**

### Umbrella children

**Before writing an umbrella, brainstorming a child of one, or resuming an effort one holds, read `skills/brainstorming/references/umbrella-children.md` in full, and re-read it after compaction.**

## Spec contract

**Verification at the moment of writing.** Check each sentence claiming something about existing code, files or tool behavior as you write it (read the file, run the command), never in a later sweep; mark what cannot be checked now `UNVERIFIED` rather than asserting it. Treat every unverified claim in a draft as wrong until checked.

Audience: the agent fleet. The spec quotes no operator message: the Intent states the goal in its own words, and the asking messages go to the request file (§ Workspace provisioning). Sections, in order:

- **Intent** — problem, goals, non-goals, the premise, and any break this landing makes, saying until when or that it is permanent: something the base does today stops working, or a path someone can reach fails. Work nobody can reach yet is not a break. The premise is the observation the feature rests on and whether it was measured, or, in a clause, that there is nothing to measure.
- **Decisions** — each with rationale. A decision is lightly held (downstream may flip it with a logged rationale) unless firm; a firm one, recorded `firm` (§ Workspace provisioning), says in its rationale that it is the operator's firm preference.
- **Constraints & invariants** — binding by construction: invariants every task must keep, not a requirement one site meets. Every downstream agent reads it here, in the spec at its pinned revision.
- **Interfaces & boundaries**.
- **Acceptance** — observable outcomes, each mapping to a standing test or a one-time check (`crucible:writing-plans` § Acceptance maps to checks) or stating why neither.
- **Mechanism sketches** — advisory; implementers and planners may replace them.

What binds in a spec and how binding text is read: `skills/subagent-driven-development/references/review-terms.md` § What binds in a spec; how the spec changes after the campaign's close: `skills/redteaming/references/flip-paths.md`.

No code beyond illustrative fragments in advisory sections. Keep binding sections at intent altitude: mechanism detail in them is a campaign finding.

**Persistence:** the spec is `<feature-folder>/design.md`, the folder by default `docs/crucible/<YYYY-MM-DD>-<feature-slug>/`; the folder layout, the role names `<feature-folder>/folded.md` and `<feature-folder>/note.md` (the two small routes), and the birth and resolve steps are in formats.md § Feature folder. The first spec write creates the folder by the birth step; every later write (a resumed brainstorm, an amendment at the campaign gate, the hatch's spec) finds it by the resolve step. Commit the spec on the feature branch: worktree agents can't read gitignored files. A shipped spec is never silently edited.

**Deferral device.** Detail an implementer at the code will judge better is deferred, not pinned: mark it `Deferred to implementation: <what>` on its own line or bullet, in the section that owns it. Until the plan names its owner, a deferred item is owner-pending, the only stage at which it may be unowned. What is never deferrable, and how the plan gives each marker an owning task: `crucible:writing-plans` § Deferring detail.

### The folded lane — the combined spec+plan document (step 5)

Where the approved design carries the folded preset, this step writes one combined spec+plan document in place of a spec. **Before writing it, read `skills/brainstorming/references/folded-lane-document.md` in full.**

### The very-small lane

On the very-small lane the lane note takes the spec's place. **Before drafting it, read `skills/brainstorming/references/lane-note.md` in full.**

## Spec self-review

After writing, re-read with fresh eyes (where step 4's answer approved a draft, this ran on the draft):

1. **Placeholder scan:** fix any "TBD", "TODO", incomplete section or vague requirement. A `Deferred to implementation:` marker is exempt: it records who decides, not an unfinished sentence.
2. **Internal consistency:** do sections contradict each other? Does the architecture match the feature descriptions?
3. **Scope check:** focused enough for a single implementation plan, or does it need decomposition? Parts meeting § Umbrellas' criterion take an umbrella; on an umbrella's own draft, ask it of each child.
4. **Ambiguity check:** where a requirement reads two ways, pick one and make it explicit, unless it carries a `Deferred to implementation:` marker; then picking is the implementer's job.
5. **Evidence check:** every claim § Spec contract's verification rule covers was verified when written or carries `UNVERIFIED`; resolve the tags now, or leave them standing as declared input for the campaign. Then the **consumer sweep**: for each symbol, file or interface the design changes, deletes or constrains, find its existing consumers by search, not from memory, and account for each in the design. A rule stated in more than one place (docs, prompts, templates) is such an interface: its consumers are every site stating it, found by searching its key terms. Then the **trace**: for each rule the design ties to a trigger ("at each X, do Y"), name every route (standard, folded lane, very-small lane, umbrella) and phase (brainstorm, spec campaign, plan phase, execution, branch review, finish) that must reach it, and the moment X occurs in each; where X occurs and nothing reaches the rule, the design has a gap.
6. **Raise list**, a required output, written into the Intent after its breaks: one line for each error type the design lets be raised where it was not before, the types that exist today first. The line names the type's handlers, found by search from the raise up to the run's end, and what stops there: the call, its unit, the stage or the run. A stop wider than today's is also stated as a break. With no such type, no list.

Fix inline; no re-review loop.

## Workspace provisioning

Provision one workspace per feature now, by the provisioning step of formats.md § Feature workspace root and layout. Then write the **brainstorm dialogue's decision record** to `<workspace>/brainstorm-decisions.md`: one entry per dialogue decision, with the decision, its rationale, and its status with its proposer, the operator or the controller (`accepted — proposed by the controller`). Statuses: `open`; `accepted`, the default for any approval ("+", "OK" and "your call" included), meaning "this until new evidence arrives"; `firm`, only on the operator's explicit word, never inferred from an approval. An answer that leaves the call to you ("your call") is recorded `accepted — delegated to the controller`, in the proposer's place, never as the operator's ruling or choice.

Then write the request to `<workspace>/request.md`: the message that asked for the work and each later message that changed what was asked, quoted verbatim, a message you are unsure changed it included. Beside an approval, quote the option approved, marked as your text; beside a message pointing to a document, its path. A child of an umbrella quotes only its own brainstorm's messages. Redact nothing: like the workspace, the file is never committed. Later messages changing the ask are appended to it, and later operator rulings enter the decision record.

## Campaign gate

None on the very-small lane or where step 4's answer approved a draft. Otherwise present inline the decision record's decisions, its open decision asks and the campaign shape stated at step 4, with any revision since and what it changed, and say what changed in the spec since the design as the operator approved it, or since their last answer here; the gate never requires reading the spec file, and shows whatever part of it the operator asks for. Record the shape as one gate entry in the decision record, a revision noted under it as your call; the campaign-start readout names any departure from it. Wait for the operator only where this message carries a decision ask: one the record holds open, or a change the test in `crucible:using-crucible` § Decision asks sends to them; otherwise hand off. While waiting: changes requested → amend the spec, re-run the self-review, update the decision record, re-gate; approved → hand off.

## Handoff

Invoke `crucible:redteaming` to run the spec campaign.

On the very-small lane, invoke `crucible:subagent-driven-development § The very-small lane` instead, with the committed lane note and the decision record's lane entry as its inputs: the lane's terminal state, and the one implementation handoff this skill makes, licensed by the operator's confirmation at step 4 and by nothing else.

An umbrella's handoff follows its review (`skills/brainstorming/references/umbrellas.md` § Review); one approved without a campaign has its landing as its terminal state.
