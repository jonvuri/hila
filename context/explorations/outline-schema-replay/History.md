---
title: Outline–Schema Replay history
kind: working-artifact
state: proposed
updated: 2026-11-28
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
the earlier uncommitted agreements. The patch is a local artifact until committed and independently
backed up; staging alone does not make it durable outside this environment.

## New decision entries

None yet. Append `OSR-D01`, `OSR-D02`, and so on as traces are discussed. Each entry should contain:

- Date, trace ID, status, and whether the user accepted it or it remains an assistant proposal.
- Concrete scenario and chosen behavior, with the reason it beats alternatives.
- Prior D/P IDs reaffirmed, revised, or rejected, and any lost capability.
- Remaining implementation/sync/performance questions and the next discriminating trace.

Keep superseded entries as history and link their replacements. Do not renumber recovered decisions
or retroactively rewrite the reference evidence to match the new result.
