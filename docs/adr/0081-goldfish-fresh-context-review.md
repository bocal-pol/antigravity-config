# ADR 0081 — Fresh-context review: the `goldfish-*` family, personas as resources, one level of subagents

- **Status**: accepted
- **Date**: 2026-12-04

## Context

`gauntlet-council` judges a deliverable with a panel of personas. These judges read what the agent
gives them. There is no isolation rule and no step order. A review by the same context that wrote
the document confirms its own implicit assumptions. The Elephant-Goldfish Model (Google,
Apache-2.0) does the opposite. The main agent (the Elephant) keeps the context and writes.
Goldfish reviewers start from a fresh context (the document and its sources, never the
conversation).

## Decision

1. **Eight `goldfish-*` skills** (`bootstrap`, `brainstorm`, `draft`, `lite`, `resolve`, `review`,
   `review-loop`, `drift-report`). They derive from the upstream project with attribution
   (`NOTICE.md`, licence included, upstream commit `c01b71c`).
2. **Isolation is mandatory.** If the host has no subagent tool, the skill stops. A review in the
   same context is not a Goldfish review.
3. **Personas are resources of `goldfish-review`, not agents.** An agent file is an orchestrator
   with six fields. The ten personas (eight reviewers, plus `synthesizer` and `bootstrap_orchestrator`) would have raised the agent count from 60 to 70 and
   blurred the three-level hierarchy.
4. **One level of subagents.** The orchestrator launches the reviewers directly. The upstream
   "synthesizer" launched subagents itself. It is now a consolidation guide.
5. **The model is explicit** in each subagent call (a subagent no longer inherits the skill
   model).
6. **No `disable-model-invocation`.** `goldfish-review` calls `goldfish-review-loop` and
   `goldfish-resolve`. A human-only skill would forbid this. The description limits the cost
   ("explicit invocation only").
7. **Finding triage is kept unchanged**: `PROPOSE FIX`, `CONTEST` (verifiable proof), `ESCALATE`
   (proof outside the reviewer's reach), `DECLINE`. A direct command re-verifies each Critical or
   High finding before it is confirmed.

## Alternatives rejected

- **Add these principles to `gauntlet-council`.** It judges code and decisions, not a document.
  Isolation and step order would change its nature.
- **Ten `agents/*-agent.md` files.** See decision 3.
- **Port the multi-harness adapters of the upstream project** (Cursor, Windsurf, opencode, and others).
  Nobody uses them here.

## Consequences

- Cost: a full review launches several large-model subagents. Nothing starts it automatically.
- Accepted overlaps: `goldfish-bootstrap` with `onboarding` and `project-map`;
  `goldfish-brainstorm` with `cadrage`. If use shows a real duplicate, remove the skill. Do not
  keep two paths.
- Maintenance: nobody tracks the upstream project continuously. The baseline `c01b71c` is the
  reference for a future synchronization.
- Antigravity: no confirmed equivalent of a fresh-context subagent tool exists. See
  `PORTING-NOTES.md`.
