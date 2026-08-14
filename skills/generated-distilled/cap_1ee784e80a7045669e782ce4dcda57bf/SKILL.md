---
name: "audit-long-context-cache-hits"
description: "Audit an LLM CLI/runtime prompt-cache implementation to find what reduces long-context cache hit rates, producing prioritized findings, a phased plan, and acceptance criteria."
user-invocable: true
x-xiaoba-capability-handle: "cap_1ee784e80a7045669e782ce4dcda57bf"
x-xiaoba-transition-id: "transition-5032d6f0-8064-4c12-9ebc-ec0032b5cfc9"
x-xiaoba-evidence-refs: "/opt/xiaoba-cli/logs/sessions/catscompany/2026-07-31/catscompany_cc_group_grp_1187.jsonl#turn-1:user-intent, /opt/xiaoba-cli/logs/sessions/catscompany/2026-07-31/catscompany_cc_group_grp_1187.jsonl#turn-1:delivery:write_file:call-id-967ac480c3eb-1, /opt/xiaoba-cli/logs/sessions/catscompany/2026-07-31/catscompany_cc_group_grp_1187.jsonl#turn-1:delivery:write_file:call-id-b1c278e2552a-2, /opt/xiaoba-cli/logs/sessions/catscompany/2026-07-31/catscompany_cc_group_grp_1187.jsonl#turn-1:delivery:send_file, /opt/xiaoba-cli/logs/sessions/catscompany/2026-07-31/catscompany_cc_group_grp_1187.jsonl#episode-episode:1:77fbd0b6:settlement-2026-07-31T06:54:49.826Z"
---

# Long-Context Cache Hit Audit

## When to use
Use when the user asks to dig into the prompt-cache implementation of an LLM CLI/runtime and identify what else can be optimized or what significantly reduces long-context cache hit rates (for example: "你现在尝试挖掘一下我们 cache 的部分还有什么可以优化的，什么会显著降低长上下文的 cache 命中").

## Input requirements
- Read access to the relevant codebase/source tree at execution time. Do not assume the working directory, paths, credentials, or privileges from the source episode; re-resolve the codebase and its common directories before starting.
- Identify the provider(s) in use (e.g., Anthropic Messages with `cache_control`, OpenAI Responses) and where the prompt is assembled (system block, conversation history, tool definitions).

## Audit dimensions
1. **Cache breakpoint coverage.** Check which prompt blocks carry cache breakpoints. A stable system block alone is not sufficient: as the conversation grows, the cached system block is a shrinking share of total input, so the cached-read ratio drops even though a hit is registered. Long history needs rolling breakpoints; check the provider's transform/message-assembly path for where `cache_control` is (or is not) applied.
2. **Tool schema caching and canonicalization.** Tool definitions are large and usually stable. Verify they are cached (e.g., a breakpoint at the last stable tool definition) and that tool order is deterministic across turns (sort by name and recursively canonicalize JSON, as OpenAI Responses does). Tools returned in container insertion order without sorting at the public entry can break the durable prefix.
3. **Per-turn observability.** Confirm per-turn cached-read tokens, cached-write tokens, cache ratio, and the first-difference position are logged. A common gap: the provider already parses cached token counters and metrics already aggregate them, but the conversation runner logs only prompt/completion totals, so per-turn hit behavior is invisible.
4. **Volatile content in the stable prefix.** Check whether dynamic values (e.g., the current date/time) enter the stable system block, which invalidates the durable prefix on every change. For compaction, each compaction should generate a new boundary, summary, and recent-messages set as a new cache epoch, with hysteresis to avoid churn.

## Deliverable
A prioritized findings list (P0/P1) with code-level references, a phased implementation plan, and acceptance criteria. Example acceptance criteria evidenced from the source audit:
- Long tool sessions reach `cacheReadRatio >= 70%` from the second turn onward.
- `first_diff_message_index` falls only in the dynamic suffix or current turn absent compression or configuration changes.
- The durable prefix hash stays consistent across provider bodies.

Deliver an in-chat summary plus an optional report file. The transferable value is the audit itself, not the report artifact.

## Boundaries
- This is a read-only analysis of the prompt-cache path. Do not modify code or configuration as part of the audit.
- Source-episode conclusions (including PR attributions and specific line references) are unverified claims from a session log; re-check them against the current code before restating them.
- Applies to code-level cache analysis for an LLM CLI/runtime with prompt caching, not to generic report writing or unrelated cache systems.
