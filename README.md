# antigravity-config — Antigravity ecosystem

A personal Antigravity configuration — skills, orchestrator agents, and conventions automating
development, security, infrastructure, data, design, and project-management workflows.

This repository is a best-effort port of a private AI coding-assistant configuration, adapted for
the Antigravity agentic IDE (Google/Gemini). See [`PORTING-NOTES.md`](PORTING-NOTES.md) for what is
ported and what is uncertain, and [`RENAME-MAP.md`](RENAME-MAP.md) for every renamed agent and
skill.

Single entry point: see `.agents/team-dev.md`.

Printable quick reference (A4, 5 pages — team-dev, ICT, standalone skills, built-in Claude Code
tooling, Product Owner): [docs/quick-reference.html](docs/quick-reference.html).

To contribute: [CONTRIBUTING.md](CONTRIBUTING.md) · Report a security issue:
[SECURITY.md](SECURITY.md) · License: [MIT](LICENSE) · Credits: [CREDITS.md](CREDITS.md)

---

## Structure

```text
antigravity-config/
├── AGENTS.md                # Global instructions: conventions, invocation rules
├── primer.md                # Permanent project context (purpose, counters, references)
├── hindsight.md             # Journal of lessons learned, dated entries
├── PORTING-NOTES.md         # What is ported from the source config, format uncertainties
├── RENAME-MAP.md            # Old name → new name, for every agent and skill
├── .agents/                 # Agents and skills, Antigravity-native layout
│   ├── <agent-name>.md      # Orchestrator agents
│   ├── skills/              # Skills, invoked by name
│   │   └── <skill-name>/SKILL.md
│   ├── router.json          # Skill Router priorities (see "Known limitations" in AGENTS.md)
│   └── SKILLS_INDEX.md      # Navigation map — every skill by type and scope
├── docs/adr/                # Architecture decisions, ported and translated
├── logs/                    # skill-selection.log — written by a logging hook (not versioned)
└── .gitignore                # Excludes credentials, sessions, runtime cache
```

> See [`AGENTS.md`](AGENTS.md) § "Known limitations" for which of the above mechanisms (hooks, the
> Skill Router, the `tools:` frontmatter key) have **no confirmed Antigravity support** and are
> carried over on a best-effort basis only.

---

## Orchestrator agents

Entry point via `team-dev` or direct invocation of a specific agent.

### Routing hierarchy

```text
Level 0 — team-dev (root)        → multi-domain or ambiguous requests
Level 1 — product-agent / architecture-agent  → product or technical direction
Level 2 — specialized skills     → implementation (laravel-developer, react-developer…)
Fallback — general-engineer      → no skill matches
```

For a clear single-domain request, invoke the Level 2 skill directly without going through
`team-dev`. See [`.agents/SKILLS_INDEX.md`](.agents/SKILLS_INDEX.md) to identify the right skill.

### Agent and skill catalog

The full, current list of agents and skills lives in `.agents/` and
[`.agents/SKILLS_INDEX.md`](.agents/SKILLS_INDEX.md) — this README does not duplicate it, to avoid
two lists drifting apart. [`RENAME-MAP.md`](RENAME-MAP.md) lists every agent and skill ported so far
with its old and new name.

> **Naming convention**: a persona agent is named after its **function**, never after a real
> person.

---

## `team-dev` modes

Short aliases are accepted in place of the long mode name.

```bash
# ─── Routing (no alias) ──────────────────────────────────────────────────────
team-dev --auto  <description>      # Smart routing via team-selector
team-dev --full  <description>      # Full lifecycle (automatic quality loop)
team-dev --audit [target]           # Post-dev multi-profile audit (read-only)
team-dev --bootstrap [description]  # Bootstrap kit (specs, backlog, data dictionary…)

# ─── Product · Architecture · Security ──────────────────────────────────────
team-dev --product       [description]  # Full product brief (product-agent)
team-dev --architecture  [target]       # C4 architecture + ADRs (architecture-agent)
team-dev --security      [target]       # OWASP audit + pentest (security-agent)
team-dev --compliance    [context]      # Regulatory compliance audit
team-dev --pr-review     [files]        # PR / code review

# ─── Development ─────────────────────────────────────────────────────────────
team-dev --backend        [target]        # Backend: Laravel 9+ / .NET 10+
team-dev --frontend       [target]        # Frontend: Angular / React
team-dev --mobile         [target]        # Mobile: Flutter / React Native
team-dev --infrastructure [description]   # Infra: Linux / Docker / K8s / network
team-dev --design         [description]   # UX/UI design & design system
team-dev --data           [description]   # Data Engineering + Science + BI
team-dev --integration    [description]   # REST/ESB/Kafka/EDI integration
team-dev --it-operations  [context]       # IT Ops — ITIL support, CMDB
team-dev --coordination   [objective]     # Agile coordination & management

# ─── Quality · Release · Docs ────────────────────────────────────────────────
team-dev --qa-lead      [target]        # Test plan + E2E
team-dev --sprint       [objective]     # Full sprint cycle
team-dev --release      [version]       # Release — changelog + security audit
team-dev --documentation [target]       # Documentation

# ─── Utilities (no alias) ────────────────────────────────────────────────────
team-dev --ask <skill> [context]    # Delegate directly to a skill
team-dev --onboarding               # Project onboarding guide
team-dev --deps                     # Dependency updates
```

