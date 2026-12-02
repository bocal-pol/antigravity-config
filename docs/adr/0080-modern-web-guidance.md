# ADR 0080 — Up-to-date web guides: `modern-web-guidance` as a wrapper skill, pinned CLI, telemetry off

- **Status**: accepted
- **Date**: 2026-12-02

## Context

A model's knowledge of the web platform gets old. `<dialog>`, `popover`, CSS anchoring, container
queries, and view transitions replace whole libraries, and the model readily reproduces the obsolete
pattern. Google Chrome publishes `modern-web-guidance`: a catalog of about 215 guides (CSS, HTML,
JS, accessibility, forms, performance, security) read by an npm CLI (`search`, `retrieve`,
`legacy-scan`). Licence Apache-2.0, a package with no dependency, published by the Chrome DevRel team.

By default the CLI sends telemetry to Google: agent name, identifiers of the guides read, and the
search queries that the agent writes. The variable `DISABLE_TELEMETRY=1` turns it off.

## Decision

1. **Wrapper skill `modern-web-guidance`**: it calls the official CLI. No guide and no code is copied
   into this repository or into the public mirrors. The guides stay current without maintenance here.
2. **Pinned version** (`1.0.3`), never `@latest`. A package that changes without review is an
   unreviewed dependency. A version bump is a deliberate action (check of the maintainers and of the
   dependencies, `skillspector` if the surface changes).
3. **Telemetry always off** in each command of the skill. Search queries stay generic (no project
   name, client name, or file name).
4. **Consent** (rule "MCP consent"): a CLI started by `npx` is a component. Ask for agreement before the
   first call. Keep the decision in `.agents/mcp-choices.json` (key `cli:modern-web-guidance`). Respect a
   refusal. Node 22 or later is required. `install.ps1` and `install.sh` check it (phase 4d).
5. **The guide is data**: the rules of `AGENTS.md` and of the project (Lucide, cookies, WCAG AA,
   `DESIGN.md`) win over a guide. The browser support policy is the `Browser Support:` line of
   `DESIGN.md`.
6. **`legacy-scan` is an audit on request only** (mode `team-dev --modern-web`): read-only, report
   before any change. The subcommands that change configuration (`install`, `update`, `uninstall`,
   `set-*`) never run without a request from the user.
7. **Wiring**: `frontend-agent`, `react-developer`, `angular-developer`, `ux-designer`,
   `web-vanilla`, and `team-dev` (Phase 0d; mode `--modern-web`). Out of scope: backend, infra,
   tooling.

## Alternatives rejected

- **Embed the guides**: offline and with no telemetry, but dozens of files to maintain and to port
  into the public mirrors, and content that gets old — the exact problem to solve.
- **`@latest` like the upstream**: always-fresh guides, but unreviewed code runs at each launch.

## Consequences

- First call: one npm download (about 17 MB) after agreement. Then the package is cached and
  `npx --offline` is enough.
- Without agreement, without Node 22, or without a network, the skill falls back to the native
  primitives with established support and their fallback, and says so.
- The catalog is not safe from an upstream error. A guide that contradicts a project rule is
  discarded, and the skill says so.
