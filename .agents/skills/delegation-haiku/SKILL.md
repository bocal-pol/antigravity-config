---
name: delegation-haiku
description: "Decide if a research task or a mechanical task goes to a Haiku subagent (cheaper) or is done directly, and how to delegate without losing quality: criteria, stop rule, prompt rules, result check. Triggers on /delegation-haiku, \"do this with Haiku\", \"reduce the cost of this research\", \"delegate the mechanical tasks\". Changes neither the global instructions nor the agents."
model: claude-sonnet-5-5
user-invocable: true
type: utility
priority: low
scope: cross
dependencies: []
conflicts: []
---

# Delegation to Haiku — research and mechanical tasks

This is a decision guide. It is written from the idea of the `limite` skill of the `shared-skills`
repository (no text was copied: that repository has no licence). It relies on the model tiering of
`AGENTS.md` ("Token and cost optimization"): Haiku for mechanical and bounded work, Sonnet by
default, Opus for heavy orchestration. Nothing is installed. Nothing is written to `AGENTS.md` or
to the agent files.

## 1. Delegate or do it directly?

**No subagent by default.** A subagent opens its own context and costs its own requests. Delegate
only if **all** these conditions are true:

- The task is **bounded** (expected result described in one sentence) and **mechanical**: search
  for files or symbols, wide reading to summarize, counting, collecting references, formatting,
  factual verification.
- It **needs no decision** about architecture and no judgment whose error would cost a lot.
- It is **large** or **parallelizable** (otherwise a direct call costs less than a subagent).

**Stop rule**: do not delegate to Haiku. Do the task yourself, or move to Sonnet, if the task
touches **more than 2 files to change**, needs an **architecture decision**, produces content that
persistent memory re-reads or a multi-version synthesis, or if an error is silent and costly. If in
doubt: Sonnet, not Haiku.

## 2. How to delegate

1. Use the host subagent tool with an **explicit** small-model choice (a subagent does not inherit
   the model of the session). If the host has no subagent tool, do the task directly.
2. Write a self-contained prompt: the goal, the exact paths, what to **return** (format, maximum
   size), what it must **not** do. Read-only by default: no file change, no command that writes.
3. One level only: the subagent does not launch other subagents.
4. Several independent searches: one message, several calls, in parallel.

## 3. Check what comes back

The result of a subagent is a **claim**, not proof. Before you use it:

- Re-verify with a direct command (grep, read the cited file) each item on which an action or a
  conclusion rests.
- Re-verify each Critical or High finding before you report it.
- If a result is empty or suspect, say so and do the task directly. Do not relaunch in a loop.

## 4. Never overwrite in silence

This rule comes from the original idea and stays right. If a delegation would replace an existing
file or configuration (a hand-made agent, a model note), **ask for confirmation** first and say
what changes. This skill never does it.