---

## Installation

### 1. Point your Antigravity IDE at this configuration

See [`AGENTS.md`](AGENTS.md) for the expected `.agents/AGENTS.md` and `.agents/skills/` layout.
Clone this repository, then follow your Antigravity IDE's own documentation for loading a
project-local `.agents/` configuration — see [`PORTING-NOTES.md`](PORTING-NOTES.md) for the
uncertainty around exact Antigravity paths and behavior.

### 2. Recommended MCP servers

- **Context7** — up-to-date library documentation.
- **Sequential Thinking** — structured multi-step reasoning for architecture decisions and complex
  debugging.
- **Hugging Face (image/video)** — free image and video generation via Hugging Face Spaces, exposed
  as MCP tools.

### 3. Verify

Open the project in Antigravity and run a simple request through `team-dev --auto` (or your IDE's
equivalent invocation) to confirm the configuration loads.

### 4. Optional: Codex delegation (untested under Antigravity)

The skills `codex-delegate`, `codex-review`, `codex-explore` and `transfer` give small tasks and
second opinions to Codex (OpenAI). Codex runs inside WSL. You need a shell that can run `wsl.exe`
and Node.js 18 or later. Codex is optional: without it, the assistant does the work itself.

**Installing Codex is not enough. You must log in once with a ChatGPT account.** Turn on the
device-code login in ChatGPT first (*Settings → Security*), or the login fails. Type the code on the
web page, not in the terminal. Never copy `auth.json` from Windows to WSL. The six steps are in
[`.agents/skills/codex-bridge/SKILL.md`](.agents/skills/codex-bridge/SKILL.md). The code that you give
to Codex goes to OpenAI: each send needs your consent.

### 5. Optional: agent-desktop (desktop application driving)

