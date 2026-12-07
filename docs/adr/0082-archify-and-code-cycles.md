# ADR 0082 — Nodes and loops of the code: `archify` as a wrapper of a pinned clone, in-house `code-cycles` for PHP and C#

- **Status**: accepted
- **Date**: 2026-12-07

## Context

The need: find the **central nodes and the loops** (dependency cycles) of the code, standalone and
inside `team-dev`. `tt-a1i/archify` (Apache-2.0, forked as `bocal-pol/archify`) has a Code Analysis
mode that does exactly this (cycles, hubs, coupling, layers, Atlas map). It also has HTML diagrams
validated from the code. Three constraints apply:

- The package weighs about 25 MB (671 files) and has no tagged version.
- It analyzes TypeScript, Python, Java, Go, Rust, and C/C++. It analyzes **neither PHP nor C#**.
  PHP (Laravel) is the most common language in the projects of the maintainer, next to .NET, React,
  and Angular.
- By default, it queries an update manifest on archify.si.

## Decision

1. **Wrapper skill `archify`**. The package is copied neither into this repository nor into the
   mirrors. `install.ps1` / `install.sh` (phase 4g) make a partial clone in `~/.claude/vendor/archify`
   (gitignored), at the **pinned commit** `fb0725dfe2e5d9d43155c09e78d1cc6f4ab2ac0f`. The upstream
   `SKILL.md` stays outside `.agents/skills/`. The skill reads it on demand as data. It never loads it
   as a skill.
2. **Network off**: each command sets `ARCHIFY_UPDATE_CHECK_DISABLED=1` and
   `ARCHIFY_UPDATE_NOTICE_DISABLED=1`. The commands that publish (`pr attach`, `--pr <url>`) run only
   on request. Surface reviewed before integration: only the update check and the PR mode leave the
   machine. The preview servers listen on 127.0.0.1.
3. **Consent** (rule "MCP consent"): key `cli:archify` in `.agents/mcp-choices.json`.
4. **`code-cycles`**, an in-house Node script with no dependency, for **PHP and C#**: graph of the
   types (`use` / PSR-4, `namespace` / `using`, `ProjectReference`), grouping by namespace, Tarjan,
   fan-in/fan-out, Laravel and .NET layer rules that the user can override, loops imposed by the
   framework (Filament, Eloquent, Entity Framework) listed apart, baseline. It writes a **SARIF file
   that archify imports** and a diagram candidate that `archify finalize` renders. It also works
   without archify.
5. **Wiring**: mode `team-dev --cycles`; `--audit` Phase A.5 (`RISK_MAP`); `--full` B5.5 (baseline) and
   C3.5 (a new cycle is a P1); `architecture-agent` Phase 2b (real map before the target).

## Alternatives rejected

- **Vendor the 25 MB** in the repository and in the two public mirrors (75 MB, manual resync of the
  upstream): rejected for weight and maintenance.
- **deptrac / phpmetrics / NDepend for each project**: richer, but a dependency to install in every
  project, and NDepend is paid.
- **Wait for an upstream PHP adapter**: nothing announced. The need is immediate.

## Consequences

- To bump archify: change the commit in `.agents/skills/archify/SKILL.md`, in the two install
  scripts, and in this ADR, after a review of the diff and of the network surface.
- `code-cycles` is a textual analysis. It does not see the dependencies that go through the
  container, the facades, the strings, or the reflection. A rare name collision can create a false
  edge. Verify each finding in the source before you report it.
- Validated on real PHP projects. C# validated on fixtures only at the time of the decision (no local
  .NET project).
