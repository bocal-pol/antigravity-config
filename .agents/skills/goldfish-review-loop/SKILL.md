---
name: goldfish-review-loop
description: "Adversarial review loop of a document with a group of configured Goldfish reviewers (design_critic, structural, style, implementation_readiness, codebase_details, comprehension, zoom_out, inventive_catalyst) against quality standards, then resolution of the findings by goldfish-resolve, until convergence (two clean rounds, cap of 5). Called by goldfish-review at steps 7 and 9; can be used alone for a targeted review with your own reviewers. Triggers on \"review loop\", \"loop the review\", \"review this document with these reviewers\"."
model: claude-sonnet-5-5
user-invocable: true
type: orchestrator
priority: medium
scope: cross
dependencies: []
conflicts: []
---

# Goldfish Review Loop — sharpening loop

This skill drives the Goldfish (reviewers without conversation history) / Elephant (persistent resolver) loop.
Shared rules: `.agents/skills/goldfish-review/execution-rules.md` (read first: isolation, one
level of subagents, explicit model).

## Optional input

- `TargetFile`, `SemanticTarget` (for example "the H4 S1.12 block", or `full file`), `Reviewers`,
  `Standards` (reviewer → standard), `GoldfishContext` (reading list; empty = provided, do not
  ask again; a URL is first saved as a local file).
- Missing inputs: ask for them **one by one** in chat, only the ones that are missing.
- Recommendations: functional spec → `design_critic` + `structural` (standard `feature-spec`);
  implementation plan → `implementation_readiness` (+ standard `implementation-readiness`) and
  `codebase_details`. Show the setup (target, reviewers, standards) and ask for confirmation.

Name resolution: reviewer → `.agents/skills/goldfish-review/personas/<name>.md`; standard →
`.../standards/<name>-standard.md` (the `-standard` suffix is optional); a name with `/` is a path.

## The loop

1. **Resolve the target** before each round: read `TargetFile` again and find the start and end
   lines with `SemanticTarget` (the file can have changed).
2. **Launch the reviewers directly**, in parallel, one subagent per reviewer, with the host
   subagent tool (fresh context, explicit model). Prompt: read its persona, audit `TargetFile` on
   the range, according to its standard, with `GoldfishContext`. Each reviewer returns 🔴 Blocker /
   🟡 Major / 🟢 Nit findings with lines, gap, and reason. If the host has no subagent tool, stop.
3. **Consolidate** as `personas/synthesizer.md` says: stable id `<reviewer>-<round>-<n>`. A
   reviewer that fails twice is `not run`, never "zero findings".
4. **Resolve**: **Call the Skill tool with `goldfish-resolve`** (target, range, findings). It
   writes `goldfish_review_report.md`, shows the decision gate, and applies the approved fixes.
5. **Stop criterion**, decided on the results of the round, before you apply its fixes:
   - *Settled finding*: contested or recorded without a fix. Keep the list. Do not reopen it if it
     comes back (same scope, same subject).
   - *Fixed finding* that comes back at the same scope: the fix failed or an edit brought it back.
     Reopen it.
   - *Clean round*: no unsettled Blocker or Major. A `not run` reviewer makes the round not clean.
   - *Convergence*: **two** clean rounds in a row (one is not enough: a new reviewer can find
     another gap).
   - *Cap*: 5 rounds. *Churn*: a new finding at the scope of an applied fix, that undoing this fix
     would resolve.
   At the cap or on churn: list the open findings by severity, then show a one-question gate:
   accept and continue, go over the cap, or send the document back to drafting.
6. **Next round only if the user confirms**: after the resolution, return control and wait (never
   chain a round in the same turn).

## Output

If `goldfish-review` called this skill: return control cleanly. For a manual call, summarize in
chat ("loop finished after N rounds: converged / accepted at the cap / stopped; open findings in
the report") and ask if anything follows.
