---
name: "diagnose-infinite-retry-loop"
description: "Explain or diagnose the root cause of an infinite retry loop in a model-serving/pipeline context, including the confirmed retry state-machine error chain and which parts (e.g., model empty-output cause) remain unconfirmed."
user-invocable: true
x-xiaoba-capability-handle: "cap_ca0991b8880645e69f9f05d1f15cbae9"
x-xiaoba-transition-id: "transition-236d36d5-5319-4c75-a4a2-cf6ccb15f991"
x-xiaoba-evidence-refs: "/opt/xiaoba-cli/logs/sessions/catscompany/2026-08-04/catscompany_cc_group_grp_1199.jsonl#turn-5:assistant-response, /opt/xiaoba-cli/logs/sessions/catscompany/2026-08-04/catscompany_cc_group_grp_1199.jsonl#episode-episode:6:b9257268:settlement-2026-08-04T06:55:44.007Z"
---

# Diagnose Infinite Retry Loop

## When to use
Use when a user asks to explain or diagnose what the previous problem was, and the symptom is a request or job that retries forever without progress (an infinite retry loop) in a model-serving / pipeline context. The observed trigger phrasing was the user asking "what was the problem before" about such a loop.

## Confirmed finding (from the completed turn)
The confirmed part is the infinite-retry state-machine error. The described error chain:

1. The model Reader repeatedly returned empty content or non-JSON.
2. AIService treated an empty body that still carried `max_tokens`/`length` fields as a "usable response", so it did not fail promptly.
3. The Reader converted these responses into `schema-validation-error`.
4. The scheduler classified all `branch_failure` and schema errors as infinitely recoverable operational failures and set infinite attempts.
5. The same bad request was replayed unchanged — no input change and no termination condition — which manifested as endless retry.

## Diagnostic guidance
- Check whether the retried request is replayed byte-for-byte unchanged: if retries never alter the input and there is no termination condition, the loop cannot make progress regardless of attempt count.
- Verify failure classification: treating `schema-validation-error` and `branch_failure` as infinitely recoverable operational failures with infinite attempts removes any natural stop condition.
- Check response validation: an empty body that still contains `max_tokens`/`length` may be accepted as "usable", bypassing an early failure that would have broken the loop.
- Separate confirmed from unconfirmed: do not claim the root cause of the model's empty or non-JSON output as established. In this evidence that cause remains unresolved and requires real Provider response `stopReason` and `usage` data to finalize.

## Boundaries
- This skill covers explaining/diagnosing the retry-loop state machine only; it does not establish why the model produced empty output.
- The error chain is a reconstruction from the assistant's response in the session log, not from direct scheduler logs or configuration; when available, verify against actual logs before treating it as fact.
- Keep the analysis scoped to the infinite-retry-loop diagnostic evidenced here; do not generalize to arbitrary debugging or other system failures.
