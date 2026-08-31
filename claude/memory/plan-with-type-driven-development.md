---
name: plan-with-type-driven-development
description: "When Iker asks for a plan, always write it Type-Driven: define the types that represent all cases first, then flows as functions over those types"
metadata: 
  node_type: memory
  type: feedback
  originSessionId: 33faefc8-1cda-45f2-a2f6-98098c761f63
  modified: 2026-08-24T22:16:43.453Z
---

When Iker asks for a plan, write it **Type-Driven Development** style.

**Why:** Iker's repos (papa, ts-bedrock) are TypeFirst. A plan in prose hides
cases; a plan whose cases are tagged unions (`_t`) is checkable and matches
how the code will be written. Iker explicitly asked for this (2026-08, papa
payment-recovery plan) after prose versions kept missing edge cases.

**How to apply:**
- Start the plan with a "Types" section: tagged unions for every case/state,
  `Maybe`/`Either`/`Result`, opaque types, proof-carrying types instead of
  booleans (e.g. a `DbsBranch` with non-null fields instead of `isReady`).
- Then describe each flow as pure functions over those types
  (`classify`, `decide`, `fold`), with exhaustive switch decision tables.
- IO is glue between two pure types; pure functions get DB-free unit tests.
- Also remember: [use-simple-english](use-simple-english.md), and Iker
  dislikes magic time constants — prefer deterministic rules anchored on
  stored data (a DB unique constraint, the job table's own history) over
  "X minutes safety margin".
