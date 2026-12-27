---
title: Current state
kind: status
state: active
updated: 2026-12-24
---

# Now

Active work on `docs/full-revamp` is the [Outline–Schema Replay](explorations/outline-schema-replay/README.md),
a user-requested soft reset of the relational exploration. Start from note-taking and a personal
database over accessible SQLite; use Tine and Workflowy as co-equal primary workflow/semantics
references, then Obsidian, Logseq, Tana, and others. Test whether fluid schemas inside the outline
reduce special table-appearance rules and total complexity.

## Active trace

The user brought [T07](explorations/outline-schema-replay/Traces.md#t07--tasks-inside-writing)
forward. Read the [inline record and schema picker decisions](explorations/outline-schema-replay/History.md#new-decision-entries).
The [initial review](explorations/outline-schema-replay/Inline-task-review.md) preserves the earlier
ownership and recovery tradeoffs.

At the start of a title, `#` targets the bullet. After title content, even at the end, it defaults
to inline creation. Tab, another `#`, or the visible picker controls switch the target.
Inline references leave the target's lifetime independent of their removal.

## Next action

Trace confirmation and cancellation with selected prose, including switching to the whole bullet.
Decide how to keep prose readable when the referenced record itself is deleted. T01 remains pending.
The replay is exploratory. No implementation or canonical architecture change has been made.
