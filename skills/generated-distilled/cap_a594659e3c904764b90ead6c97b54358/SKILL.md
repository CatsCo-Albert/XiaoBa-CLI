---
name: "diagnose-learning-runtime-wakeup-throughput"
description: "Diagnose why a learning runtime's wake-up loop advances only one claim quantum per wake-up by checking the run entry point (runtime-learning.ts) for hardcoded maxClaims/maxClaimsPerJob backpressure, treating the generic claim layer's fair-rotation, bounded-total, per-Job-cap, and serial-await features as already present."
user-invocable: true
x-xiaoba-capability-handle: "cap_a594659e3c904764b90ead6c97b54358"
x-xiaoba-transition-id: "transition-a160f9ab-9caf-49af-87eb-286a390fdcf9"
x-xiaoba-evidence-refs: "/opt/xiaoba-cli/logs/sessions/catscompany/2026-08-03/catscompany_cc_group_grp_1199.jsonl#turn-3:user-intent, /opt/xiaoba-cli/logs/sessions/catscompany/2026-08-03/catscompany_cc_group_grp_1199.jsonl#turn-3:assistant-response, /opt/xiaoba-cli/logs/sessions/catscompany/2026-08-03/catscompany_cc_group_grp_1199.jsonl#episode-episode:3:e9a4ce6a:settlement-2026-08-03T08:30:29.420Z"
---

# Diagnose Learning-Runtime Wake-Up Throughput

## Purpose
Diagnose why a learning runtime's wake-up loop advances only one claim quantum per wake-up. The diagnostic question is whether the run entry point hardcodes claim caps (intentional backpressure), rather than whether the generic claim layer lacks rotation or limit features.

## When to use
Use when the user asks to confirm or investigate a claim that the learning runtime processes only 1 quantum per wake-up, or states that the generic claim layer already supports fair rotation but the run entry point appears to be the bottleneck.

## What the evidence supports
- The generic claim layer is described as already supporting: fair rotation across Jobs, a bounded total claim amount, a per-Job claim cap, and serial execution via `await`.
- The observed bottleneck in the reported implementation sits in the run entry point `runtime-learning.ts`, where `maxClaims` and `maxClaimsPerJob` were both hardcoded to 1; the surrounding comment described this as intentional backpressure. Each wake-up therefore advances at most 1 quantum.

## Steps
1. Locate the run entry point of the learning runtime (reported file: `runtime-learning.ts`).
2. Read `maxClaims` and `maxClaimsPerJob` at that entry point, plus the comment explaining the backpressure intent.
3. Compare those entry-point values against the generic layer's total and per-Job limits.
4. Report whether the hardcoded entry-point caps — not a missing generic-layer feature — explain the 1-quantum-per-wake-up behavior.

## Boundaries
- The hardcoded values were asserted in conversation and echoed by the assistant, but the evidence bundle does not contain the actual `runtime-learning.ts` source. Verify the referenced implementation before concluding or acting.
- This episode documents the diagnosis only; it does not authorize changing the claim caps or the backpressure behavior.
- Keep to this narrow diagnostic task; do not generalize to other files, runtimes, or unrelated performance questions without their own evidence.
- Do not apply while the user is actively correcting or iterating on the task.
