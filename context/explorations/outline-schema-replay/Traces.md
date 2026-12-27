---
title: Outline–Schema Replay trace plan
kind: working-artifact
state: proposed
updated: 2026-12-24
---

# Trace plan

T07 is active. The user brought it forward ahead of T01. The numbering preserves the proposed order. [The ledger](Decision-ledger.md) retains original chronological coverage. Close each trace
with a small behavior statement, unresolved edges, and comparison to the old answer.

## T01 — Add structure where the user is already writing

Start with ordinary content:

```text
Film study
  Arrival
  Stalker
Cinematography
  Notes about long takes
```

1. Give Arrival a year and rating while staying in the outline. Then use the same fields for Stalker.
2. Describe what, if anything, the user must do to name/reuse a Film schema. Compare explicit schema
   creation with promoting fields already entered; do not assume tagging or SQL table migration.
3. Render the film children as a table, then as notes. Identify which action changed data or schema
   and which changed presentation only.
4. Create a new film under Cinematography, with no adjacent film to copy a type from. Compare an
   insertion chooser with adding structure to an already written ordinary item.
5. Query all films through SQLite. Explain where shared content, fields, and outline placement can
   be read and edited. A physical implementation is optional; a credible SQL path is required.

The first answer to settle is **what makes a record structured, independently of where it appears**.
Compare the old matrix/member model with the fresh candidate. Do not start by designing an entire
schema editor. Extend only after this small path is coherent.

## T02 — Evolve and remove structure

Using the same films, add director, rename rating to score, and change a field's type. Distinguish
display names from SQL names and field identity where needed. Edit another film elsewhere and inspect
the scope of each change. Test a value that cannot convert and a second device still using the old
schema; defer implementation, but do not assume ordinary object LWW resolves DDL automatically.

Compare clearing one value, hiding a column, removing a shared field, removing Film structure from
one record, retiring a schema from creation choices, and deleting a schema. Which actions preserve
title, body, identity, relationships, and field values? Retirement is an option, not a prerequisite.
Try a record that naturally wants two structures, such as a film note also used as a review card.

Finally start with a blank workspace. Choose a default item shape, create notes, change the default,
and inspect existing notes. Resolve whether this changes only future capture or existing data.
Do not assume a privileged notes table or a lifetime exception is necessary.

## T03 — Present, query, discover, and create

Mix a film, ordinary note, task, and card under Film study. Compare outline, notes, and table
presentations, including title-only items and long bodies. Prototype the common-primary-row plus
secondary-fields layout only once the field semantics are clear.

Save an all-films query, filter it to watched films, sort by rating, then make the result empty.
Try editing, creating, reordering, and removing a result. Decide each capability independently;
query result order is not automatically outline order. Create from a joined result as a harder case.

Remove the saved presentation; later rename a field used in its SQL. Determine what survives and
how errors remain discoverable. Test whether a schema browser or saved query helps find records
without being an owning appearance. Include unreachable notes and empty saved views.

## T04 — Mirrors, deletion, and discovery

Place Arrival under Film study and also under Cinematography. Compare equivalent mirrors with
Tine-style source/embed behavior. Edit shared content and children, move one appearance, and outdent
a child through the focused appearance. Then remove one appearance and the final appearance.

Repeat with Arrival still matching an all-films query. Does that query change lifetime? Delete an
outline subtree containing mirror appearances, including the case where an inner appearance points
to its own ancestor. Compare a deliberate subtree operation with raw SQL deleting only a parent.
Specify the outcome for otherwise unreachable records and meaningful external deletion impact.

## T05 — Title editing and fluent creation

For ordinary and structured items, press Enter at the start, middle, and end; then repeat it. Include
manual focus, expanded children, body content, fields, and a mirrored item. Compare lower-half and
upper-half identity retention, and outline versus table cell behavior.

Insert above and below a film run, between films and notes, and between two different types. Try an
empty first, last, and interior film, including nonempty defaults. Replay Enter, Up, Enter and the
former empty-member exit outside a matrix. Test whether fluid structure editing eliminates either
special rule without making ordinary-note capture cumbersome. Backspace into the upper item with
hidden data and mirrors present. Name every condition that blocks a destructive merge.

