---
name: "estimate-quantum-throughput-bounds"
description: "Estimate upper and lower serial (non-concurrent) throughput and drain-time bounds for queued Quantum processing using per-wake/per-Job hard limits and historical Reader latency statistics."
user-invocable: true
x-xiaoba-capability-handle: "cap_863e97f84a3d436d8487ef43810fd0d4"
x-xiaoba-transition-id: "transition-a987e9c3-bce1-46ef-9b3c-1252c68ffe80"
x-xiaoba-evidence-refs: "/opt/xiaoba-cli/logs/sessions/catscompany/2026-08-05/catscompany_cc_group_grp_1199.jsonl#turn-4:assistant-response, /opt/xiaoba-cli/logs/sessions/catscompany/2026-08-05/catscompany_cc_group_grp_1199.jsonl#episode-episode:4:8338124b:settlement-2026-08-05T03:41:09.592Z"
---

# Estimate Quantum Serial Throughput Bounds

## When to use
Use this capability when the user asks for the expected **upper and lower speed bounds for non-concurrent (serial) processing** of queued Quantum work — for example, a question of the form "如果不并发的话，预计的速度上下限是多少" (if not concurrent, what are the expected speed upper/lower bounds). Do not reuse this pattern while the user is correcting or iterating on the task.

## Estimation approach
1. **Identify the hard limits that bound serial speed** before estimating anything:
   - Per-wake cap: at most 4 Quantum can be advanced per wake.
   - Per-Job cap: at most 1 Quantum per Job per wake.
2. **Use historical per-Reader latency statistics** as the basis for throughput:
   - Success latency: roughly 56–73 seconds (observed).
   - Failure latency: roughly 198–201 seconds (observed).
3. **Compute serial throughput**: with the observed latencies, this works out to roughly 0.6–1.6 Quantum per minute.
4. **Compute the theoretical drain time** for the current queue: with 98 Jobs and about 1066 queued Quantum, the theoretical drain time is about 11–30 hours.
5. **Present both bounds plus a worst case**: if failures remain at the ~3-minute level and the per-wake budget is ~10 minutes, each wake may complete as few as 3 Quantum, pushing total drain time toward 30 hours or more.

## Boundaries
- This is a **model-request-layer estimate only**; it cannot replace post-restart production measurement.
- The conditional low-reasoning improvement (stabilizing the Reader at 15–35 seconds, projecting ~7–16 hours) is **not verified** and should be labeled as conditional.
- Recompute for the **actual current** Job count, queued Quantum count, and latency statistics at execution time rather than hard-coding the episode's numbers.

## Dependencies
None.
