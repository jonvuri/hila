---
title: Outline–Schema Replay history
kind: working-artifact
state: proposed
updated: 2026-12-24
---

# History and evidence

## 2026-11-28 — Soft reset established

The user hypothesized that replaying the exploration from Hila's accessible-SQLite premise, with
Tine and Workflowy as co-equal primary references, could produce a simpler and more coherent design.
Obsidian, Logseq, and Tana follow; other references come afterward. Fluid schema creation/use inside
the outline and eliminating unnecessary special table-appearance rules motivate the experiment.

The working name is **Outline–Schema Replay**. The [charter](README.md) records the hypothesis;
the [ledger](Decision-ledger.md) reexamines all recovered product decisions plus later discussion;
the [trace plan](Traces.md) proposes a dependency order. The user established the reset and reference
hierarchy. The name, initial assessments, and detailed sequence are assistant proposals for carrying
out that request. No product trace has yet been settled in this pass.

The preceding conceptual proposal suggested separating schema, record, placement, and presentation;
creating structure around existing notes; choosing a type away from similar rows; and distinguishing
shared schema edits from local display changes. Possible commands, physical SQL tables, retirement,
and removal of membership-based lifetime were suggestions. The user's enthusiasm authorizes
exploration, not treating each mechanism as an accepted decision.

## Prior-pass evidence

- [Runtime brief](../Relational%20runtime%20exploration.md): previous starting hypothesis and scope.
- [Task/SRS worked traces](../Relational%20runtime%20worked%20traces.md): initial five investigations.
- [Runtime sketches](../Relational%20runtime%20sketches.md): alternatives and two-device restore trace.
- [Outline exploration](../Relational%20outline%20exploration.md): mirrors, identity, placement conflicts.
- [Film-study exploration](../Relational%20film-study%20exploration.md): roles, gestures, matrix boundaries.
- [Concept review](../Relational%20concept%20review.md): older concepts, motivating cases, selected sequence.
- [Tine comparison](../Tine%20comparison.md): dated documentation/source evidence and reference differences.
- [Recovery index](../../archive/recovery/2026-11-17/README.md): captured source archive, reconstructed
  decision log, richer rationale, coverage audit, and fidelity limits.

These documents remain in place to preserve links and evidence. Their new banners route active
work here. Earlier words such as “agreed” describe the prior pass; they do not exempt a choice from
this replay. Canonical architecture and implementation have not changed.

## Exact pre-replay checkpoint

Before editing the active handoff or adding replay banners, an exact Git patch was captured for all
six changed documents: NOW, context README, runtime brief, outline exploration, film-study exploration,
and the added Tine comparison. It preserves the uncommitted prior-pass state against this base:

- Base commit: `89d46a32cef8bc8cf8eeddbf340b38cf2f0155ba` on `docs/full-revamp`.
- [Compressed patch](../../archive/exploration-checkpoints/2026-11-28-pre-replay.patch.gz): 12,833 bytes; uncompressed patch: 50,012 bytes.
- Uncompressed patch SHA-256: `1c3c3b60eb5c32e823584a01fb0ca345bbb24f5e06907e13ff5436ec6538aef7`.

Decompress and apply the patch only to a separate clean checkout at that base to reconstruct the checkpoint. It is
not intended to apply over the current replay documents. This avoids conflating the later reset with
the earlier uncommitted agreements. The patch and replay documents were pushed to `docs/full-revamp` in
`5b4c5f0` on 2026-11-29.

## New decision entries

The user brought T07 forward on 2026-11-29. The [initial review](Inline-task-review.md) was
restored from the conversation after the workspace changed. Its closing questions describe the
starting point for the following decisions.

### OSR-D01 — Explicit inline records

2026-12-24 · T07/T08 · User-supported working direction · Reopens D04–D10 and D13–D14.

In “I watched Arrival with Sarah and promised to send her my notes”, select “Arrival”, “Sarah”,
and “send her my notes” in turn. Choose Film, Person, and Task respectively. Each confirmed phrase
becomes the initial title of a separate record. An atomic reference replaces the phrase in the
sentence. The task can be checked there or in a queue. New records can also be named as you type.
Use `@` to reference an existing record. Both paths produce the same kind of reference.

This combines Tana's inline creation idea with Tine's interactive references and Hila's SQL records.
Explicit naming costs a selection or a title entry, but keeps the task meaningful after surrounding
prose changes. No contextual label heuristic or ongoing span tracking is required. Removing even the
last inline reference leaves the record alive. That removes the need to count inline owners or
restore task lifetime on paste. Discovery of unreferenced records and display after deleting the
target itself remain open. A readable fallback was suggested but has not been selected.

### OSR-D02 — Where the schema dot goes

2026-12-24 · T07/T01 · User-agreed interaction direction · Develops P06 and O06.

The shaped dot identifies a record's schema and doubles as its outline bullet. Typing `#` opens one
visual schema picker. Preview which dot will change before confirmation. At the bullet, apply the
chosen schema to the current record. Inline, create a separate record and insert its reference.

| Starting point                                     | Initial target                                   |
| -------------------------------------------------- | ------------------------------------------------ |
| Empty bullet or caret at the very start of a title | Current bullet                                   |
| Caret after title content, including at the end    | Inline                                           |
| Selected prose                                     | Inline, with the selection as the proposed title |
| Longer note body                                   | Inline                                           |
| Schema action on the outline dot                   | Current bullet                                   |

The user chose inline at the end of a nonempty title. Text between the dot and caret gives a
visible boundary. Starting a bullet and continuing a sentence naturally reveal both modes.
The editor cannot tell whether the writer has finished a title or is about to keep typing.

While the picker is open, Tab and each additional `#` toggle the target. Provide visible controls
for both targets and make every action available by keyboard and mouse. Keep the search text and
preview the new dot location as the user switches. Enter confirms and Escape cancels. The toggle
is relative to the initial position, so `##` at the start goes inline and `##` at the end targets
the bullet. Repeated toggles only change the preview.

A likely consequence is that soft wrapping preserves the logical title position. This interpretation
still needs a check alongside selections, existing inline atoms, literal hashes, and cancellation.
The exact shapes and colors, destructive schema changes, and field migration rules remain open.

### Recording later decisions

Continue with `OSR-D03`. Include the following in each entry.

- Date, trace ID, status, and whether the user accepted it or it remains an assistant proposal.
- Concrete scenario and chosen behavior, with the reason it beats alternatives.
- Prior D/P IDs reaffirmed, revised, or rejected, and any lost capability.
- Remaining implementation/sync/performance questions and the next discriminating trace.

Keep superseded entries as history and link their replacements. Do not renumber recovered decisions
or retroactively rewrite the reference evidence to match the new result.
