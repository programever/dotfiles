---
name: no-effectful-default-params
description: Iker rejects optional/default params that alter production behaviour; use an env-driven const instead
metadata: 
  node_type: memory
  type: feedback
  originSessionId: f9ca1103-fd81-49f1-af88-b96af186497b
  modified: 2026-08-27T10:18:29.834Z
---

Do not expose a tunable like `sendIntervalMs: number = SEND_INTERVAL_MS` as a
function parameter just so tests can pass a different value. Make it a module
constant that reads the environment: `const SEND_INTERVAL_MS = ENV.NODE_ENV === "test" ? 0 : 800`.

**Why:** Iker called the default parameter "effectful" — any caller can pass a
value and silently change production behaviour (a rate limit, a timeout), and
nothing at the call site says that is wrong. An env-driven constant has exactly
one value per environment and no caller can override it.

**How to apply:** When something needs to differ under test, branch on
`ENV.NODE_ENV`/`ENV.APP_ENV` inside the module. Keep parameters for real inputs
only. Separately, Iker does like optional parameters when they make a helper
genuinely reusable (e.g. `toNextYearly(..., notBeforeYear?)`) — the objection is
to parameters that exist only to let tests change behaviour.

Related: [[plan-with-type-driven-development]], [[comments-only-when-needed]]
