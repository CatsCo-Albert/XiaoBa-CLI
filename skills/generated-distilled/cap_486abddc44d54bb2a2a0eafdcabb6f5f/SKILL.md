---
name: "diagnose-agent-web-push-missed-send"
description: "Diagnose production Agent Web Push missed-send (漏发) reports for turn-based agent chat (subscription succeeds, delivery fails only in specific turn_id/task-status orderings) and design a minimal fail-open fix: turn_id deliverOnce dedup, out-of-order and bounded-timeout fallbacks, and regression scenarios. Bounded to diagnosis and fix design; does not inherit repository access or assert unverified commit/push/deployment outcomes."
user-invocable: true
x-xiaoba-capability-handle: "cap_486abddc44d54bb2a2a0eafdcabb6f5f"
x-xiaoba-transition-id: "transition-bedfc273-094e-4947-920a-fac3471e2da5"
x-xiaoba-evidence-refs: "/opt/xiaoba-cli/logs/sessions/catscompany/2026-08-05/catscompany_cc_group_grp_1304.jsonl#turn-1:user-intent, /opt/xiaoba-cli/logs/sessions/catscompany/2026-08-05/catscompany_cc_group_grp_1304.jsonl#turn-1:validation:check_subagent, /opt/xiaoba-cli/logs/sessions/catscompany/2026-08-05/catscompany_cc_group_grp_1304.jsonl#turn-1:assistant-response, /opt/xiaoba-cli/logs/sessions/catscompany/2026-08-05/catscompany_cc_group_grp_1304.jsonl#episode-episode:1:4ed696cb:settlement-2026-08-05T06:34:10.620Z"
---

# Diagnose Agent Web Push Missed-Send (漏发) and Design a Minimal Fail-Open Fix

## Scope and trigger

Apply when a user reports a production Agent Web Push missed-send (漏发) problem for a turn-based agent chat product, characterized by:

- Subscription itself succeeds: `POST` to the push subscription endpoint returns `201` with `{"subscribed": true}` and the subscription is persisted; permissions, Service Worker, and VAPID public key are normal.
- Delivery fails only in specific orderings, e.g.: (a) an agent message carries a `turn_id` but no task-status event is published; (b) the terminal task-status arrives before the final visible message. In the source episode, both scenarios failed 10/10 consecutive runs while normal-message and normal-order positive tests passed 5/5.

Do not apply when the user is still correcting or iterating on the same task, or when the report is about subscription/registration failure or generic push infrastructure.

## Input requirements

Before diagnosing or designing a fix, require:

- The subscription evidence (status code, response body, persisted state) and environment checks (permissions, Service Worker, VAPID).
- Exact failing scenarios with run counts, plus at least one positive ordering scenario.
- The candidate drop paths in the delivery handler(s), ideally line-referenced.

## Root-cause pattern to check

In the evidenced instance, the drop happened because, when no active turn was found, the handler pushed only messages without a `turn_id` and returned early for messages with a `turn_id`, permanently losing them. Related assumptions to audit:

- Publishing task-status from Bot/Service Account messages is assumed reliable — that assumption does not hold.
- Expired turn candidates are deleted without a fallback push.
- A prior fix may cover device/current-session suppression but not this delivery link — attribute origin precisely (in the episode: the PWA PR #119 commit, not the PR under review).

## Fix design rules (minimal fail-open)

- Active turn is only a performance optimization, not a precondition for push correctness.
- When no active turn matches, use the `turn_id` for `deliverOnce` deduplication and fail-open push — never silently return.
- If the terminal arrives before the message, keep the candidate so the later message is still delivered (out-of-order fallback).
- If the terminal never arrives, add a bounded timeout fallback so the message is not swallowed indefinitely.
- Add regression scenarios for: (1) message with `turn_id` but no task-status; (2) terminal before message; (3) terminal never arriving — before full review.

Optional design consideration (reviewer proposal, not a verified implementation): a persistent per-`turn_id` state machine with fields `turn_id, candidate_payload, candidate_seen_at, terminal_seen_at, hard_deadline, delivery_state, outbox_id, delivered_at, lease_until, version` and transitions `EMPTY / WAIT_TERMINAL / WAIT_MESSAGE / READY / DELIVERED`, where a worker atomically claims READY and DELIVERED ignores all later duplicates, terminals, and timeout tasks. This is broader than the minimal fail-open approach and carries storage, lease, and ordering complexity — evaluate rather than adopt blindly.

## Boundaries

- This skill covers diagnosis and fix design only. It does not grant authority to modify the repository, create worktrees/branches, commit, push, open PRs, run CI, or deploy.
- Do not inherit the episode's repository write access or permissions. Before any actual change, require explicit current authorization, a validated environment, and baseline tests.
- Do not claim completion (tests passing, commit, push, deployment) unless the evidence confirms it. In the source episode the fix was implemented in a worktree on branch `fix/agent-web-push-fail-open` (turn_id fail-open, out-of-order fallback, 30s timeout, dedup) but was never committed or pushed; the test-pass claims were uncorroborated, and the episode settled only at the analysis/design level without contradiction.
