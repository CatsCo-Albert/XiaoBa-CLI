---
name: "resolve-catsco-login-username"
description: "Resolves requests for the CatsCo login username by checking available local session logs, history, and configuration; reports only confirmed identifiers (such as the platform display name) and declines to guess or fabricate the login username when it is not found."
user-invocable: true
x-xiaoba-capability-handle: "cap_c9eba288f2914b43895db50ac5cecd77"
x-xiaoba-transition-id: "transition-177273e0-a66f-4978-a98c-ebb1921c699e"
x-xiaoba-evidence-refs: "/opt/xiaoba-cli/logs/sessions/catscompany/2026-08-10/catscompany_cc_group_grp_1420.jsonl#turn-3:assistant-response, /opt/xiaoba-cli/logs/sessions/catscompany/2026-08-10/catscompany_cc_group_grp_1420.jsonl#episode-episode:3:c72775c5:settlement-2026-08-10T04:06:11.211Z"
---

# Resolve CatsCo Login Username

## When to use
Use when a user asks for the **CatsCo login username** — for example "我必须知道CatsCo的登陆用户名" ("I must know CatsCo's login username") — or directs you to check your own history/logs to recover it. Do not use this skill for other accounts, arbitrary credential requests, or while the user is actively correcting or iterating on the same request.

## What to do
1. Search the **available local records**: current session logs, chat history, and configuration, for a recorded CatsCo login username.
2. Report **exactly what the records confirm** — no more. In the observed episode, the only confirmed identifier was the platform display name `Abraxas`; the login username was not present in local logs, history, or configuration.
3. If the username is not found, say so plainly (e.g., "未找到 CatsCo 登录用户名") and **do not guess, infer, or fabricate** a login identifier or any other credential. You may restate only the confirmed display name.

## Boundaries
- This skill covers the CatsCo login-username request only. Do not extend it to other accounts, mailboxes, repositories, or privileged authentication data.
- Never invent credentials, usernames, or secrets. When a login identifier cannot be confirmed from the checked local records, the correct outcome is an explicit "not found" statement.
- Do not claim access to systems, sessions, or data beyond the local records actually checked in the episode.
- The username itself remained unresolved in the observed episode; treating it as resolved would overstate the evidence.
