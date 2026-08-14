---
name: "resume-jump-route"
description: "Resume an interrupted game jump-route attempt: verify route completion once the device connection is restored, and for truncated jumps hold the jump key (long-press) on the double-jump third-gear segment instead of releasing early."
user-invocable: true
x-xiaoba-capability-handle: "cap_ebe8036f81d448efbb18a6a5bf6d23df"
x-xiaoba-transition-id: "transition-8b1aef74-e97b-487e-904a-bf09d6d57bc3"
x-xiaoba-evidence-refs: "/opt/xiaoba-cli/logs/sessions/catscompany/2026-08-11/catscompany_cc_group_grp_1477.jsonl#turn-1:user-intent, /opt/xiaoba-cli/logs/sessions/catscompany/2026-08-11/catscompany_cc_group_grp_1477.jsonl#turn-1:assistant-response, /opt/xiaoba-cli/logs/sessions/catscompany/2026-08-11/catscompany_cc_group_grp_1477.jsonl#episode-episode:1:0895f02b:settlement-2026-08-11T16:45:39.538Z"
---

# resume-jump-route

## When to use
Use when the user asks to continue or resume a jump-route attempt in this game context (for example, "继续尝试" / "continue trying") after a previous run was interrupted or blocked.

## Guidance
1. Check the device connection before resuming. The evidenced attempt was blocked on a pi-dal connection interruption, so route verification and re-running are not possible while that connection is down.
2. After the connection is restored, first verify whether the interrupted route actually completed before re-running it. Do not assume it finished.
3. If a jump was truncated, treat premature release of the jump key (K) as the likely cause, and hold the key (long-press) for the double-jump third-gear segment instead of releasing early.

## Boundaries
- Applies only to this game's jump-route context evidenced in the episode; do not generalize to other games or route types.
- Do not reuse this pattern while the user is actively correcting or iterating on the task.
- The diagnosis (premature K release truncating the jump) and the long-press double-jump third-gear fix were stated by the assistant but not yet verified after device recovery, since the episode was blocked mid-run. Treat them as the observed plan, not a confirmed outcome.
- Resuming requires only the restored device connection; no credentials, accounts, or additional access are assumed.
