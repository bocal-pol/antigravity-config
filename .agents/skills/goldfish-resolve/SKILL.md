---
name: goldfish-resolve
description: "Triage of the findings of a Goldfish reviewer by the Elephant: classifies each finding as PROPOSE FIX, CONTEST (verifiable proof), ESCALATE (proof outside the reviewer's reach), or DECLINE (nit), writes an annotated goldfish_review_report.md, then applies the approved fixes. Called by goldfish-review and goldfish-review-loop; can be used alone on an existing review report. Triggers on \"resolve the findings\", \"triage the review\", \"goldfish resolve\"."
model: claude-sonnet-5-5
user-invocable: true
type: utility
priority: medium
scope: cross
dependencies: []
conflicts: []
---

# Goldfish Resolve — triage and fix the findings

Run this **in the persistent session that wrote the document** (the Elephant). That session
remembers the reasons for the choices and writes better fixes. Shared rules:
`.agents/skills/goldfish-review/execution-rules.md`.

## Optional input

- `TargetFile`: the reviewed document. `LineRange`: a range or `full file`.
- `FindingsList`: aggregated findings (path of a review report, or a list from the caller).
- Called by another skill with these three items: run without questions. Used alone: ask for what
  is missing, **one item at a time** in chat, then confirm the setup.

## Step 1 — Read

Read `TargetFile` over `LineRange` and parse `FindingsList`.

## Step 2 — Classify (one category per finding)

- **CONTEST**: the critique is wrong. Cite proof that the reviewer could read (file and symbol, or
  a decision written in the document).
- **ESCALATE**: the critique is wrong, but the proof is outside every file that the reviewer can
  read (team convention, oral decision). Say so. Fix nothing: the user decides.
- **PROPOSE FIX**: the critique is valid. Define the precise text replacement.
- **DECLINE**: it is a nit. Record it without a fix (PROPOSE FIX stays possible if it is worth it).

Rules:
- A contest must be verifiable. "It was intended" is not proof: use ESCALATE or PROPOSE FIX.
- Add context only for a human reader. If only a subagent without context needs it: ESCALATE.
- Never contest a comprehension gap. If a new reader cannot follow, the document lacks context.
- Never change a severity. If a Blocker looks like a nit: CONTEST with the reason.
- You wrote the document. The wish to contest is not proof that the reviewer is wrong.
- Re-verify each Blocker or Major finding (the "Critical or High" level of the repo rules) with a direct command (read the cited file) before you
  classify it.

## Step 3 — Report

Write `goldfish_review_report.md` (working directory), findings by severity:

```markdown
# Goldfish Annotated Review Report

**Target:** `[TargetFile]` (`[LineRange]`)

## Prioritized Findings & AI Suggestions

### [Issue n] [`[Reviewer]`] - Severity: [Blocker | Major | Nit]
* **Affected Scope:** [Lines Start-End] ([Sub-header])
* **Discrepancy Description:** [copied from the finding]
* **Rationale:** [copied from the finding]
* ***AI Suggestion:*** [CONTEST | ESCALATE | PROPOSE FIX | DECLINE]
* ***Justification:*** [detailed reason]
* ***Proposed Edit:*** Location: [line/title] — Change: [exact replacement or deletion]
```

## Step 4 — Decision (one-question gate)

First list the `ESCALATE` items in chat (they need the user's knowledge, not approval). Announce
the report path, then show a gate with the host question tool (one question, single choice):
- "Accept all": apply all `PROPOSE FIX` items in one batch on `TargetFile`. Ignore CONTEST,
  ESCALATE, DECLINE.
- "Continue without change".
- "Go item by item": for each non-DECLINE item, show the detail and the proposed edit, then ask one
  question (PROPOSE FIX: accept / ignore / discuss; CONTEST: accept the contest / reverse it /
  discuss; ESCALATE: confirm no change / add the fact to the document / discuss). Change no file
  during the loop. Apply in one batch at the end.
- Other: a free instruction in chat (apply it, then step 5).

## Step 5 — Close

Check that `TargetFile` is still coherent Markdown. Add `Status: resolved` at the top of the
report. Return control to the caller with the counts: accepted, contested, escalated, declined,
remaining.
