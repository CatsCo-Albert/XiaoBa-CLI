---
name: "search-public-sources-to-verify"
description: "When the user explicitly authorizes direct searching, verify a claim or answer by fetching public information in parallel across GitHub repositories, blog about pages, and search engine results."
user-invocable: true
x-xiaoba-capability-handle: "cap_620f3a207f7e417ea5b7a5b042dc7a93"
x-xiaoba-transition-id: "transition-029d214f-204b-4bea-a24f-a7c799c9ee34"
x-xiaoba-evidence-refs: "/opt/xiaoba-cli/logs/sessions/catscompany/2026-08-11/catscompany_cc_group_grp_1472.jsonl#turn-1:assistant-response, /opt/xiaoba-cli/logs/sessions/catscompany/2026-08-11/catscompany_cc_group_grp_1472.jsonl#episode-episode:1:d8e19185:settlement-2026-08-11T09:03:41.533Z"
---

# Search Public Sources to Verify

## When to Use
Use this capability when the user explicitly authorizes or instructs direct searching (e.g., "你可以直接来搜索" / "you can search directly") and expects you to verify a claim or answer by fetching public information yourself.

## What to Do
- Acknowledge the directive and proceed to gather public materials for verification rather than asking for more context.
- Run searches in parallel across public sources, including GitHub repositories, blog about pages, and general search engine results.
- Base the answer on what the fetched public sources actually show; do not go beyond the retrieved evidence.

## Boundaries
- Apply only when the user has explicitly invited direct searching; do not treat generic questions as automatic search authorization.
- Only public, openly accessible data is fetched. Do not inherit credentials, private repository access, login state, or any non-public sources from this episode.
- Do not reuse the pattern while the user is correcting or iterating on the task.
- This guidance is derived from one completed turn; applicability beyond verification via public sources is not established.
