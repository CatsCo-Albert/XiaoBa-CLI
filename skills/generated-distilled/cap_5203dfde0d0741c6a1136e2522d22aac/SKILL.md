---
name: "reader-job-concurrency-tuning"
description: "Tune a Reader/Job processing pipeline by addressing the real bottleneck (e.g., failed Readers averaging ~3 minutes) via low Reader reasoning, max 3 concurrent Readers across Jobs, 1 quantum per Job, serial commits, and full test/type-check validation before claiming production effect."
user-invocable: true
x-xiaoba-capability-handle: "cap_5203dfde0d0741c6a1136e2522d22aac"
x-xiaoba-transition-id: "transition-2edbc0eb-aa07-4b74-877a-062c9f8af66f"
x-xiaoba-evidence-refs: "/opt/xiaoba-cli/logs/sessions/catscompany/2026-08-04/catscompany_cc_group_grp_1199.jsonl#turn-1:user-intent, /opt/xiaoba-cli/logs/sessions/catscompany/2026-08-04/catscompany_cc_group_grp_1199.jsonl#turn-1:assistant-response, /opt/xiaoba-cli/logs/sessions/catscompany/2026-08-04/catscompany_cc_group_grp_1199.jsonl#episode-episode:1:f32e5da6:settlement-2026-08-04T14:26:57.945Z"
---

# Reader/Job Pipeline Concurrency Tuning

## When to Use
Use when a user asks to continue or deeply optimize a job/reader processing pipeline whose throughput is limited, and a completed tuning pass has identified the failed-Reader path as the real bottleneck. Evidenced from one completed optimization pass on a Reader/Job pipeline (2026-08-04).

## Guidance
1. **Find the real bottleneck before tuning.** In the evidenced pass, the true bottleneck was the failed Reader path averaging about 3 minutes, not the success path. Tune against runtime failure data, not assumptions.
2. **Tune the Reader execution profile:**
   - Set Reader work to low reasoning to reduce per-reader cost.
   - Cap concurrent Readers across Jobs at 3.
   - Keep the same Job limited to 1 quantum (no parallel quanta within a job).
   - Keep commits serial.
3. **Validate before declaring done.** Run the full test suite and type checks. The episode reports all 158 tests and type checks passing; this rests on the assistant's report in the episode, with no test log artifact in the evidence to corroborate it.
4. **Do not claim production effectiveness until restart.** In the evidenced pass, changes were complete and validated but not yet live because the production process had not been restarted. A completed code change is not a live change.

## Boundaries
- Applies only to tuning reasoning level and concurrency limits of a Reader/Job pipeline as evidenced; do not generalize to other subsystems, job types, or optimization categories.
- Single-turn evidence: verify current system state and authorization before applying to another pipeline.
- Production activation requires an explicit restart; do not assert external effect that the evidence does not support.
