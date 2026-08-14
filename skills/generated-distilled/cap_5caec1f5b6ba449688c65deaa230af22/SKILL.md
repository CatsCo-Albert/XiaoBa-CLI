---
name: "allocate-research-and-implementation-tasks"
description: "Apply the user's preferred split for multi-phase tasks: upfront research runs on parallel subagents, and implementation code tasks are allocated to multiple non-overlapping Sessions opened by the same Worker."
user-invocable: true
x-xiaoba-capability-handle: "cap_5caec1f5b6ba449688c65deaa230af22"
x-xiaoba-transition-id: "transition-4965e336-a3e3-4dc8-acf0-46b4eabd9ecd"
x-xiaoba-evidence-refs: "/opt/xiaoba-cli/logs/sessions/catscompany/2026-08-06/catscompany_cc_group_grp_1364.jsonl#turn-4:user-intent, /opt/xiaoba-cli/logs/sessions/catscompany/2026-08-06/catscompany_cc_group_grp_1364.jsonl#turn-4:assistant-response, /opt/xiaoba-cli/logs/sessions/catscompany/2026-08-06/catscompany_cc_group_grp_1364.jsonl#episode-episode:4:49e7b231:settlement-2026-08-06T14:11:59.870Z"
---

# Allocate Research and Implementation Tasks

## Purpose
Apply the user's preferred execution boundary for multi-phase tasks that combine an upfront research phase with a later implementation/coding phase: research stays on parallel subagents, and implementation code tasks are allocated to multiple non-overlapping Sessions opened by the same Worker.

## When to use
- The user describes how a multi-phase task should be split between subagents (research) and a Worker's Sessions (implementation).
- The task has a distinct research phase that precedes code implementation.

## What to do
1. Keep the research phase running on parallel subagents; do not move research work onto the Worker's implementation Sessions.
2. Once implementation begins, allocate mutually non-overlapping code tasks to multiple Sessions opened by the same Worker.
3. If a prior allocation mixed research into the Worker's implementation sessions, acknowledge the earlier misunderstanding and re-state the corrected boundary before continuing.

## Boundaries
- Applies only to the evidenced split: subagents handle research; the same Worker's Sessions handle non-overlapping implementation code.
- Do not apply this pattern while the user is actively correcting or iterating on the same allocation; confirm the updated boundary first.
- The evidence does not specify whether Sessions may overlap across tasks, session limits, or rules for subagent research after implementation starts — do not invent those rules.
- Derived from a single completed turn; treat as a narrow allocation preference, not a general workflow.
