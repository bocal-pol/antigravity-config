---
name: goldfish-bootstrap
description: "Create, update, and verify contract READMEs (Interface, Invariants, Side Effects) across a whole existing code tree: leaf packages (Peanuts) and parent indexes (Hay), using read-only scouts that cite [file:symbol] for each entry. Documentation only, no code change, no commit. Triggers on /goldfish-bootstrap <folder>, \"document this existing code\", \"contract READMEs per folder\". For an arrival guide use onboarding; for a project map use project-map."
model: claude-sonnet-5-5
user-invocable: true
type: domain
priority: low
scope: cross
dependencies: []
conflicts: []
---

# Goldfish Bootstrap — contract READMEs on existing code

This skill creates, updates, and verifies contract READMEs (`Interface`, `Invariants`,
`Side Effects`): **Peanuts** (leaf package contract) and **Hay** (parent blueprint index). Shared
rules: `.agents/skills/goldfish-review/execution-rules.md` (isolation, one level of orchestration,
explicit model).

**Alternatives**: `onboarding` (arrival guide), `project-map` (repository map). This skill gives one
verified contract per folder, kept up to date.

## Optional input

- `path`: root to process (required; if missing, ask for it).
- `target_filename`: contract file (default `README.md`; for example `CONTRACT.md`, to keep
  hand-written READMEs).

## Constraints

1. **Documentation only**: never write or refactor code. Never run `git add` or `git commit`.
2. Scout status, log, and checkpoint files stay outside the repository (scratchpad). Never use a
   fixed shared path.
3. Format with the [templates](references/templates.md). Use clean Markdown.
4. **One level of subagents**: the orchestrator launches the scouts directly (5 in parallel at
   most). There is no nested sub-orchestrator. Process large trees in successive batches of
   subtrees. The orchestrator keeps the subtree index (`subtree_index`); see the
   [schema](references/worker-return.schema.json) for its shape.
5. **Guard for more than 15 subfolders**: stop and ask for agreement (one-question gate: proceed /
   abort) before any launch. State the plan: up to 5 scouts in parallel, at least one per code
   folder (one per about 1,500 source lines).
6. **No subagent tool, no run**: if the host has no subagent tool, stop and tell the user. Scouts
   in the same context are not Goldfish scouts.

## Procedure

### 0. Verification

Read the root manifest to set `VerificationCommand`: `package.json` → `npm test`; `Cargo.toml` →
`cargo test`; `go.mod` → `go test ./...`; `pyproject.toml`/`pytest.ini` → `pytest`; `*.sln`/`*.csproj`
→ `dotnet test`; `composer.json` → `composer test`; `Makefile` → `make test`; otherwise
`<test-command>`.

### 1. Discovery and pruning

1. **Breadth-first walk**, one level at a time (never a recursive `find` or `ls -R`). Keep
   intermediate folders and manifests. Skip symbolic links, hidden and system folders (`.git`,
   `node_modules`, `vendor`, `venv`, `dist`, `build`, `third_party`), and `.gitignore` patterns.
2. **Bottom-up pruning**: keep only folders that contain source code or a schema (common
   extensions: systems, managed, script, web/mobile, `.sql .proto .graphql .thrift .prisma`, infra
   `.tf .hcl`), or subfolders that contain them. Exclude manifests, lockfiles, fixtures, docs,
   `.csv/.tsv/.parquet`, and folders that hold only tests (`tests`, `testdata`, `*_test.*`,
   `*.spec.*`).
3. If more than 15 folders remain: apply the guard above.

### 2. Strategy

- 5 folders or fewer: process directly, from the bottom up.
- More than 5: split by adaptive depth. Start at depth 1. If 3 to 5 nodes result, they are the
  partition roots. If fewer than 3, go one level deeper (3 levels at most). If more than 5, keep
  the 3 or 4 largest separate and group the small ones. Then process the partitions in batches,
  with 5 scouts in parallel at most.

### 3. Scouts and contracts (post-order walk, leaves first)

- **Scout** (fresh-context subagent from the host subagent tool, general-purpose type if the host
  has types, explicit model, read-only, no sub-subagents). Prompt: "You are a read-only code
  explorer. Analyze the sources of the folder and return JSON
  `{"interface": string[], "invariants": string[], "side_effects": string[]}`. Write no file.
  Never infer routes, RPC methods, enums, or invariants from file names. Cite
  `[file:symbol_or_option]` for each entry. Use `["None"]` if nothing is explicit."
- **Reading**: no byte limit. First list the top-level definitions. Then read each non-test file in
  full, in blocks of about 1,500 lines cut at definitions (never in the middle of a body), one
  scout per block. Order: contracts, schemas, manifests; entry points, then sources in
  alphabetical order; templates and configs of 200 lines or fewer; never the tests. If a scout
  fails, warn and write `["(Details pending/documentation failed)"]`.
- **Update policy**: if `target_filename` already exists, read it (never overwrite blindly). Extract
  the historical symbols and invariants. Merge them with the verified output. Edit and keep the
  valid developer notes.
- **Propagation**: put the `interface` of the merged children in the prompt of the parent scout.
- **Verification**: run `VerificationCommand`, or the manifest of the folder or its ancestor. For
  Bazel, always use valid targets (`//path/...` or `//path:all`, never `//path...` or a bare
  `...`).
- **Template**: use **Component Package (Peanuts)** if the folder has direct code. Use
  **Intermediate Blueprint** if it has only children. Use relative links only to contracts that
  exist.

### 4. Root compilation

1. Merge the `subtree_index` files. If a partition fails, write "(Documentation failed / Subagent
   execution timeout)" at the root and continue.
2. Document the intermediate folders (Intermediate Blueprint template).
3. **Root contract**: always use the **Repository Root Blueprint** template. It collects the
   boundaries of the subfolders. Keep the existing title and overview. For source files directly
   at the root, give them to a scout for `## Local Interface & Invariants`. Diagrams show only
   verified boundaries.
4. **Final verification (critical)**: read again **each** contract that you created or changed.
   Each entry cites a verified `[file:symbol]` (or `None`). The Markdown is valid. The test
   targets are valid. Each relative link points to an existing file (remove or fix it if not).
   Re-verify each claim about security or critical behavior with grep or a direct read.
5. **Drift review (optional)**: one-question gate. If yes, call the Skill tool with
   `goldfish-drift-report` on the changed contracts (missing coverage and doc-to-code
   hallucinations).
6. End cleanly.