The skill `desktop-ui` (explicit invocation only) drives native, Electron, and Chromium
applications through the accessibility tree of the OS. It uses the external CLI
[`agent-desktop`](https://github.com/vercel-labs/agent-desktop) (Apache-2.0). It is optional:
without it, nothing changes. It complements Playwright, which covers browsers.

```powershell
powershell -ExecutionPolicy Bypass -File .install.ps1 -WithAgentDesktop
# or by hand, pinned version:
npm install -g --allow-scripts=agent-desktop agent-desktop@1.4.0
```

- **Pinned version 1.4.0**, never `@latest`. The npm package ships the native binary with its
  SHA-256 checksums. The `postinstall` script checks them and links the executable (it downloads
  from GitHub only if the binary is missing). `--allow-scripts=agent-desktop` allows it for this
  one package.
- **Windows**: the binary is not signed. SmartScreen, the antivirus, or Smart App Control can
  block it. Check with `agent-desktop status` (permissions, supported surfaces).
- **Security**: the tool can click, type, read notifications, and close applications. Snapshots
  expose private content. The skill requires headless mode and the user's agreement for anything
  outside it.
- **MCP server** (`agent-desktop mcp`): **not enabled**. To enable it, the user must agree.
- The upstream sub-skill `jev-desktop` is not used: it needs an external API key.

### 6. Optional: archify (central nodes, loops, and diagrams from the code)

The skill `archify` (with the skill `code-cycles`) is called by `team-dev` (`--cycles`, `--audit`,
`--full`) and by `architecture-agent`. It is optional. Without it, `code-cycles` still analyzes PHP and
C# (Markdown report with a Mermaid diagram). Only the TypeScript analysis and the HTML rendering are
missing. Decision: [ADR 0082](docs/adr/0082-archify-and-code-cycles.md).

`install.ps1` and `install.sh` (phase 4g) make a partial clone of
[`bocal-pol/archify`](https://github.com/bocal-pol/archify) in `~/.claude/vendor/archify` (gitignored,
about 25 MB) at the pinned commit `fb0725dfe2e5d9d43155c09e78d1cc6f4ab2ac0f`. Then they run
`archify doctor`. You can run the script again safely. By hand:

```bash
git clone --filter=blob:none --sparse --no-checkout https://github.com/bocal-pol/archify ~/.claude/vendor/archify
git -C ~/.claude/vendor/archify sparse-checkout set archify
git -C ~/.claude/vendor/archify checkout -q fb0725dfe2e5d9d43155c09e78d1cc6f4ab2ac0f
ARCHIFY_UPDATE_CHECK_DISABLED=1 node ~/.claude/vendor/archify/archify/bin/archify.mjs doctor
```

- **Prerequisites**: Git and Node.js **18 or later**. No `npm install`: the dependencies are bundled.
- **Network**: by default, archify queries an update manifest on archify.si. **The skills always set
  `ARCHIFY_UPDATE_CHECK_DISABLED=1` and `ARCHIFY_UPDATE_NOTICE_DISABLED=1`.** The analysis and the
  rendering are local. The browser check uses Chrome or Chromium on the local loopback. Each project
  asks for your agreement before the first call (key `cli:archify` in `.agents/mcp-choices.json`).
- **Version bump**: read the diff of the fork, review the network surface, then change the commit in
  `.agents/skills/archify/SKILL.md`, in the two install scripts, and in ADR 0082.

### 7. Optional: TokenEconomizer (Claude Code plugin, not an Antigravity feature)

`install.ps1` and `install.sh` (phase 4k) clone
[`bocal-pol/TokenEconomizer`](https://github.com/bocal-pol/TokenEconomizer) (MIT) at a pinned commit
into `~/.claude/vendor/TokenEconomizer` (gitignored), then try `claude plugin marketplace add` /
`claude plugin install`. This is a **Claude Code CLI plugin**: it has no Antigravity equivalent and
no effect inside this IDE, so there is no corresponding behavior note in `AGENTS.md` — see
[`PORTING-NOTES.md`](PORTING-NOTES.md), 2026-12-30 entry. The script steps are kept only for a
machine where both tools are installed side by side.

```bash
git clone https://github.com/bocal-pol/TokenEconomizer ~/.claude/vendor/TokenEconomizer
git -C ~/.claude/vendor/TokenEconomizer -c advice.detachedHead=false checkout -q 7cdeb264383e9600445b1d86a6d5a4304a540ead
claude plugin marketplace add ~/.claude/vendor/TokenEconomizer
claude plugin install tokeneconomizer@tokeneconomizer
```

**Version bump**: change the commit above, in `install.ps1` and `install.sh` (phase 4k).

---

## Conventions — where they are written

This README **describes** the ecosystem; it does not legislate. Rules have a single source, to
avoid two versions to resynchronize by hand.

| Topic | Single source |
| --- | --- |
| Security modes `safe` / `dev` / `audit` | [`AGENTS.md`](AGENTS.md) § Security modes |
| Git workflow, protected branches, Conventional Commits | [`AGENTS.md`](AGENTS.md) § Git workflow — and [`CONTRIBUTING.md`](CONTRIBUTING.md) to contribute here |
| Required skill frontmatter, model tiers, paths, grep exclusions | [`AGENTS.md`](AGENTS.md) § Skill conventions |
| Skill Router priorities by domain | [`.agents/router.json`](.agents/router.json) |
| Product rules (SaveMe, Sidebar, Lazy Principle…) | [`PRODUCT-RULES.md`](PRODUCT-RULES.md) |
| Architecture decisions and their rationale | [`docs/adr/`](docs/adr/README.md) |
| Format uncertainties specific to Antigravity | [`PORTING-NOTES.md`](PORTING-NOTES.md) |

---

## Cross-session memory

An AI assistant can accumulate durable rules, corrections, and preferences in a project-local
memory folder, indexed by a `MEMORY.md`. This is handled by the IDE/harness at startup, not by a
directive in this repository.

**This folder is not versioned** — it contains personal preferences and project state. A fresh
clone therefore starts with empty memory, by design.
