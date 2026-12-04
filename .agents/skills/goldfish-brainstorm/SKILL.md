---
name: goldfish-brainstorm
description: "Interactive brainstorming of a feature idea that is still vague: open questions over several turns until a grounded hypothesis exists, then parallel review by 7 Goldfish reviewers (YAGNI, cost, ergonomics, migration, observability, debt, TRIZ), and a brief written to concepts_brief.md. Explicit invocation only — expensive in subagents. Triggers on /goldfish-brainstorm, \"challenge this idea\", \"cold brainstorm\". For the full upstream alignment of a change (7 axes, CONTEXT.md, ADR), use cadrage."
model: claude-opus-5-5
user-invocable: true
type: orchestrator
priority: medium
scope: cross
dependencies: []
conflicts: []
---

# Goldfish Brainstorm — vague idea → tested hypothesis → brief

This skill turns a half-formed concept into a hypothesis. It alternates interactive questions and
Goldfish review. Result: `concepts_brief.md`, the input of `goldfish-draft`. Shared rules
(isolation, one level of subagents, explicit model, artifact first, no sycophancy, plain English):
`.agents/skills/goldfish-review/execution-rules.md`. Read it first.

**Difference from `cadrage`**: `cadrage` aligns the user and the code before a change (7 axes,
CONTEXT.md, ADR). This skill tests an **idea** with cold readers before any design.

## Optional input

An idea in free text. If it is missing, ask the user to describe it.

## Constraints

- No long proposal in chat. Write to `concepts_brief.md` and give the path.
- **No subagent before the user explicitly agrees** to the grounded hypothesis.
- During the drilling phase: **open questions in chat**, no gate, no ready-made answers.
- If the host has no subagent tool, stop at step 2 and tell the user. A review in the same context
  is not a Goldfish review.

## The 7 Goldfish lenses

| Persona (`personas/`) | Lens | Question |
| --- | --- | --- |
| `zoom_out` | Contrarian / YAGNI | Why must this feature exist? Does a library, API, or service solve 90% of the problem with no new code? |
| `design_critic` | Cost, quotas, tokens | Request peak, memory footprint, database load, token budget? Do quota limits break at scale? |
| `comprehension` | UX and developer ergonomics | Is the API or CLI intuitive and consistent with conventions? Are the errors actionable? |
| `implementation_readiness` | Migration and compatibility | How do clients and data migrate? Are schemas broken? Can a migration roll back midway? |
| `codebase_details` | Observability and SRE | Are operations traceable, metrics actionable, incident triage possible at 3 a.m.? |
| `structural` | Debt and maintenance | Which tight couplings or fragile state machines hurt in 2 years? |
| `inventive_catalyst` | Contradictions (TRIZ) | Which trade-off does the design believe is unavoidable? How can proven transformations resolve it? |

## Workflow

### 1. Drilling and grounding

1. Brief author: `git config user.name`, else `GIT_AUTHOR_NAME`, else ask.
2. Drill over several turns with open questions: which problem, who uses the feature and under
   which commitments, non-negotiable constraints, edge cases and out-of-scope items, how the
   problem is handled today and why that is not enough, how to measure success.
3. When the base is clear: summarize the hypothesis in 2-3 sentences. Then show a gate (one
   question): "Review with the Goldfish" / "Add more constraints in chat". Only the first option
   starts step 2.

### 2. Review and synthesis

Launch the 7 reviewers **directly**, in parallel, with `Mode: BRAINSTORM` and
`FeatureConcept: <hypothesis>` (role titles end with `-Brainstormer`). Use the host subagent tool,
fresh context, explicit model. Consolidate as `personas/synthesizer.md` says. A reviewer that fails
twice is `not run`, never "zero findings". Write:

```markdown
# [Feature name]

* **Author:** [author]
* **Date:** [YYYY-MM-DD]

## Overview
[Summary, target user, value, in plain English.]

## Analysis
[Coherent analysis of the lenses: inventive contradictions, suggested patterns, secondary
trade-offs, ideal final result.]

## Goals vs. Non-Goals
* **In-Scope Goals:** …
* **Out-of-Scope Non-Goals:** …

## Alternatives Weighed
[Each discarded option with its technical reason ("Rejected by author: <reason>"). Attribute a
rejection to a maintainer only with a link to their issue, discussion, or PR. `goldfish-draft` has
no other source.]

## Key Decisions & Staging for Next Steps
[Decisions to carry into the design.]
```

### 3. Iteration

Announce the update (path). Point out 2-3 open objections or risks. Ask how to handle them (pivot,
reduce, constrain). Then go back to steps 1-2 until the idea holds.

### 4. Closing (gate, one question)

Have the user read `concepts_brief.md`, then choose: publish as RFC (copy to
`docs/designs/<name>.md` and add it to the `SITEMAP.md` or `README.md` of the folder if they exist)
· move to `goldfish-draft` (it reads `concepts_brief.md` first) · keep refining · finish and keep
the brief.
