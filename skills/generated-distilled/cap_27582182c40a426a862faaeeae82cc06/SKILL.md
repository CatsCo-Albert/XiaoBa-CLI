---
name: "verify-attempt-running-status"
description: "Verify which attempts are actually running by reading attempt-level start status (runtime_started) from the Loop ledger instead of session-level running markers, and report per-item progress accurately."
user-invocable: true
x-xiaoba-capability-handle: "cap_27582182c40a426a862faaeeae82cc06"
x-xiaoba-transition-id: "transition-210f78de-33a4-424f-a780-669967ddbfe2"
x-xiaoba-evidence-refs: "/opt/xiaoba-cli/logs/sessions/catscompany/2026-08-07/catscompany_cc_group_grp_1372.jsonl#turn-3:assistant-response, /opt/xiaoba-cli/logs/sessions/catscompany/2026-08-07/catscompany_cc_group_grp_1372.jsonl#episode-episode:3:97a95f9a:settlement-2026-08-07T05:22:56.713Z"
---

# Verify Attempt Running Status from the Loop Ledger

## When to use
Use when a user asks whether an attempt or loop is actually running (for example, "seems like only one is running?"), or questions a run-status report, and a Loop ledger or equivalent attempt-status record is available.

## What to do
1. Consult the Loop ledger's attempt-level status rather than session-level running markers.
2. Treat "session marked running" as distinct from "Attempt runtime_started". An attempt is actually running only when the ledger shows `runtime_started`.
3. Check each item individually and report its exact state: still `assigned`, started, or stuck at a specific stage.
4. If an earlier answer conflated session markers with attempt start status, acknowledge the correction and restate each item's status strictly from the ledger.
5. When an item has no `runtime_started` and shows no progress, report where it is stuck (for example, at a grep step) and continue investigating the actual startup blockage rather than assuming it started.

## Boundaries
- Applies only to read-only status verification over the provided ledger/session records; it grants no access, credentials, or ability to change run state.
- Do not reuse this pattern while the user is actively correcting or iterating on the same task; apply it to fresh status questions.
- Evidence covers only distinguishing session running markers from `runtime_started` and per-item stage reporting; do not generalize to other monitoring semantics or external systems.
