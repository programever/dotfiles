---
name: never-commit-until-asked
description: Never git commit for Iker until he explicitly says commit — even when validator gates or tools need a commit range
metadata: 
  node_type: memory
  type: feedback
  originSessionId: 33faefc8-1cda-45f2-a2f6-98098c761f63
  modified: 2026-08-25T05:57:37.651Z
---

Never `git commit` until Iker explicitly asks, in any repo.

**Why:** In papa (2026-08) I committed so I could run the ts-bedrock
validator gates (they take a commit range). Iker was reviewing the working
tree and had to tell me twice: he reset my commit once, then said "please
do not commit the code because I want to review it". Iker reviews code as
an uncommitted working tree, not as commits.

**How to apply:**
- Finish code, run tsc/lint/tests, then STOP and report. Leave everything
  uncommitted for review.
- If a tool needs commits (validator gates), say so and wait for "commit"
  or "run the gates".
- Related: [[plan-with-type-driven-development]], commit author rules are
  in Workspace CLAUDE.md (name Beta, was Alpha until 2026-09-04; no Co-Authored-By, papa email
  iker@chanceupon.co).
