---
name: singpass-userinfo-uses-a256gcm
description: "papa Singpass userinfo JWE really uses A256GCM, not the A256CBC-HS512 the public docs show"
metadata: 
  node_type: memory
  type: project
  originSessionId: e870df1f-0fd4-4b6a-9091-9e40f45f83b9
  modified: 2026-08-30T07:44:05.797Z
---

In `papa`, `Api/src/Service/Singpass/UserInfo.ts` decrypts the userinfo
response with `A256GCM`. This is CORRECT — Iker verified it against real
Singpass staging (`stg-id.singpass.gov.sg`) around 2026-08-30.

The public Singpass doc page "5. Requesting for Userinfo" shows a sample JWE
header with `enc: A256CBC-HS512`. **That sample is wrong for userinfo.** The
ID token really is `A256CBC-HS512` (see `TokenRequest.ts`), so the two
endpoints genuinely differ and the mismatch looks like a bug when you read
only the docs.

**Why:** I flagged this as a release blocker twice in one review session,
purely from the doc sample. Reality beat the doc.

**How to apply:** Do not raise the `A256GCM` vs `A256CBC-HS512` difference in
`UserInfo.ts` as a finding again. If a future change makes the two endpoints
use one shared hardcoded value, THAT is the bug. Related:
[[ts-bedrock-validator-kit]].