## T06 — Concurrent placement changes

Start A and B as siblings. Move A under B on one device and B under A on another. Then replay the
harder case: on one device move A out of P and delete P; on the other make a competing move that
causes the first move to be rejected. Rejecting a move need not undo another accepted gesture, so A
may have no surviving placement. Compare clobbering with dependency tracking explicitly.

Revisit cycle prohibition, whole-move rejection, wall-clock preference, ties, no automatic retry,
and current-reachability discovery. A useful SQL subtree API must terminate predictably.

## T07 — Tasks inside writing

The [initial review](Inline-task-review.md) separates capture from ownership. The
[record direction](History.md#osr-d01--explicit-inline-records) and
[picker decision](History.md#osr-d02--where-the-schema-dot-goes) guide the current trace.

Try `#film` at an empty bullet, then `#film` after “I watched ”. The first changes the bullet's
schema. The second starts an inline Film. After “Arrival”, use `##film` to type the whole bullet
as a Film. Try Tab instead of the second hash, switch back, and cancel. Check the same paths with
the mouse. Then select “send her my notes” and try switching to the whole bullet before confirming.
What happens to the selection, the surrounding words, and the caret on each path?

The original comparison follows for reference.

Write “Call the electrician about the kitchen lights; order replacement hinges for the cupboard.”
Capture two independent tasks, collect them in a queue, complete one, and navigate back. Compare
typed bullets, child records, atoms, and fragments without assuming a particular sigil.

If tasks remain inline, test nearby/overlapping contextual phrases, an explicit label, multiple
occurrences, and a query matching a different occurrence from the preferred label source. Compare
the convenience of capture against the persistent concepts and rich-text operations it requires.

## T08 — Task identity, clipboard, and queues

Copy a task occurrence then delete the original; cut and paste it; paste repeatedly; abandon a cut;
refer to an existing task. Compare duplication, movement, and mirroring. Reopen row-to-prose transfer
only if these ordinary cases reveal a genuine gap.

Query tasks in a subtree, by project field, and by nested combinations of both. Deduplicate identity
where appropriate. Create from an empty filtered queue and inspect type, placement, and field values.
Do not silently derive creation defaults from arbitrary predicates.

## T09 — Dependencies, deletion, and recovery

Delete a card collection while the review feature is inactive; some reviews are displayed elsewhere.
Contrast an import receipt whose imported note is deleted. Which relationships genuinely require
cascade behavior, and which are references or query results?

Race deletion with content edits, restore the same identity, then add an offline occurrence unknown
to the deleting device. Repeat with a known occurrence removed during deletion. Edit a host after
its inline atom was cleared, try undo, remove all possible owners, and prune old history. Define
observable outcomes before choosing lifecycle objects, history records, or undo eligibility rules.

## T10 — Cards and learning

Turn existing content into a card; decide how prompt/answer and optional reversal relate to common
fields. Review on two offline devices, sync, then reset on one device before a new review arrives.
Compare sequential events with clobbered state. Apply the dependency and recovery decisions from T09.

Specify deterministic scheduling inputs and count the rows needed to compute them. Retain the
ten-year daily-review fixture as a useful stress test; decide whether replay or local caching gives
the simplest acceptable result after measurement.

## T11 — SQL and performance feasibility

Express ordinary creation, field evolution, child/ancestor retrieval, subtree operations, positional
task queries, mixed-schema views, and review replay in SQL or explicitly named helpers. Identify
where raw SQL can violate product invariants and what recovery means. Test that an acyclic outline
does not conceal cycles introduced by arbitrary result relations.

Use broad, deep, and heavily mirrored outlines, large film lists, search, focus changes, and scrolling.
Bound retrieval, rendering, and computation separately. Record benchmarks as measurements, not
claims inferred from small examples. No benchmark has been performed for this replay.

## T12 — Choose the minimum runtime

Revisit sketch A (ordinary feature operations over shared storage/change tracking) and sketch B
(a narrow shared feature lifecycle runtime). Implementing either sketch is not yet authorized by
this plan. Compare them on the newly chosen traces, including schema evolution and feature-inactive
deletion. Select shared machinery only where it removes demonstrated duplication or inconsistency.
