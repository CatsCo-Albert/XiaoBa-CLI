---
name: "review-rate-limit-batch-semantics"
description: "Review 429 rate limiting, Retry-After parsing, callback exception isolation, batch scheduling, durability, and shared-deadline semantics of the evidence-review pipeline after a concurrency change, and produce a recommendation on whether to keep or withdraw the concurrency."
user-invocable: true
x-xiaoba-capability-handle: "cap_a71d8c73db354751af4862f3a12a812b"
x-xiaoba-transition-id: "transition-1dbfadc8-67cc-4996-b9d8-1115231f9c08"
x-xiaoba-evidence-refs: "/opt/xiaoba-cli/logs/sessions/catscompany/2026-08-05/catscompany_cc_group_grp_1199.jsonl#turn-3:assistant-response, /opt/xiaoba-cli/logs/sessions/catscompany/2026-08-05/catscompany_cc_group_grp_1199.jsonl#episode-episode:3:e3172c2e:settlement-2026-08-05T03:24:27.959Z"
---

# Review Rate Limit and Batch Semantics After a Concurrency Change

## Purpose
Apply this skill when asked to review the rate-limiting (429 retry), Retry-After parsing, batch-scheduling, and callback semantics of the evidence-review pipeline after a concurrency change, and to produce a recommendation on whether to keep or withdraw the concurrency.

## Trigger
- A task asks to 审查并发后的限流和批次语义 (review rate limiting and batch semantics after concurrency), typically delivered as a sub-agent review report.
- The report covers Reader concurrency (default 3), synchronized 429 retry waves, Retry-After parsing, callback exception isolation, `Promise.all` fail-fast behavior, durability, and the shared batch deadline.

## Review dimensions (check each)
1. **Concurrency default and propagation** — default `reviewerConcurrency` is 3 (`src/utils/skill-evolution.ts:2210-2216`), passed into `advanceJobsFairly` (`src/utils/runtime-learning.ts:2765-2772`), with per-batch `Promise.all` concurrency in `src/utils/evidence-review-engine.ts:1617-1628`.
2. **429 retry behavior** — AIService retries 429 up to 14 times over 5 minutes (`src/utils/ai-service.ts:32-39, 600-620`). Each Reader retries independently with no shared rate limiter, and the Retry-After path lacks jitter (`644-650`), so concurrency 3 can wake together on the same 429 ("synchronized retry wave", not an infinite storm). Quota-exhaustion 429s are classified non-retryable (`346-364`; covered by `tests/ai-service.test.ts:320-343`).
3. **Retry-After parsing** — only the lowercase header `retry-after` is read directly, so capitalized variants in plain objects are missed; `parseInt` misparses fractional/junk values (0.5 → 0, 5junk → 5, negative → 0); HTTP-date is supported. Existing tests cover only `retry-after: 0` — flag the missing coverage for formats, case variants, dates, and concurrency synchronization.
4. **Callback exception isolation** — AIService forwards only `onText` to the Provider (`ai-service.ts:197-207`); Provider `onComplete`/`onError` do not pass through and AIService invokes completion once (`178-194`). Risk: a throwing user `onComplete` falls into `chatStream`'s catch, turning a success response into a failure and triggering `onError`; `onText` errors are unisolated; `onRetry` is caught (`685-695`).
5. **Fail-fast and un-awaited tasks** — `advanceJob` catches execution errors and atomically writes `retry_wait`/terminal states (`evidence-review-engine.ts:641-758`), so ordinary 429/timeout/schema failures do not orphan siblings. But escape exceptions (storage errors, job missing) can bypass the internal catches (`403-447`); `advanceJobsFairly` uses `Promise.all` at `1628`, so one rejection returns early while other Readers keep running; RuntimeLearning swallows the exception (`runtime-learning.ts:2757-2783`), `fairJobIds` stays empty and the round's partial-success summary is skipped (`2873-2897`); a wake may end and be removed from `activeWakeResults` (`2049-2059`) while sibling tasks still run, so drain cannot observe them. Low-frequency but real.
6. **Durability** — persisted quantum successes are atomically committed before return (`evidence-review-engine.ts:562-628`); failures are independently written (`657-729`). What can be lost is `fairJobIds`, current heartbeat stats, and drain tracking — not durable quantum outcomes.
7. **Shared batch deadline** — each claim checks stop conditions before launch and shortens `quantumTimeout` by the remaining time (`1532-1541, 1582-1599`); RuntimeLearning passes a shared deadline; largely effective.

## Recommendation observed in this review
- The reviewed report supports withdrawing the three-way concurrency: 429s retry in synchronized waves, and escape exceptions can leave un-awaited background tasks. Treat this as the recommendation recorded in this single turn; the actual removal of the concurrency code is not corroborated by any diff, commit, or test output in the evidence bundle.
- The report also states the final change kept only low reasoning, failure diagnosis, and terminal-state fixes, described as validated on four real historical shards. That validation is self-reported within this one turn and is not independently corroborated; do not repeat it as a verified fact.
- Retry-After parsing and callback exception isolation are identified as not yet fixed and should be deferred to a separate, independent change batch.

## Boundaries
- Only apply to this capability: reviewing rate limiting and batch semantics after a concurrency change in this evidence-review pipeline.
- Do not reuse while the user is correcting or iterating on the task.
- Evidence boundaries: the capability derives from a single agent turn; the input is a compressed sub-agent report truncated in the bundle; the source is a remainder slice of a session log; verification is limited to a completion record with no test, diff, or commit output.
- Do not extend to arbitrary code reviews, other pipelines, or un-evidenced pipelines without matching evidence.
