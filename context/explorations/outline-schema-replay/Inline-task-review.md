---
title: Inline tasks — motivation and complexity review
kind: working-artifact
state: proposed
updated: 2026-11-29
---

# Inline tasks: motivation and complexity review

The user selected T07 ahead of T01 to investigate whether multiple tasks inside a paragraph and
inline atoms offer a valuable bridge between writing and SQL. This review reopens D04–D22; it does
not reaffirm their previous outcomes or select a replacement. Recommendations below are proposals.

## Original motivations and rationale

The [original worked trace](../Relational%20runtime%20worked%20traces.md#1-two-tasks-in-one-note)
captured two actions in Home repairs:

```text
Call the electrician about the flickering light #task.
Order replacement hinges for the cupboard #task.
```

The same two actions could occur inside one paragraph. Each needed its own queue row, completion
state, and return-to-context location without making the containing note a task. The goal was
capture during ordinary writing, without restructuring prose into task bullets or copying it into
a separate task manager. The example establishes a use case, not evidence of how frequently users
need this finer granularity.

The [recovered rationale](../../archive/recovery/2026-11-17/decision-context.md#d04) records the
following progression:

1. **Atom versus explicit fragment.** Typing a marker is quick; wrapping a span provides exact
   context but adds selection work. Heuristics could supply a useful phrase from the same or adjacent
   line, accepting occasional excess prose. An atom makes selection/deletion boundaries independent
   of that guess: inferred words are not silently included when deleting or copying the marker.
2. **Optional shared label.** The apparent fragment could instead be a task-row label displayed
   inside the inline unit. Explicit naming then needs no persistent span over surrounding prose.
   Editing the label changes the task; editing the sentence changes the note. Clearing the label
   returns to inference. This solves deliberate naming, not exact phrase attachment.
3. **Separate task identity.** Independent task fields permit queue editing and SQL access without
   rewriting an entire document to complete an action. The occurrence identifies where to return.
   Physical storage remained open: the earlier comparison also considered task state inside prose
   and task-bearing fragments.
4. **Ownership and copying.** An attached task was expected to disappear when its last inline owner
   disappeared, avoiding abandoned tasks. Copying the marker preserved the same task, with multiple
   owners. Cutting its final owner temporarily deleted it; pasting restored identity and current
   content. These were deliberate lifetime/clipboard policies, not consequences of atomic editing.
5. **Consistency across occurrences.** A deterministic preferred occurrence supplied an unlabeled
   task's name everywhere. This avoided stored preference state and inconsistent names, at the cost
   of a scoped queue potentially displaying context from elsewhere.
6. **Direct deletion and recovery.** Deleting a task cleared its atoms from other notes. The user
   chose this over visible tombstones. Combined with ownership and offline edits, it led to the
   retained lifecycle and guarded-undo rules discussed later.

Previously dropped task-row drag/copy/cut transfers into prose are not part of the retained original
case. They should not return merely because an inline record is useful.

## Complexity attributable to each choice

These are qualitative costs, not measured implementation estimates. Several facilities could be
shared with ordinary rich-text references, mirrors, sync, and history rather than built twice.

| Choice                             | Necessary work or consequence                                                                                                                                                                                                                                               |
| ---------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Inline structured unit             | Cursor movement, selection, deletion, label editing, split/merge boundaries, accessibility, serialization, rich/plain-text clipboard, and export. Atomic UI behavior does not require a text CRDT.                                                                          |
| Separate row plus occurrence       | Stable target and occurrence identity, exact navigation, coordinated creation, and a queryable relationship to the host. An occurrence index must agree with document content after UI, SQL, import, and sync writes; it need not be a separately writable source of truth. |
| Inferred label                     | Context extraction, adjacent-task disambiguation, and invalidation after prose edits. SQL must distinguish an explicit stored label from derived display text. A view/helper or maintained projection can expose the latter, with its own cost.                             |
| Same task in multiple places       | Deduplication, reference versus copy versus mirror semantics, and a choice of displayed context. Copying only a label-less marker can leave the same task surrounded by different words.                                                                                    |
| Last-owner deletion                | Evaluate surviving claims across devices, distinguish loss of owners from explicit target deletion, and keep enough evidence to reconcile them. It might reuse a general placement-lifetime rule, but that rule is not yet chosen.                                          |
| Direct task deletion removes atoms | Mutate or suppress parts of potentially many documents without damaging surrounding text. Offline winning document revisions can still contain deleted markers. This extends beyond independently applying LWW to each row/document.                                        |
| Cut/restore and guarded undo       | Retain deleted data and ownership evidence; restore identity using current task fields; group effects; decide which host edits remain eligible to undo. Old content snapshots alone are insufficient.                                                                       |

A simpler non-owning reference model would still need broken-target handling, creation consistency,
and discovery of tasks whose last reference disappeared. It trades automatic cleanup for possible
clutter; it does not eliminate lifecycle decisions altogether. Generic app history and dependent SRS
data may need recovery machinery independently of atoms, so removing atoms would not erase all of
the previous runtime's cost.

## The hardest old trace

One device deletes task T and removes marker A from note N. Offline, another device edits N while
retaining A. If the second document revision wins under LWW, the old policy still required T to stay
deleted and A to stay absent. The sketch therefore retained occurrence retirement evidence and
filtered live content; it was no longer pure document LWW.

Restoring T later was not enough to restore known-retired A, while a previously unknown offline
occurrence could become valid again. Host edits could make undo ineligible; if no owner could return,
the task could not restore either. See the [runtime sketch](../Relational%20runtime%20sketches.md).
That complexity follows from the combined cleanup/ownership/restore promises, not from displaying
a small task control inside a sentence. No complete convergence implementation was proven.

## Critical assessment and next comparison

The distinctive benefit is finer-grained structure without interrupting writing. Compare whole-item
tasks with genuine prose containing several commitments; the former can serve the common case
without making the latter impossible. This review does not establish market uniqueness or frequency.

The weakest point is that a bare marker does not actually bind a task to the intended words. A
rewritten sentence can change its inferred meaning; explicit labels fix naming but can drift from
the prose. This may be an acceptable capture tradeoff, but it should be visible rather than hidden
behind apparently precise context extraction. The creation syntax also needs to distinguish giving
the current note a schema from creating a separate embedded record.

Compare three candidates next, using the same paragraph, without choosing one yet:

1. Whole-item tasks with no inline task objects.
2. Inline creation of an ordinary task record, displayed through a lightweight reference; deleting
   the reference does not itself delete the task.
3. Inline creation with lifecycle-bearing occurrences, including last-owner deletion.

For each, capture two tasks, complete one in a SQL-backed queue, rewrite nearby prose, copy the
paragraph, delete one marker, and finally delete the task from the queue. Compare both convenience
and cleanup expectations. If a generic inline record reference already serves other schemas, assess
how much incremental task-specific work remains. Do not prescribe a universal ownership engine.

The proposed order is to judge capture granularity first, then lifetime and clipboard behavior,
then replay the offline trace for the selected promises. No new product decision has been accepted.
