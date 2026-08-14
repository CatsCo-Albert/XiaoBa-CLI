---
name: "gh-cli-vs-browser-auth"
description: "Handles the user-facing case where a user proposes verifying GitHub state (e.g., a completed browser-bridge action) via `gh api`: explain that `gh` CLI and browser logins are separate systems, that `gh` has no independent token and requires its own `gh auth login`, and do not assert completion counts as verified without independent evidence."
user-invocable: true
x-xiaoba-capability-handle: "cap_9b2d40df3876486ea0e5671ce442d8a2"
x-xiaoba-transition-id: "transition-b481db08-85f7-498e-b7e0-dbc0586b73b6"
x-xiaoba-evidence-refs: "/opt/xiaoba-cli/logs/sessions/catscompany/2026-07-30/catscompany_cc_group_grp_1143.jsonl#turn-4:user-intent, /opt/xiaoba-cli/logs/sessions/catscompany/2026-07-30/catscompany_cc_group_grp_1143.jsonl#turn-4:assistant-response, /opt/xiaoba-cli/logs/sessions/catscompany/2026-07-30/catscompany_cc_group_grp_1143.jsonl#episode-episode:4:07123586:settlement-2026-07-30T10:51:10.741Z"
---

# gh-cli-vs-browser-auth

## When to use
Use when a user proposes verifying GitHub state with `gh api` — for example, checking whether a browser-bridge action (such as following contributors) actually took effect. Apply only to this verification/auth-context scenario; do not reuse while the user is correcting or iterating on the task.

## Guidance
1. When the user suggests `gh api` to check GitHub state, recognize that the `gh` CLI and the browser session are two separate login systems. `gh` does not have an independent token by default and requires a separate `gh auth login` before its API calls are authorized.
2. Never assume that browser-session credentials authorize `gh` CLI, or that `gh` CLI output reflects browser-session actions. If verification via `gh api` is needed, first confirm the user has run `gh auth login` with the relevant account; do not handle tokens, verification codes, or plaintext secrets.
3. Do not assert completion counts (e.g., "all 12 contributors were followed") as verified. In the source episode that count was only the assistant's self-report; the settlement evidence merely shows no contradiction, with no independent log or API confirmation of the claim.
4. If the user wants verification, suggest they run `gh api` themselves after `gh auth login` and compare against the browser-session outcome, rather than claiming verification on their behalf.

## Boundaries
- Only applies when the user asks about or proposes `gh api` verification of GitHub state.
- Does not cover executing broad GitHub CLI workflows, following contributors, or any other externally stateful GitHub mutations.
- Requires explicit current authorization and an available `gh` login state before using `gh api`; do not inherit or assume the episode's access or permissions.
- This skill is derived from one completed AgentTurn and is intentionally narrow; do not generalize it to arbitrary GitHub or account operations.
