---
name: "report-process-status"
description: "Report the current health and status of a running process or service: PID, uptime, port listening, HTTP status/timing, CPU, memory, heartbeat recency, and pending wakeups, gathered from live state at execution time."
user-invocable: true
x-xiaoba-capability-handle: "cap_69214ed56b6b40f3bebc815dcc48a6d2"
x-xiaoba-transition-id: "transition-d172b769-4eed-438a-896b-27f6bdeff9d9"
x-xiaoba-evidence-refs: "/opt/xiaoba-cli/logs/sessions/catscompany/2026-08-03/catscompany_cc_group_grp_1199.jsonl#turn-2:user-intent, /opt/xiaoba-cli/logs/sessions/catscompany/2026-08-03/catscompany_cc_group_grp_1199.jsonl#turn-2:assistant-response, /opt/xiaoba-cli/logs/sessions/catscompany/2026-08-03/catscompany_cc_group_grp_1199.jsonl#episode-episode:2:2086c326:settlement-2026-08-03T09:31:46.908Z"
---

# Report Running Process Status

## When to use
Use when the user asks how the currently running process or service is doing — for example "现在进程如何" ("how is the process now"). This is a status-reporting capability only; it does not cover starting, stopping, modifying, deploying, or debugging the process.

## What to do
Gather the process status from live state at execution time; never reuse numbers from a previous check.

1. Identify the target process and record its main PID and uptime.
2. Check whether the expected service port is listening, and if an HTTP endpoint is available, record the status code and response time.
3. Collect resource usage: CPU percentage and memory footprint.
4. Check heartbeat recency and whether any wakeups or pending tasks are outstanding.
5. Reply concisely with a health verdict (normal/abnormal), then PID, uptime, port listening status, HTTP status and timing, CPU, memory, heartbeat time, and pending-wakeup state.

## Boundaries
- Report only what is actually observed at execution time; do not copy episode-specific values (a particular PID, memory figure, port, or heartbeat timestamp) as if they were current defaults.
- Requires the runtime to currently expose process, port/HTTP, and resource inspection; do not assume or grant such access beyond what is present. If the required inspection is unavailable, state that the status could not be verified rather than fabricating one.
- Do not reveal internal log file paths or other environment details in the response.
- Do not apply this pattern while the user is correcting or iterating on the wording of a status check.
- The evidence supports a single completed status inquiry; keep the skill narrow and do not extend it to arbitrary monitoring, alerting, or process-control tasks.
