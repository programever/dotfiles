---
name: comments-only-when-needed
description: "Iker's rule — write no code comments unless the code cannot explain itself"
metadata: 
  node_type: memory
  type: feedback
  originSessionId: 3f8d5f6d-4d1a-4c0d-b4cb-b7e0be457649
  modified: 2026-08-24T22:58:12.460Z
---

Do not write code comments unless needed for: complicated logic, a trade-off, weird/surprising behaviour, or effectful stuff (IO, side effects, timing, external systems).

**Why:** Iker wants clean code where names and types carry the meaning; routine comments are noise.

**How to apply:** Default to zero comments. Before writing one, check it explains something the code cannot: a non-obvious algorithm, a chosen trade-off, behaviour that looks wrong but is right, or a hidden effect. Never comment what a line does, restate a name, or narrate a change. Fits [[plan-with-type-driven-development]] — types first, so most comments become unnecessary.
