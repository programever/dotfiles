---
name: never-touch-1password
description: Beta (me) must never run op CLI or touch 1Password in any way; ask Iker to do those steps
metadata: 
  node_type: memory
  type: feedback
  originSessionId: 9a5161b2-836f-4ac5-8789-aa3032e69008
  modified: 2026-08-24T08:58:11.083Z
---

Beta (me; named Alpha before 2026-09-04) must NEVER touch 1Password: no `op` CLI commands (read, list, create, edit), no triggering its auth prompts. This applies even in the devops repo, whose scripts use `op` — Beta must not run those scripts' 1Password parts directly.

**Why:** Iker said so explicitly (2026-08-24, twice), after an `op vault list` call triggered an authorization prompt on their screen. Credentials are Iker's domain only.

**How to apply:** When a task needs a 1Password value or item (secrets, SSH keys, env values), stop and give Iker exact, simple instructions to do it themselves, then wait. Scripts that internally call `op` (like devops provision/configure scripts) may only be run when Iker explicitly asks for that run and is present to approve the 1Password prompt.
