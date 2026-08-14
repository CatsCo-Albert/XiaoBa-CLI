---
name: "diagnose-session-timeout"
description: "Diagnose why a session or conversation keeps timing out by locating the hang phase, verifying local service responsiveness, and inspecting logs for blocking or ownership contention before stating the root-cause boundary."
user-invocable: true
x-xiaoba-capability-handle: "cap_97768c48e61c48fb89a5ef9bb0d7f228"
x-xiaoba-transition-id: "transition-63f1f063-db28-4525-9b5f-6c658ec09227"
x-xiaoba-evidence-refs: "/opt/xiaoba-cli/logs/sessions/catscompany/2026-08-11/catscompany_cc_group_grp_1462.jsonl#turn-2:assistant-response, /opt/xiaoba-cli/logs/sessions/catscompany/2026-08-11/catscompany_cc_group_grp_1462.jsonl#episode-episode:2:9c8e5044:settlement-2026-08-11T03:23:02.789Z"
---

# Diagnose Session Timeout

## When to Use
Use this when a user asks why another session or conversation keeps timing out and tells you to check it yourself. Apply it to a bounded diagnosis of a session timeout, not to arbitrary service debugging, permission changes, or external systems.

## Approach
1. **Locate the hang phase first.** Determine whether the timeout occurred during the model-call stage rather than a local process hang. A session that blocks in the model call for minutes (here, roughly 4 minutes) before failing points to upstream model service instability, not a dead local process.
2. **Verify local service health at execution time.** Check that the local port and service respond normally before attributing the failure to local infrastructure, and report local responsiveness as part of the root-cause boundary.
3. **Inspect logs for blocking or contention.** Look for entries such as a Runtime write permission held by a specific PID, which can amplify latency even when the local service itself is responsive.
4. **State the root-cause boundary, not a fix.** Report the primary cause (e.g., upstream model instability) and contributing factors (e.g., ownership contention). Do not claim to resolve open details such as why a PID holds the write permission unless current evidence supports it.

## Boundaries
- Only applies to diagnosing why a session times out; do not generalize to arbitrary services, external systems, or permission changes.
- Verify current local state at execution time; do not inherit access, permissions, or the specific PID detail from this episode as reusable facts.
- Treat the PID contention as an observed contributing factor, not a resolved fix.
