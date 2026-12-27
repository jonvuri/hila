---
title: Outline–Schema Replay decision ledger
kind: working-artifact
state: proposed
updated: 2026-12-24
---

# Decision ledger

This is a first-pass reexamination, not a list of new decisions. Every prior product outcome is
**open for replay**. Some look likely to survive; none is binding merely because it was agreed before.
The [trace plan](Traces.md) tracks execution. The original questions below remain for comparison.
See [OSR-D01](History.md#osr-d01--explicit-inline-records) for the revised direction on D04–D10
and D13–D14 and [OSR-D02](History.md#osr-d02--where-the-schema-dot-goes) for the picker gesture.

`D01`–`D62` and `O01`–`O06` refer to the preserved [recovery log](../../archive/recovery/2026-11-17/decision-log.md).
Its [context companion](../../archive/recovery/2026-11-17/decision-context.md) retains scenarios and
rationale. The [prior working documents](History.md#prior-pass-evidence) supply fuller traces and later
agreements. The [Tine comparison](../Tine%20comparison.md) is reference evidence, not a new contract.

## Exploration premise and method

| Prior ID | Prior answer                                       | Reexamination                                                                                                                                                                                       |
| -------- | -------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| D01      | Provisional exploration, no canonical replacement. | Continue that boundary. The new charter supersedes the old active brief without rewriting architecture.                                                                                             |
| D02      | Prefer simple object-level conflict resolution.    | Preserve simplicity as an evaluation preference; replay object granularity and LWW against the new shared content/schema model. Do not inherit reconciliation rules without their motivating cases. |
| D03      | Concrete use cases before mechanisms.              | Use this method again; choose runtime layers after behavior, not as a starting requirement.                                                                                                         |

## Tasks, context, clipboard, and queues

Original seed: attach separate actions to surrounding prose, collect them in a queue, complete one,
and return to its context. Related gestures include copy-then-delete, cut/paste, repeated paste, and
referring to an existing action. Replay in T07–T08.

| Prior ID | Prior answer                                                                     | Reexamination                                                                                                                                                                                                                        |
| -------- | -------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| D04      | Inline task is an owning atom, not a wrapped span.                               | Compare a typed task item, child task, inline atom, and explicit span. Does capture of two tasks within one paragraph justify a distinct inline object? Tine's block task is a reference, not a sufficient substitute by assumption. |
| D05      | Explicit label belongs to the task row.                                          | Shared task content still seems natural; test whether the item's title removes the need for a separate label concept.                                                                                                                |
| D06      | Infer nearby context without changing prose.                                     | Heuristics may become unnecessary for whole-item tasks. If inline tasks remain, replay adjacent tasks and overlapping context; inferred naming must not silently rewrite source prose.                                               |
| D07      | One deterministic preferred occurrence supplies context everywhere.              | Recheck global consistency versus showing the occurrence that matched a query. The problem changes if every task has an ordinary title.                                                                                              |
| D08      | Any surviving owner preserves a task.                                            | Reopen whether attachment implies lifecycle ownership at all. Compare a task's own outline placement, a reference to it, and a mirror; avoid a second ownership system without a distinct need.                                      |
| D09      | Cut/paste restores the same task identity; repeated paste co-owns.               | Compare move, duplicate, and mirror explicitly. Tine's copy/cut behavior differs; clipboard identity should follow the selected object model rather than preserve the old atom rule automatically.                                   |
| D10      | Drop task-row transfers into prose; references are non-owning.                   | Keep the original gap visible, but reintroduce transfer gestures only for a concrete need. A general record reference or mirror may suffice.                                                                                         |
| D11      | Queues are deduplicated SQL views over position or fields.                       | Strong fit with the SQL premise. Replay identity deduplication, positional scope, and context display when one task has several appearances.                                                                                         |
| D12      | Create through identifiable simple matrix projections; use destination defaults. | A schema chooser or explicit creation command may provide a destination without treating a query as a matrix. Test empty, filtered, joined, and sorted results; do not infer hidden field values accidentally.                       |

## Lifetime, history, sync, and undo

Original seeds: delete a task or its matrix; delete a card collection while the review feature is
inactive; retain an import receipt after its imported note is gone. Then race deletion with edits,
restore with missing owners, and sync an occurrence unknown to the deleting device. Replay in T09–T10.

| Prior ID | Prior answer                                                       | Reexamination                                                                                                                                                                        |
| -------- | ------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| D13      | Matrix membership lifetime and optional ownership are separate.    | Central reopening: distinguish schema/type membership, explicit placement, query membership, and actual dependent data. Determine which, if any, should preserve or delete a record. |
| D14      | Task/matrix deletion clears inline atoms as prose edits.           | Depends on retaining task atoms. Compare removal, broken references, and ordinary record deletion; include later host edits and undo costs.                                          |
| D15      | Import receipt references imported note without owning it.         | Likely a useful contrast to dependent review data. Test that source provenance survives deletion without requiring reciprocal ownership.                                             |
| D16      | Separate content edits from explicit deletion/restoration.         | Replay the desired delete-versus-edit result first, then decide whether separate lifecycle objects are still the simplest means. Same-ID restoration remains a candidate.            |
| D17      | Long object history, prunable from the oldest end.                 | Still useful, but define what an object is after schema changes and shared content. Retention must not silently imply a richer recovery contract than can be supported.              |
| D18      | Sequential, revision-guarded undo; skip later-edited hosts.        | Replay concrete user outcomes, including a partly eligible cascade. Reconsider whole-changeset skipping rather than treating the previous compromise as inevitable.                  |
| D19      | Formerly owned rows cannot restore without a valid owner.          | This restriction may disappear if references and placements no longer impose ownership. If dependencies remain, test whether hiding/skipping restoration is still the clearest rule. |
| D20      | Lifecycle evidence can outlive content history.                    | Evaluate only once sync/restore requires it. Record metadata growth and pruning obligations; it is not cost-free merely because content is larger.                                   |
| D21      | Known retired occurrences stay retired after target restore.       | Replay only for relationships whose deletion is independently recorded. Avoid inventing occurrence states if simpler reference semantics meet the need.                              |
| D22      | Unknown offline occurrence can become valid after same-ID restore. | Preserve the arrival-order test. Derive its answer from the new relationship and deletion rules; do not grandfather the known/unknown distinction.                                   |

## SRS and the runtime sketches

Original seeds: use existing content as card prompt/answer, review offline on two devices, reset
learning before another review arrives, and replay years of history. The runtime sketches then
implemented deletion/edit/restoration. Replay in T10–T12.

| Prior ID | Prior answer                                              | Reexamination                                                                                                                                                                                                |
| -------- | --------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| D23      | Concurrent reviews are sequential learning steps.         | Compare review events with overwritten state using the same two-device example. Sequential steps may remain best, but are not implied by the outline/schema hypothesis.                                      |
| D24      | Reset deletes only locally known reviews.                 | Reevaluate as a simple user expectation alongside ordinary deletion. Unknown incoming reviews should have an explicit outcome.                                                                               |
| D25      | Live recomputation first; cache only after measurement.   | Keep the ten-year daily-review fixture and prior 250–500 ms target as comparison evidence. Recheck retrieval plus replay cost; choose a fresh budget deliberately rather than assume constant work per card. |
| D26      | Prefer sketch B: narrow shared feature lifecycle runtime. | Reopen after tasks, references, schema removal, and dependent reviews are replayed. Sketch B earned its advantage under the previous behaviors; it is not a required layer.                                  |

## Notes, outline, mirrors, and structural conflicts

Original seeds: browse identical content in Obsidian-like notes and Workflowy-like outline; mirror a
subtree, edit its children, move a root appearance, and outdent a child through the focused mirror.
Then delete appearances and race incompatible moves. Replay in T04–T06.

| Prior ID | Prior answer                                                                      | Reexamination                                                                                                                                                                                                     |
| -------- | --------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| D27      | Same records in notes, outline, and table.                                        | Strong candidate and central goal. Test title, longer body, children, and properties without copying records between presentations.                                                                               |
| D28      | Placement is not universal ownership; subtree operations are expressible in SQL.  | Recheck deletion after removing special matrix appearances. Preserve the SQL subtree use case and expose any helper required; arbitrary parent deletion and an intentional subtree gesture need not be identical. |
| D29      | Tree rendering has an explicit focused root.                                      | Likely useful. Test virtual roots for search/query results, notes navigation, and paging without assigning them lifetime semantics.                                                                               |
| D30      | Mirrors share content/children but have independent incoming placements.          | Explicitly compare Workflowy's equivalent appearances with Tine's source/embed distinction. Do not let the reference hierarchy silently choose one.                                                               |
| D31      | Delete an appearance; delete shared data only at the final applicable appearance. | Replay nested mirrors and deletion of a subtree containing another appearance of its own root. Decide which relationships count before retaining the old counting rule.                                           |
| D32      | Prohibit cycles; reject a losing move atomically, preserving other gestures.      | Cycle exclusion remains compelling for SQL, but recheck the smallest enforcement and sync strategy for the new placement model. Include the dependent-gesture orphan case.                                        |
| D33      | Latest wall-clock competing move wins provisionally.                              | A simple candidate, not proven causality. Retest deterministic ties and clock skew when implementing; the stable-ID tie-break was an assistant proposal.                                                          |
| D34      | Rejected moves do not retry.                                                      | Likely coherent with explicit outcomes and simple clobbering. Test later deletion of the winning parent before accepting again.                                                                                   |
| D35      | Unplaced means currently unreachable, not ever broken.                            | Preserve the discovery goal; reopen what counts as reachable when a schema or query is no longer an owning collection. Avoid hiding ordinary clutter merely because SQL can find it.                              |
| D36      | Split keeps identity, children, and properties on the lower half.                 | Workflowy supports this; Tine retains the upper identity. Replay mirrored and structured titles, including an expanded child list, before choosing.                                                               |
| D37      | Backspace merges are guarded against hidden data loss.                            | Strong user-safety goal. Recheck exact guards for typed fields, body, children, references, and mirrors; a generic merge may remain deliberately limited.                                                         |

## Mixed film-study content and presentation

The project combines ordinary notes, films with year/rating/watched fields, tasks, and cards.
It is a test fixture, not a requirement to create four kinds of special container. Replay in T01–T03.

| Prior ID | Prior answer                                                               | Reexamination                                                                                                                                                          |
| -------- | -------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| D38      | Use film study as the mixed-schema scenario.                               | Retain the fixture and add creating/evolving a schema in place, plus creating a film far from any existing film.                                                       |
| D39      | Title/body semantic roles are assigned at matrix level; no view overrides. | Shared roles remain useful. Reopen where they are declared if schema, collection, and presentation separate; compare global consistency with actual override needs.    |
| D40      | Card front/back reuse title/body.                                          | Test existing film notes as cards without duplicating content. Reversal can remain a presentation choice, but neither this binding nor one schema per card is assumed. |
| D41      | Body optional; title-only records valid.                                   | Fits fluid capture. Compare a long-notes editor, structured form, and children; avoid forcing a body merely to make the notes pane look complete.                      |
| D42      | Additional fields have a consistent region below.                          | Keep as a layout candidate; check desktop density and outlining flow after schema creation becomes inline.                                                             |
| D43      | Preserve mixed order with visible homogeneous runs.                        | Reevaluate whether schemas need full table boundaries or just intelligible field labels. A presentation must not imply fields or positions that records do not share.  |
| D44      | Common primary row plus labeled secondary fields, bounded previews.        | Useful visual prototype candidate. Test scanning rather than settle layout from prose alone.                                                                           |

## Enter, defaults, conversion, and insertion

Original seeds: Enter at start/middle/end of a typed title, ordinary notes beside films, two different
types adjoining, empty rows with defaults, and an escape after inserting above. Replay in T05.

| Prior ID | Prior answer                                                                  | Reexamination                                                                                                                                                         |
| -------- | ----------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| D45      | New continuation uses the same type, with defaults rather than copied fields. | Recheck how type is chosen when schema is authored in place. Adjacent type inference must coexist with intentional ordinary-note capture and explicit schema choice.  |
| D46      | Uniform title splitting in outline and table.                                 | Prior spreadsheet-style navigation was rejected. Reopen the comparison with Tine's cell editor while preserving the motivation for predictable gestures across views. |
| D47      | Start inserts above but keeps original focus; end inserts/focuses below.      | Workflowy and Tine differ. Replay repeated Enter and manual focus, not just the first keystroke.                                                                      |
| D48      | Empty-row escape depends on full starting state, not gesture history.         | Valuable principle to retest. Define emptiness with defaults, properties, body, children, and schema changes; do not silently discard non-title data.                 |
| D49      | Type escape at either edge of a contiguous run.                               | This may be an unnecessary special case if applying/removing structure is already fluent. Compare the old edge gesture with a visible ordinary-item creation path.    |
| D50      | Conversion stays at the same depth; later Enter may outdent.                  | Replay only after conversion and default-item identity are defined. Ensure a single gesture does not unexpectedly both change structure and position.                 |
| D51      | Upper escape is Enter, Up, Enter.                                             | Preserve this concrete ergonomics test. Avoid converting a nonfocused row at a distance; see whether the fresh model needs an escape at all.                          |
| D52      | Prefer anchored Insert below to ambiguous Insert between.                     | Likely useful. Check whether creation type follows the anchor, an explicit choice, or the current editor; adjacency must not conceal that decision.                   |
| D53      | Title gestures respect body editors and query capabilities.                   | Still essential to explain editability. Distinguish content editing, result order, creation, and structural movement rather than one blanket writable-view flag.      |

## Matrixes, collections, views, and later agreements

Original seeds: an empty saved matrix/query, inline member browsing, Arrival appearing in a topic
and Films, deleting the final matrix appearance, and exiting an empty film to an ordinary note.
This is where the new hypothesis most directly challenges the previous answers. Replay in T01–T04.

| Prior ID | Prior answer                                                                                                                                 | Reexamination                                                                                                                                                                                  |
| -------- | -------------------------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| D54      | A collection/query identity survives zero results.                                                                                           | Keep empty named schemas, saved queries, and ordinary empty outline parents distinguishable. Empty results need not erase the user's saved intent.                                             |
| D55      | A whole matrix can be one outline node.                                                                                                      | A saved query or schema editor may still be placeable. Reopen the requirement for every table/type to have a special owning outline appearance.                                                |
| D56      | Reachable matrix membership discovers its rows.                                                                                              | Discovery can remain useful without lifecycle ownership. Test an all-films query and schema browser without making either an extra mirror automatically.                                       |
| D57      | Unplaced includes unreachable matrixes and saved views.                                                                                      | Determine what is a user record versus a schema definition or presentation setting first. Then decide what discovery surface each needs.                                                       |
| D58      | Deleting a matrix's final appearance can delete all members.                                                                                 | Direct candidate for simplification: removing a presentation should not implicitly drop a schema. Replay explicit schema deletion, record deletion, and a genuine subtree deletion separately. |
| D59      | Confirm actual external references/appearances, otherwise rely on undo.                                                                      | Recheck meaningful external impact after ownership is chosen. Schema-wide edits also affect records and queries without ordinary incoming links.                                               |
| D60      | Full inline member browsing remained available for evaluation.                                                                               | Later accepted as an embedded editor (P01). Reopen the need for that semantic boundary; ordinary children rendered as a table may cover much of the use case.                                  |
| P01      | Later agreement: inline matrix editor has clear boundaries; independent appearances use outline semantics.                                   | Try full inline structured children first, then identify boundaries needed for query ordering or cell editing. Do not erase useful affordances merely to remove a storage distinction.         |
| P02      | Later agreement: empty edge member exits by removing the unused row and creating a note outside the focused matrix appearance.               | A prime complexity test. Does ordinary schema removal/continuation replace this relocation rule? Preserve the user's natural Enter escape goal.                                                |
| P03      | Later agreement: Films membership counts as an appearance; deleting Arrival's final topic appearance preserves it and its children in Films. | Reopen explicitly. A type association or query result need not count as a mirror. Compare delete appearance, delete record, and remove classification without a hidden lifetime rule.          |
| P04      | Ordinary-notes exception remained open; storage-only versus retaining collection was proposed.                                               | Do not inherit a special flag or notes-matrix exemption. First see whether uniform record/placement rules eliminate the tension.                                                               |
| P05      | User endorsed Tine as a strong semantics reference; comparison changed no decisions.                                                         | Now elevated alongside Workflowy by the reset charter. Keep documented/source-tested behavior distinct from guesses and desired Hila behavior.                                                 |
| P06      | Assistant proposed fluid schema authoring, explicit type selection, shared field edits, and schema retirement.                               | Motivation for this replay, not an accepted design. Test global versus local field meaning, type migration, and removal before choosing storage or commands.                                   |

`P01`–`P06` are local coverage labels for post-recovery discussion, not recovered decision IDs. Older
notes/default designations (including a user-reassignable default matrix) are also historical mechanisms,
not exemptions already granted to the fresh model. T02 explicitly tests default-item behavior.

## Unresolved work carried into the replay

| Prior ID | Open work                                                               | Where it belongs now                                                                                                                               |
| -------- | ----------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------- |
| O01      | Saved-view deletion and broken-query behavior.                          | T03: remove a view without deleting its results; rename/drop a referenced field and inspect the saved query. Prior suggestions remain suggestions. |
| O02      | Required fields, defaults, and exact empty-state detection.             | T02/T05: schema evolution and title gestures. SQLite constraints are real; direct SQL does not imply that every field must be nullable.            |
| O03      | Physical graph, sync operations, history pruning.                       | T06/T09/T12, after ordinary behavior. Explicitly account for concurrent schema edits and old-schema writes from another device.                    |
| O04      | Discovery roots, helper visibility, recursive rendering.                | T03/T04/T11: reachability must be understandable; an acyclic outline does not make every arbitrary SQL result acyclic.                             |
| O05      | Query/rendering/SRS performance.                                        | T11: broad/deep trees, mirrors, search, scrolling, films, and review replay. No previous performance claims were measured.                         |
| O06      | Rich-text atom boundaries, merge guards, cross-boundary movement, undo. | T05/T07/T09. Drop obsolete boundary cases only after the associated special object actually disappears from the candidate.                         |

D61–D62 concern evidence fidelity and durable checkpoints, not product behavior. Continue preserving
original evidence, labeling reconstruction, and distinguishing local staged files from a remote backup.
They are tracked in [History](History.md), not counted as product traces to redesign.
