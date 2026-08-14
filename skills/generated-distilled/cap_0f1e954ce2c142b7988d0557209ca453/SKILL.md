---
name: "isolate-stale-group-failure"
description: "Isolate a stale group record's failure as a single topic failure so it no longer blocks healthy P2P, watchdog, or tick processing; implement the fix through Kernel state mechanisms and avoid direct SQLite writes to preserve the Kernel fact chain."
user-invocable: true
x-xiaoba-capability-handle: "cap_0f1e954ce2c142b7988d0557209ca453"
x-xiaoba-transition-id: "transition-676d211c-8272-440c-98ab-b24bc37bc56d"
x-xiaoba-evidence-refs: "/opt/xiaoba-cli/logs/sessions/catscompany/2026-08-09/catscompany_cc_group_grp_1401.jsonl#turn-3:user-intent, /opt/xiaoba-cli/logs/sessions/catscompany/2026-08-09/catscompany_cc_group_grp_1401.jsonl#turn-3:assistant-response, /opt/xiaoba-cli/logs/sessions/catscompany/2026-08-09/catscompany_cc_group_grp_1401.jsonl#episode-episode:4:cb6cca9c:settlement-2026-08-09T17:06:09.531Z"
---

# Isolate Stale Group Topic Failure

## When to use
Use when the user asks to fix a stale group record (e.g., grp_1358) whose failure is interfering with healthy components, and the intended outcome is that the stale group is recorded as a single topic failure rather than blocking healthy P2P, watchdog, or tick processing.

## Guidance
- Treat the stale group as a single topic failure: scope the failure to that group record instead of letting it block healthy P2P, watchdog, or tick components.
- Implement the fix through the Kernel's own state mechanisms; do not directly modify the SQLite store, to preserve the Kernel fact chain.
- Before reporting completion, confirm the fix is effective over consecutive runs (e.g., timers restored, healthy components unaffected).
- Report only results you can corroborate from logs or run output; do not assert specific test pass counts (such as 72/72) or timer restores without matching test/run evidence.

## Boundaries
- This skill covers only the narrow pattern evidenced: isolating a stale group record's failure so it does not block healthy components, while preserving the Kernel fact chain.
- Do not reuse while the user is still correcting or iterating on the same task.
- Do not generalize to arbitrary SQLite edits, unrelated components, or other systems without matching evidence.
- Do not carry over access, credentials, or permissions from the original session; require current authorization for any external or stateful work.
