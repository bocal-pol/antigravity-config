---
name: goldfish-draft
description: "Write a technical design doc step by step from a brief (concepts_brief.md), notes, or a context file: overview and goals, technical plan, alternatives, detailed implementation plan without code, with user agreement after each section. Design only, no implementation. Triggers on /goldfish-draft, \"write the design doc\", \"turn this brief into a spec\". Leads into goldfish-review. For an SDD spec (spec.md/plan.md), use sdd-specify / sdd-plan."
model: claude-sonnet-5-5
user-invocable: true
type: domain
priority: medium
scope: cross
dependencies: []
conflicts: []
---

# Goldfish Draft — build the design doc, section by section

Shared rules and "drafting-only" rules: `.agents/skills/goldfish-review/execution-rules.md` (read
it first). Write in plain English. Artifact first. Never approve by reflex.

**Critical reminders**: design only (no production code). One question per response. Write to
`design_draft.md`, never in chat. Do not go to the next section without agreement.

**The author decides the architecture.** When a decision has several defensible answers (data
model, component boundaries, storage, protocols), show up to three options. For each option, give
the mechanism, the trade-offs, and the failure conditions. Then show a one-question gate. Do not
rank the options, do not mark a default, do not choose. If the author says "you choose", repeat the
trade-offs and show the same gate again. Mechanical choices with one answer (file name, format) can
be decided without a gate.

## Optional input

`Context File`: predecessor (`docs/designs/<name>.md`, `concepts_brief.md`,
`discussion_summary.md`).

## Section approval gate (steps 2 to 5)

After each write to `design_draft.md`, in the same turn: 1) visible chat text: the section written,
2-3 key decisions, the file path; 2) one gate with the host question tool (one question,
single choice): "Approve [section] and go to the next one" / "Ask for revisions of [section]".
Never show a gate with an empty answer text. For revisions without detail, ask in chat what to
adjust. Also accept comments that the user leaves in the file.

## Steps

1. **Predecessor context**: use `Context File` if given. Otherwise, in priority order, use
   `concepts_brief.md` (`./`, artifacts folder, `scratch/`), then `discussion_summary.md`. If none
   exists, ask in chat (problem, goals, context) or suggest `goldfish-brainstorm`. Confirm the
   context and get agreement to start. Author: the author of the brief, else `git config user.name`,
   else ask.
2. **Overview, problem, goals, non-goals** (template
   [references/design_doc.md](references/design_doc.md)): the *why* more than the *how*. Write
   `design_draft.md`, announce it, show the gate.
3. **Technical plan**: changes in prose, new components, changed files, API. Use text diagrams
   (ASCII or Mermaid). Update the file, announce it, show the gate.
4. **Alternatives**: read `Alternatives Weighed` of the context again (never from memory, because
   drafting often runs in a new session). If it is missing, ask which alternatives were discarded
   and why. Write "Rejected by author: <reason>". Never write "Rejected by maintainer" without a
   link to an issue, discussion, or PR. Update, announce, show the gate.
5. **Detailed implementation**: enough detail to implement without a structural decision. One
   single list. **Each** file that is created, changed, or deleted (docs, schemas, configs, and
   tests included) with its (relative) path and a *what/why* reason. **No code** (pseudo-code,
   APIs, and schemas are allowed). Update, announce, show the gate.
6. **Finalization**:
   1. **Reconcile with the predecessor** (no zoom-out review here: `goldfish-review` does it
      cold). Read the context of step 1 again and compare it with the draft. *Contradiction*: the
      brief settled a question differently. Report all of them. *Addition*: the draft settles a
      question that nobody raised. Report it only if it changes the architecture, an external
      interface, or a dependency. List the contradictions first (one line, quotes from both
      sides). Ask the user to settle each one. Do not align the draft alone (the draft can be
      right: it read code). If a contradiction stays open, stop. If there is no predecessor, skip.
   2. **Target folder**: the folder that the user asked for. Otherwise detect it (`docs/designs/`)
      and show a gate: save there / custom folder (open question in chat).
   3. Index: if `<DESIGN_DIR>/SITEMAP.md` exists, add the design there (link, date, author,
      components, description). Otherwise use the `README.md` of the folder if it exists.
   4. Write `<DESIGN_DIR>/<FEATURE>.md` in clean Markdown (valid tables, closed blocks).
   5. Give the link and recommend `goldfish-review <path>`.
