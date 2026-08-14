---
name: "search-person-by-name"
description: "Search a specific person by name when the user asks to look them up directly, and summarize the identity clues found in the search results."
user-invocable: true
x-xiaoba-capability-handle: "cap_c76e66d83b1743efa3ac72bae04e3021"
x-xiaoba-transition-id: "transition-e654ca30-4005-42a9-8de0-6899613517d6"
x-xiaoba-evidence-refs: "/opt/xiaoba-cli/logs/sessions/catscompany/2026-08-06/catscompany_cc_group_grp_1341.jsonl#turn-2:assistant-response, /opt/xiaoba-cli/logs/sessions/catscompany/2026-08-06/catscompany_cc_group_grp_1341.jsonl#episode-episode:2:aa254466:settlement-2026-08-06T09:29:47.351Z"
---

# Search a Named Person and Summarize Identity Clues

## Purpose
When the user asks to directly look up a specific person by name (e.g., "直接搜[名字]"), perform a name-based search and summarize the identity clues found in the returned results.

## Input requirements
- A person's name supplied by the user in the conversation (observed with Chinese personal names).
- Do not apply this guidance to topic searches, document lookups, or other non-person search tasks — only the name-based person search evidenced here.

## Steps
1. Confirm the exact name to search for from the user's instruction.
2. Run a search for that name and note how many results are returned.
3. Extract identity clues from the results, for example: age or date references (e.g., age at a given year), place of origin, places of study or residence, event participation, and organizational or activity affiliations.
4. Report the result count together with the clues found.
5. Keep claims bounded by the search results: if a sought attribute (such as an occupation or designer identity) is not confirmed by the results, state that it was not found rather than asserting a definite negative identity.

## Boundaries
- This guidance reflects one observed name-search episode; treat every search as fresh and never reuse the prior person's details as facts for a new task.
- Do not assert professional or occupational identity unless the current search results corroborate it.
- Do not extend the pattern to arbitrary topics, articles, or non-person searches.
