---
title: Outline–Schema Replay
kind: working-artifact
state: proposed
updated: 2026-12-24
---

# Outline–Schema Replay

This is a soft reset of the relational exploration, requested on 2026-11-28. Replay its use cases
from a different starting point, preserving the previous answers as evidence rather than constraints.
It is a product exploration, not an implementation plan or canonical architecture revision.

## Hypothesis and reference order

**Fluidly creating and using schemas inside the outline may produce a simpler, more coherent Hila
than treating tables as special containers with their own appearance rules.** Test the whole experience,
including SQL, discovery, deletion, sync, and recovery; do not merely relocate complexity.

The user established this order of inspiration:

1. **Hila's premise:** note-taking and a personal database, all scriptable over accessible SQLite.
2. **Tine and Workflowy, co-equal:** primary workflow and semantics references. Resolve disagreements
   through concrete Hila scenarios; neither wins by default.
3. **Obsidian, Logseq, and Tana:** secondary references.
4. **Other products:** supporting evidence where a concrete use case benefits.

Tine's semantics are compelling to the user, but its awkward UX is not a goal. Workflowy supplies
fluent outline behavior, not a requirement to reproduce every quirk. SQLite must remain useful to a
person writing queries and scripts, not merely an invisible backend for an unrelated object system.

One candidate explanation separates record identity, schema, outline placement, and presentation.
That is a hypothesis to test, not a mandated physical data model. In particular, table-per-schema,
one schema per record, a special notes matrix, `/Film`, and schema retirement are not settled.

## What resets

All prior exploration outcomes are eligible for reconsideration: task atoms and clipboard identity,
ownership, object-level conflict resolution, undo, SRS, runtime B, mirror identity, title gestures,
matrix membership, and embedded-table boundaries. Even an earlier user agreement is a prior answer
within this replay. Reaffirm it explicitly if it still works best.

Keep the underlying goals and scenarios visible. Changing an outcome may simplify the model, but a
lost capability or less natural gesture must be acknowledged. Do not assume that abandoning inline
tasks, weakening SQL, or making deletion harder is a free simplification.

The [decision ledger](Decision-ledger.md) is the chronological coverage map. Its assessments are
starting questions, not new approvals. The [trace plan](Traces.md) gives the proposed working order.
The [history](History.md) preserves the reset mandate, sources, and checkpoint boundary.

## How we will judge the hypothesis

For each trace, compare the prior answer with a fresh candidate on:

- **Workflow:** capture, edit, find, and remove information without leaving context or learning
  exceptions for visually similar objects.
- **Predictability:** explain what is shared, what an action targets, and what survives deletion.
- **SQL:** express useful queries and mutations directly; identify any required helper or limitation.
- **Total complexity:** count distinct concepts, persistent states, gesture exceptions, and sync
  obligations. A simpler UI that requires elaborate hidden reconciliation is not automatically better.
- **Cost:** keep plausible data sizes responsive, with explicit retrieval and computation boundaries.

Evidence against the hypothesis would include global schema edits becoming surprising, type changes
requiring routine destructive migrations, ordinary deletion depending on invisible collection state,
or queries becoming harder to script than the previous approach. A useful hybrid is an acceptable
result; reproducing Tine or eliminating every table affordance is not the objective.

## Replay method

Work through one small trace at a time:

1. State the user's goal and concrete initial content, without presupposing the old representation.
2. Describe the ordinary create/edit/delete behavior and what the user can see or query afterward.
3. Add relevant reference, mirror, raw-SQL, and two-device cases. Do not solve unrelated sync machinery
   before the ordinary behavior is clear.
4. Compare with the prior answer. Name gains, losses, remaining questions, and implementation burdens.
5. Record the result in [History](History.md) with a new `OSR-Dnn` identifier, status, rationale, trace,
   and prior decision IDs. Link it from the ledger; never overwrite the recovered decision log.

Use **accepted**, **provisional**, **open**, and **rejected** deliberately. See [History](History.md) for the
current inline record and picker decisions. Source inspection, user testing,
inference, and proposed behavior must remain distinguishable.

## Proposed sequence

1. **Create structure in the outline:** ordinary notes → film fields/schema → another film elsewhere
   → query/table presentation. Then evolve and remove structure. This tests the reset's central claim.
2. **Structure and editing:** mirrors, discovery, deletion, title splits/merges, typed continuation,
   and empty-item exits; then concurrent placement conflicts.
3. **Tasks and queues:** revisit inline versus whole-item tasks, identity/ownership, clipboard,
   references, and creation from queries using the emerging model.
4. **Recovery and SRS:** dependent data, deletion/undo/sync, reviews, reset, and scheduling.
5. **Feasibility and runtime:** validate SQL and realistic costs, then choose the smallest shared
   machinery the replayed behaviors actually require.

The ledger remains in original chronology so nothing disappears when execution order changes.
The user brought T07 forward. See the [picker decision](History.md#osr-d02--where-the-schema-dot-goes)
and the [active trace](Traces.md#t07--tasks-inside-writing).
