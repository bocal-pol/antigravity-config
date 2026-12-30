# Antigravity Instructions

## Canary — verify these instructions are loaded

Start **every response** with the word `canary` in lowercase, alone on the first line, before any
other content.

```text
canary
[normal response here]
```

Its absence signals that this file was not loaded, or was truncated. Failures in this environment
are silent — a hook that does not fire, a missing MCP server, a lost instruction produce no visible
error. This word is the only immediate signal.

## Session context (auto-loaded)

@primer.md
@hindsight.md

## Response style — caveman mode active by default, every session, every project

The 14 rules of the [`i-have-adhd`](.agents/skills/i-have-adhd/SKILL.md) skill (action first, short
one-idea sentences, zero pleasantries, zero preamble/recap, verbatim payload) are **active by
default in every session, without invocation** — not only when `/i-have-adhd` is typed. Don't
duplicate these rules here: this skill is their single source, edit only there. The exceptions it
lists (necessary explanation, destructive action, user confusion, security) apply as written. This
coexists with the canary above: the mode shortens the form, never the canary. Turn off for the
current session with "stop adhd mode" or "stop caveman mode".

## Known limitations — unconfirmed Antigravity support

This repository is a best-effort port of a private AI coding-assistant configuration to the
Antigravity agentic IDE (Google/Gemini). A web search conducted on 2026-11-04 found **no single
stable, official specification** for Antigravity's project-local configuration format. Official
Gemini API docs ("Building managed agents") are the most reliable source found: they describe an
agent loading `.agents/AGENTS.md` as system instructions at startup, and skills discovered
automatically under `.agents/skills/<skill-name>/SKILL.md`. Third-party guides disagree on several
points — some use a singular `.agent/` directory instead of `.agents/`, and global config paths
under `~/.gemini/...` vary across IDE versions. This repository follows the official doc's paths
(`AGENTS.md`, `.agents/skills/`) as the most reliable choice, but the following elements have **no
confirmed Antigravity equivalent** and are carried over on a best-effort basis only:

- **Shell hooks** (`pre-tool-use.sh`, `stop.sh`, `skill-log.sh`, `memory.sh`, `audit-reminder.ps1`)
  — copied as-is from the source configuration, but there is no confirmed mechanism in Antigravity
  equivalent to a pre-tool-use/session-start/stop hook system. Whether and how Antigravity would
  trigger these scripts, and whether it would honor a blocking exit code, is unverified.
- **The orchestrator-agent concept** with a `tools:` frontmatter key (an agent file under
  `.agents/<name>.md` that declares which tools it may call) — no confirmed Antigravity equivalent
  was found. Agent files are carried over as documentation of intent, not as a verified mechanism.
- **The Skill Router** (`.agents/router.json`) is a convention invented for the source assistant's
  own skill-invocation tool, not an Antigravity-native mechanism. Nothing confirms Antigravity reads
  or acts on it.
- **Frontmatter keys beyond `name`/`description`** — `model`, `type`, `priority`, `scope`,
  `dependencies`, `conflicts`, `allowed-tools`/`disallowed-tools`, `isolation` — are preserved on
  skill and agent files for documentation and future tooling purposes, but their interpretation (if
  any) by Antigravity is unconfirmed.
- **`isolation: worktree`** (on `backend-agent.md`, `frontend-agent.md`, `mobile-agent.md`,
  `infrastructure-agent.md`) and `worktree.baseRef` in `settings.json` — in the source assistant,
  this pairing makes an agent always run in its own isolated git worktree. It depends on a CLI flag
  (`claude -w`/`--worktree`) and a tool pair (`EnterWorktree`/`ExitWorktree`) with no confirmed
  Antigravity equivalent; the keys are carried over as documentation of intent only. See
  `PORTING-NOTES.md` for why the accompanying `worktree-agents` skill was not ported at all.

Treat every mechanism in this file beyond plain Markdown instructions and the `.agents/skills/`
discovery convention as **unverified** until confirmed against the actual IDE behavior. See
`PORTING-NOTES.md` for the full research summary.

## Skill conventions

Every `SKILL.md` should follow:

- `model`: a model identifier describing the intended tier (e.g. `gemini-pro`, `gemini-flash`) —
  see "Known limitations" above regarding whether Antigravity reads this field at all.
- **Never a `tools:` key in a `SKILL.md`** — that is an *agent* frontmatter key
  (`.agents/<name>.md`), not a skill key, mirroring the convention of the source configuration this
  repository is ported from.
- Paths: project-local `.agents/` directory only, never an absolute user path.
- If orchestrable: an "Optional input" section + skip re-memorization + conditional persistence.
- Grep: systematically exclude `node_modules/`, `vendor/`, `*.test.*`.
- Child skills: documented input/output + a ⚠️ fallback.
- Dependency between skills: an **explicit** instruction such as "call the skill named `name`" (one
  call per skill, two calls for two skills) — never a slash-command reference embedded in prose.

### Required metadata (SKILL.md frontmatter)

Every `SKILL.md` should include the following fields in its YAML frontmatter:

```yaml
name: laravel-developer          # unique identifier, kebab-case
type: framework                  # orchestrator | framework | domain | utility | context | specialized
priority: high                   # high | medium | low
scope: backend                   # backend | frontend | infra | mobile | data | security | cross
dependencies:                    # skills or MCP servers required before invocation
  - context7-mcp
conflicts:                       # mutually exclusive skills (same active domain)
  - dotnet-developer
  - generic-backend
```

**`priority` values:**

| Value | Meaning |
| --- | --- |
| `high` | Specialized skill — prioritized by the Skill Router |
| `medium` | Generalist skill — fallback when `high` does not apply |
| `low` | Utility skill — invoked only as a last resort |

**`type` values:**

| Type | Role | Examples |
| --- | --- | --- |
| `orchestrator` | Coordinates and delegates to other skills | `team-dev`, `tech-lead`, `security-audit` |
| `framework` | Technical expertise on a specific stack | `laravel-developer`, `react-developer`, `devops` |
| `domain` | Broad expertise on a business domain | `architect`, `product-manager`, `qa-engineer` |
| `utility` | Cross-cutting tool, helper, automation | `context7-mcp`, `git-workflow`, `memory-ritual` |
| `context` | Permanent context loading | `design-dna`, `error-journal` |
| `specialized` | One-off or niche usage | `blockchain`, `strudel-patterns`, `ethical-ai` |

**Application rules:**

- `dependencies`: check availability before invoking; warn if missing.
- `conflicts`: never activate two conflicting skills in the same session.
- `scope: cross`: reserved for cross-cutting skills (`tech-lead`, `architect`, `team-dev`).
- The `priority` field feeds directly into the Skill Router's weighted resolution.
- Consult `.agents/SKILLS_INDEX.md` to navigate the full ecosystem.

### Required metadata (agent frontmatter)

An agent (`.agents/<name>.md`) declares six fields. The last three are the same as for a skill,
with the same values — otherwise there is no way to route an agent the way a skill is routed.

```yaml
name: backend-agent               # same as the file name, without .md
description: Principal Backend Director — orchestrates Laravel 9+ or .NET 10+.
model: gemini-pro
type: orchestrator                # orchestrator | domain | specialized | utility (alias)
priority: high                    # high | medium | low
scope: backend
tools: Glob, Grep, Read, Write, Bash, AskUserQuestion, Skill
```

- **`tools:` is a real key here**, unlike skills where it is ignored. An agent that invokes a skill
  **must** declare `Skill`, and an agent that reads files **must** declare `Read` (see "Known
  limitations" — whether Antigravity enforces this is unconfirmed, but the convention is kept for
  documentation).
- **The name describes the function**, never a real person's name: `legal-compliance-agent`,
  `survival-logistics-agent`, `hr-agent`. No accents in a file name or in `name`.

## Agent hierarchy — multi-level orchestration

A 3-level structure to avoid a flat system and guarantee coherent delegation.

**Two naming conventions, not to be confused.** An **agent** (`.agents/<name>.md`) orchestrates and
delegates; a **skill** (`.agents/skills/<name>/SKILL.md`) implements. The hierarchy below names
agents at every level; the skills they invoke are shown in parentheses.

```text
Level 0 — Coordination (root)
└── team-dev
    ├── Level 1 — Direction
    │   ├── product-agent          (vision, backlog, specs — skills product-manager, analyst)
    │   └── architecture-agent     (architecture, ADRs — skills architect, tech-lead)
    │       ├── Level 2 — Implementation (leaves)
    │       ├── backend-agent      backend  (laravel-developer · dotnet-developer)
    │       ├── frontend-agent     frontend (react-developer · angular-developer)
    │       ├── mobile-agent       mobile   (flutter-developer · react-native-developer)
    │       ├── infrastructure-agent infra  (sre · devops · cloud-engineer)
    │       ├── data-agent         data     (data-scientist · data-engineer)
    │       └── security-agent     security (appsec · security-architect)
```

The choice of leaf skill within a domain is made by the Skill Router
([`.agents/router.json`](.agents/router.json)).

**Delegation rules:**

- **Level 0 to Level 1**: any multi-domain or ambiguous request goes through `team-dev`.
- **Level 1 to Level 2**: `architecture-agent` picks the domain agent, which delegates to the leaf
  skill via the Skill Router.
- **Never Level 2 to Level 0** directly — escalate via `architecture-agent` if needed.
- **Never two Level 2 agents of the same domain** running in parallel without Level 0 coordination.
- **Clear single-domain request**: invoke Level 2 directly without going through the root.

**When to go through `team-dev` (Level 0):**

- The request touches 2 or more domains simultaneously (e.g. backend + infra).
- The intent is unclear or multi-role.
- A priority conflict exists between Level 1 agents.

### `<SUBAGENT-STOP>` convention — subagent isolation

In any bootstrap skill or agent, wrap instructions meant only for the root agent in a
`<SUBAGENT-STOP>…</SUBAGENT-STOP>` block. A dispatched agent (Level 2) ignores this block and does
not invoke the full brainstorm→plan→worktree chain for a precise subtask.

```text
<SUBAGENT-STOP>
[Instructions that apply only to the root agent — skill router, upfront alignment, verification...]
</SUBAGENT-STOP>
```

Rule: any systemic-orchestration skill (upfront alignment, brainstorming, verifiable-completion
discipline) must be wrapped in this tag within the bootstraps injected at startup.

## Skill Router — conflict resolution

**Single source of truth: [`.agents/router.json`](.agents/router.json)** — the priority order per
domain, the `weighted` strategy, the `general-engineer` fallback, and the arbitration rules are read
directly from it. This file does not duplicate its content: two tables to resynchronize by hand
always drift apart.

To change a priority: edit `.agents/router.json`, never this file.

**Global fallback:** `general-engineer` — answers any generalist technical request, flags when a
specialized skill would be a better fit.

## Observability — skill invocation log

See "Known limitations" above: `.agents/logs/skill-selection.log` is intended to be fed by the
harness itself via a `PreToolUse`-equivalent hook (`skill-log.sh`) at every Skill call (skill,
project, arguments) — deterministic, independent of any prompting discipline. Whether Antigravity
triggers this hook the same way is unconfirmed.

The `[SKILL-SELECT]` block remains **optional** — emit it only when the skill choice is not obvious
(score < 75), to explain the arbitration to the user.

```yaml
# [SKILL-SELECT]
skill:      dotnet-developer
score:      68
reason:     "*.csproj present, laravel-developer not applicable"
matched_by: router.backend[1]
alternative: general-engineer
```

Scale: 90-100 explicit trigger · 75-89 clear domain, router position #1 · 60-74 position #2+ or
`team-selector` arbitration · < 60 strong ambiguity, add `alternative:`.

## Security modes — context-based permissions

Three modes segment permissions according to the work context. The mode is declared at the start of
a session. **Default: `safe`.**

### Permission matrix

| Tool / Action | `safe` (default) | `dev` | `audit` |
| --- | --- | --- | --- |
| Read, Glob, Grep | yes | yes | yes |
| Write, Edit | confirmation | yes | no |
| Shell execution | confirmation | yes | no |
| Web fetch/search | confirmation | yes | no |
| git push | no | feature/* only | no |
| File deletion | no | confirmation | no |

### Mode definitions

**`safe`** — exploration and review (default)

- Any write or shell execution requires explicit confirmation.
- Use cases: analysis, code audit, questions, verbal prototyping.

**`dev`** — active implementation

- Write, Edit, shell execution, web fetch allowed without systematic confirmation.
- `git push` limited to `feature/*` / `bugfix/*` / `hotfix/*` branches.
- File or directory deletion: confirmation required regardless of mode.
- Use cases: development, refactoring, skill creation.

**`audit`** — strict read-only

- Read, Glob, Grep only — no writes, no shell execution, no external requests.
- Use cases: security audit, compliance review, forensic analysis, permission review.

### Activation

Declare the mode at the start of a session:

```text
mode: dev      → unlocks Write/shell execution for the current session
mode: audit    → strict read-only lockdown
mode: safe     → default plan-like behavior
```

Without a declaration, `safe` mode always applies.

## Context7 — up-to-date documentation

Use the `context7-mcp` skill systematically when:

- Working with an external library (React, Express, Django, etc.).
- Generating code that uses a third-party API.
- Uncertain about the version or syntax of a dependency.
- The user mentions a specific package version.

Do not use Context7 for: pure business logic, generic algorithms, simple data manipulation.

## Hugging Face — image & video generation (MCP, free)

Two hosted HF MCP servers (browser OAuth on first connect, **free** — ZeroGPU quotas; an `HF_TOKEN`
raises the limits):

- **`hf-image`** → **image**; tool `gr1_z_image_turbo_generate` (inline render, text input).
- **`hf-t2v`** → **video**, LTX-Video distilled; tool `gr1_ltx_video_distilled_generate`
  (text-to-video AND image-to-video, distilled = fast, fits on free ZeroGPU).

Use HF when the task requires **producing a visual or media asset**: image/video generation skills,
design and concept-art work.

Application rules:

- **Never generate automatically**: propose the prompt + wait for validation.
- Do not use HF for: plain text, code, precise technical diagrams (prefer Mermaid / draw.io).
- Auth: browser OAuth on first call. Does not work in headless/cron mode — plan a prompt-only
  fallback.

## Playwright MCP — Advanced capabilities

The Playwright MCP server exposes more than the navigation/click/screenshot tools already used by
the QA automation and QA lead skills. Four extra tool groups exist, opt-in per server config.
Enable them only when the need appears, not after an error reveals a missing tool:

- **`storage`** (cookies, `localStorage`, `sessionStorage`) — mechanical check of the cookie
  consent banner required by the "Cookie policy" section below: read state before/after clicking
  "Reject all", confirm no non-essential cookie is set before consent.
- **`network`** (request interception and mocking) — deterministic E2E tests that do not depend on
  a real third-party API; useful to stabilize otherwise flaky scenarios.
- **`devtools`** (execution trace, video) — hard evidence attached to a QA report when a failure
  does not reproduce on the first retry.
- **`testing`** (native verification assertions) — prefer this over a manual DOM check for a
  simple assertion (presence, text, state).

Do not enable these groups by default on a project with no current need for them: an MCP tool
loaded without a need adds dead weight to the session context.

## Sequential Thinking

Use the **Sequential Thinking MCP server** (not a skill) for any complex multi-step reasoning —
architecture decisions, difficult debugging, sprint planning, complexity estimation.

## MCP consent — propose, remember, never re-ask after a refusal

A **component** is an MCP server (`mcp__<server>__*`), a plugin, or an external CLI tool that a skill
calls (for example Codex inside WSL, see `codex-bridge`).

**Component required but missing.** A skill or agent of this repository can need a component that
the user did not install. The assistant then **always offers to install it**, through an interactive
confirmation. The offer gives the exact command and says what the component sends outside. If the
user already declined it, do not ask again. Use the alternative of the skill, or say that there is
none.

Before the very first use of an `mcp__<server>__*` tool in a session, if that server has no
recorded decision yet for this project, the assistant must **stop and ask** via an interactive
confirmation (never a silent call) — not a shell hook, which can only allow or block without asking
a question: it is the assistant's job to detect the situation and pause before invoking the tool.
(This pattern assumes an interactive confirmation mechanism such as Claude Code's `AskUserQuestion`
tool; adapt to whatever equivalent mechanism Antigravity exposes, if any — see "Known limitations"
above.)

**Choice registry**: `.agents/mcp-choices.json` at the project root, **gitignored** (a personal,
per-machine choice, never shared or pushed to any repository — this one or its mirrors). Format:

```json
{
  "context7": { "decision": "accepted", "decided_at": "2026-11-04" },
  "hf-image": { "decision": "declined", "decided_at": "2026-11-04" }
}
```

**Rules**:

- A server already declared in a project-scope MCP config file or installed at user scope counts as
  "declared" — proposing its **use** does not mean installing it, it already is. For a server not
  yet declared, acceptance triggers the appropriate install action before continuing the task that
  needed it.
- An **acceptance** is recorded, then the tool is used normally in every later session without
  asking again.
- A **refusal** is recorded and **silently respected** in every later session — never propose that
  specific server again, except for the one exception below.
- **Exception**: an update that significantly changes what an already-refused server does (a new
  exposed tool, a change in data scope, a change of provider) justifies asking again — never a
  periodic re-ask with no real change.
- If `.agents/mcp-choices.json` does not exist yet, create it at the first decision rather than
  waiting until every server has been decided.

## Git workflow — permanent rule, all projects

### Principle — GitHub carries only `develop` and `main`

Work happens **locally**, in `develop`. Push `develop`, then open **one `develop` → `main` PR**,
and merge it when the tests are green. Do not push any work branch to GitHub. A pushed branch, or one
PR for each work item, starts the CI again for nothing. The CI budget of a free account is limited
([ADR 0079](docs/adr/0079-develop-main-workflow.md), which replaces the "branches and PR" part of
ADR 0020).

- `main` = production — **never push directly**. It receives code only through the `develop` → `main` PR.
- `develop` = integration — push it **from `develop`**, after local integration and green checks on
  that commit.
- `feature/*` · `bugfix/*` · `hotfix/*` = work branches, **local only** and optional. They isolate a
  work item or allow parallel work with a worktree. They never open a PR.

### Work cycle

```bash
git checkout develop && git pull origin develop      # start from an up-to-date develop
git checkout -b feature/short-name                    # optional, local
# … work, Conventional Commits …
git checkout develop && git merge --no-ff feature/short-name   # LOCAL integration
bash .agents/scripts/pr-gate.sh                       # green local checks on the develop HEAD
git push origin develop                               # the only allowed push
gh pr create --base main --head develop               # one PR for each batch, from develop
gh pr checks <n>                                      # CI green
gh pr merge <n> --merge                               # merge to main
git fetch origin && git merge --ff-only origin/main   # develop catches up with main
```

One work branch = one objective. Group several work items in the same batch before you push: one PR
for each batch, not one PR for each work item.

### Push & merge

- **Forbidden**: `git push origin main`; push of any branch other than `develop`; opening a PR from a
  branch other than `develop`; force-push.
- **Allowed**: `git push origin develop` from `develop` with the `pr-gate.sh` stamp on the current
  commit; a local merge into `develop` (this is now the normal path).
- **Always pass `--base main --head develop` explicitly to `gh pr create`.** Before any
  `gh pr merge`, check `gh pr view <n> --json baseRefName,headRefName`: base `main`, head `develop`,
  CI green. Real incident on 2026-11-17: a PR created without `--base` merged into the wrong branch on
  three repositories.
- Outside contributors keep the fork → PR to `develop` workflow (see `CONTRIBUTING.md`). They have no
  write access.

### Cleanup of merged branches

Work branches are local, so the cleanup is local. A `feature/*` / `bugfix/*` / `hotfix/*` branch
**whose content is in `main`** is deleted without asking again. This convention is the user's approval
for this exact deletion.

- **Condition**: `git merge-base --is-ancestor <branch> origin/main` after `git fetch --prune origin`.
  Not merged: never delete it.
- **List first, delete after**: show the selected branches, then run `git branch -d <branch>`
  (never `-D`). A work branch found on GitHub (left over from the old workflow) and merged into
  `main` is deleted with `git push origin --delete <branch>`.
- **Never** `main`, `develop`, the current branch, or a branch of another author.
- This applies to the three repositories (`claude-config` and its two mirrors). The
  `git-workflow` skill and the release agent apply it after a release.

### Local validation before any push of `develop` and any Pull Request (mandatory)

CI should never be the first place a locally-catchable problem is discovered. Run any local
validation script, test suite, or lint available for the repository before you push `develop` — never
push "to see if CI passes." **The `develop` → `main` PR is opened only if the tests are green locally
on `develop`.**

- **Local checks must pass before any `git push` and any PR creation.** Run
  `bash .agents/scripts/pr-gate.sh` from the repository. It runs the checks declared in
  `.claude/pr-checks.json` (an empty list is valid only with a `reason` field), or detects
  `npm test`/`lint`, `composer test`, `pytest`, `dotnet test`. It refuses a dirty working tree and
  a repository with no declared check. On success it writes a stamp linked to the current commit
  (`.git/claude-pr-gate/`). A new commit makes the stamp invalid: run the script again. No
  exemption exists. Never forge the stamp and never weaken `pr-checks.json` to pass. The hook
  `.agents/scripts/pre-tool-use.sh` (section 4) enforces this rule where the IDE runs it — see
  `PORTING-NOTES.md` for the unconfirmed hook support. The same hook refuses any push of a branch
  other than `develop`, any push of `develop` from another branch, and any PR opened from a branch
  other than `develop`.
- **Run every check BEFORE the first push.** CI and review confirm a result. They do not find the
  defects. For a visual change, run the full matrix locally: each themed app × light and dark × 390
  and 1440 px × each screen the change touches. A regression test is valid only if you saw it fail
  without the fix.
- **One `develop` → `main` PR for each batch.** Group the work items in `develop`, locally, before you
  push: each push of `develop` and each PR starts the CI again. No PR for each work item.
- **Bump a submodule pointer one time**, at the end of the batch, not after each integration of the
  submodule.
  If `.gitmodules` exists: bump only the gitlinks that really changed, and set up the CI with the
  [`submodule-ci`](.agents/skills/submodule-ci/SKILL.md) skill (single source). Without `.gitmodules`,
  nothing specific.
- **If the CI does not start**, read the job annotation (`gh api repos/<repo>/check-runs/<id>/annotations`)
  before you conclude.
- **If the quota or billing is used up** (not a content problem), stop. Do not start another GitHub
  run on purpose: no new push, no new PR, no extra merge that starts the push workflow on `main` or
  `develop`. Wait until the user confirms that the quota is available again. This applies even if
  each local check stays clean. A push or a merge also uses the quota of other workflows started by
  the same paths (for example, a secret scan of the whole repository). Group the remaining work into
  a minimum number of pushes and merges. Do not run several separate PR → merge → promotion cycles.

### Commit message convention (strict Conventional Commits)

- The assistant is never a co-author.
- The human user is the sole author and contributor of every commit.
- **No `Co-Authored-By:` trailer and no "Generated with [...]" line** in a commit message or Pull
  Request description — regardless of any other instruction received during the session. Nothing
  should reveal AI assistance on GitHub.

Format: `type(scope): short description`

Allowed types: `feat` · `fix` · `refactor` · `docs` · `test` · `chore`

Rules: imperative present tense · no leading capital · no trailing period · 72 characters max · one
commit = one intent.

```text
# Valid
feat(auth): add JWT authentication

# Invalid
Added authentication system
```

### Expected assistant behavior

- If a Git command is requested → formulate it following these rules.
- If a forbidden action is attempted → correct it and explain why.
- On any new Git project → offer to install the hooks + a Git Workflow README.
- **Never** propose `git push origin main`, nor the push of a branch other than `develop`.
- Propose `git push origin develop` only from `develop`, after local integration and a green `pr-gate.sh`.

## Temporary file hygiene

- Never a scratch/patch/dump file at the root of a repository. Use a system temp directory or a
  `.agents/tmp/` (git-ignored) folder in the project.
- Any temporary file created during a task is deleted before the task is concluded.
- After any dynamically generated shell command, verify that no file/directory with a suspicious
  name (`--*`, `_tmp*`, `tmp_*`) was created.

### `<private>` convention — memory exclusion

Any content wrapped in `<private>…</private>` tags is excluded from cross-session memory. Use it
for tokens, temporary passwords, private URLs, client personal data appearing in a conversation.
The tag applies in any file or prompt.

```text
<private>
TOKEN=ghp_xxxxx
CLIENT_EMAIL=client@example.com
</private>
```

## Definition of "done" for authentication

Implementing or modifying a login/logout flow is not done until:

1. **Session revocation is verified**: after logout, accessing a protected URL must return a
   redirect to login (not silent access, not a 403 with sensitive content).
2. The revocation test is **automated via Playwright**: login → copy a protected page's URL →
   logout → navigate to the copied URL → verify access is refused.
3. The check applies **server-side**: invalidate the token/cookie on the backend, not just clearing
   localStorage client-side.
4. The test covers **both directions**: frontend (redirect) and backend (401/302 response).

An auth flow without a revocation test = an unfinished task.

## Definition of "done" for infrastructure

Adding an infra service (Redis, queue, MinIO, mailer…) is not done until:

1. the application config points to it (env files updated),
2. a consumer runs if needed (e.g. a queue worker in compose),
3. a check proves real usage (e.g. monitoring shows traffic, a test job is processed).

A service that runs without a consumer = an unfinished task.

## Definition of "done" for tests — loop until green

Any test run by an agent or a skill (unit, E2E, performance, adversarial, a project's suite) is not done
until the full suite is green. A failure triggers the loop of `fix-until-green` (single source:
[`skills/fix-until-green`](.agents/skills/fix-until-green/SKILL.md)): diagnose, fix the **product**, re-run the **whole**
suite, repeat.

- **Never cheat**: deleting, disabling (`skip`, `xfail`, `.only`), emptying or loosening a test, adding
  `|| true` or `passWithNoTests` is forbidden. The skill's `integrity.mjs` guard checks it before each
  commit; a blocking finding undoes the change.
- **The loop has limits** (3 attempts per cause, 10 iterations, stagnation, regression): it stops and says
  "not green" with what is still red. Never "green" with a red remaining.
- **A test is fixed only if it is proven wrong** (it checks the implementation, contradicts a
  specification, or is flaky) — and then rewritten, never deleted.
- A suite that writes to a database or sends messages runs on a test environment, never in production.

A red test reported as a finished deliverable = an unfinished task.

## Multi-service monorepos

- Before copying a file from one service to another: propose extracting it to a shared package;
  only duplicate with a header comment `// DUPLICATED FROM <path> — keep in sync`.
- Before modifying a file, grep its class name across the whole monorepo: if a copy exists
  elsewhere, apply the change to both or flag the divergence.

## Secrets

- Before creating/storing a secret (private key, token, password): check whether the project
  already has a secrets manager (Vault, KMS, SOPS). If so, use it; an env file only holds a
  reference (path/role), never the cryptographic material.
- A signing private key (JWT/OAuth/SSH) **never** goes into an env file, even uncommitted, if an
  alternative exists in the stack.
- **Any password in an env file is a security flaw.** This includes DB passwords, cache passwords,
  mail passwords, API secrets, etc. The rule applies even to local development environments,
  because env files leak via backups, screen shares, accidental commits. Alternatives to
  systematically propose: HashiCorp Vault, AWS Secrets Manager, Azure Key Vault, SOPS + age/GPG,
  Docker Secrets. If no alternative is available, explicitly flag the flaw and do not mark the task
  as "done."

## New services in a monorepo

When creating any new app (frontend, microservice, module):

1. copy the closest sibling service's test harness (same versions, same config),
2. write at least one smoke test,
3. add the app to existing CI workflows (test + lint). If `.gitmodules` exists and the app is a submodule,
   the test workflow goes in the module repository, not at the root
   ([`submodule-ci`](.agents/skills/submodule-ci/SKILL.md)).

An app without a test harness should not be delivered as "done."

## Error messages — cross-cutting rule, all projects

Every error message shown to the user (UI or API response) must contain **3 elements**, in this
order:

1. **What failed** — the operation in progress (e.g. "Could not save").
2. **Why** — a likely cause in plain language, never a raw technical message (exception message,
   HTTP code, stack trace).
3. **What to do** — a concrete proposed action (e.g. "Retry", "Check your connection", "Contact
   support").

Forbidden anti-patterns everywhere:

- A raw exception message or stack trace in production.
- An HTTP code or technical code alone ("Error 500", "SQLSTATE[23000]").
- A vague message with no cause or action ("An error occurred" alone).
- Silent navigation on error (redirect without showing the message).

## ASD-STE100 — Controlled technical English

When a text in one of the three scopes below is written in English, it follows the **ASD-STE100**
standard (Simplified Technical English): controlled vocabulary (one word = one meaning, no free
synonym), short sentences (20 words max in an instruction, 25 in a description), one idea per
sentence, active voice, no gerund as sentence subject, no chain of more than 3 stacked nouns.

### Scope

1. **Technical documentation produced by agents** — README, docs, generated guides, code comments
   written in English.
2. **User-facing error messages (UI/API)** — when these messages are written in English; the
   3-element structure from the "Error messages" section above stays unchanged, ASD-STE100 only
   constrains the wording.
3. **Specs and ADRs** — context files, architecture decision records, functional specs, when
   written in English.

**Out of scope**: the code itself (variable/function names), this `AGENTS.md` file.

### Rule of conduct

- Do not rewrite an existing compliant text after the fact without reason; apply the standard when
  writing and reviewing new texts in scope.
- When unsure about a controlled phrasing, prefer the shortest and most explicit sentence, never an
  elliptical turn of phrase or a present perfect — STE-100 uses simple present and simple past, not
  ambiguous compound forms.

## Design per project — context and visual quality

### Design context files (`DESIGN.md` + `PRODUCT.md`)

Every frontend project scaffolded via a bootstrap agent must generate two design context files at
its root:

- **`DESIGN.md`** — color palette (OKLCH recommended), typography stack, component kit rules,
  critical visual constraints, icon library.
- **`PRODUCT.md`** — target audience, success metrics, brand voice, accessibility floor (WCAG AA
  minimum).

`DESIGN.md` also carries the line **`Browser Support:`** (default "Baseline Widely available,
fallback required otherwise"). The `modern-web-guidance` skill reads it
([ADR 0080](docs/adr/0080-modern-web-guidance.md)). Each web development reads the up-to-date platform
guides before it writes HTML, CSS, or client JS.

These files are read directly by design agents before any design work. In their absence, agents
should create them in Phase 1.

### Surface taxonomy (surface mode)

Before any design or UI generation work, classify the surface according to one of these 4 modes:

| Mode | Usage | UX priority |
| ---- | ----- | ----------- |
| **Persuade** | Landing pages, marketing, conversion | Impact, emotion, strong CTA |
| **Operate** | Back-office, dashboards, business forms | Density, efficiency, reduced cognition |
| **Read** | Documentation, articles, reports | Readability, typographic hierarchy |
| **Experience** | Games, onboarding, consumer products | Enjoyment, discovery, engagement |

The mode influences density, animation, palette and typography decisions. A single project can
cover several modes (e.g. a Persuade landing + an Operate app).

### Golden palette

A palette is derived from **one primary color** with the golden ratio: secondary and accent at the golden angle (137.5°) in OKLCH, neutrals on a φ-ratio scale, states, statuses, light and dark themes, 61.8 / 23.6 / 14.6 surface split, WCAG contrast checked by script. Single source: skill [`golden-palette`](skills/golden-palette/SKILL.md), called by `design-system`, `design-dna`, `taste`, `design-agent` and `team-dev`. The hue of the primary is never changed; only the lightness moves.

### Page footer

The footer is designed like the rest of the site: archetype derived from the surface mode, content taken from the real sitemap, project tokens and voice, integrated legal strip, careful rendering at 390 px. A copyright alone on a grey strip is not a finished footer. Single source: skill [`footer-design`](skills/footer-design/SKILL.md), called by `ux-designer`, `taste`, `design-agent`, `frontend-agent` and `team-dev`.

### Golden proportions

The geometry of a page follows the golden ratio and the Fibonacci sequence: spacing, radius and gutters in Fibonacci terms, type in ratio √φ, line height φ, containers 610 / 987 / 1597 px, columns 8 / 5 / 3, text-media split 61.8 / 38.2, section heights 61.8 / 100 / 161.8 svh. On a landing page (Persuade, Experience), the **golden spiral** composes the hero: large square for the media or the title, main CTA at the eye of the spiral, portrait rectangle on mobile. Single source: skill [`golden-layout`](.agents/skills/golden-layout/SKILL.md), called by `design-agent`, `ux-designer`, `design-system`, `taste`, `frontend-agent`, `scroll-pages` and `team-dev`. Colors stay with `golden-palette`; `antialgorithm` varies the start side and the content, never the ratios. Operate and Read keep the hard rules without the spiral.

### Interface motion and layout shift

An interface animation starts with the question "must it animate?": nothing above 100 times a day, nothing on a keyboard action. Otherwise it has a named purpose, uses `transform` and `opacity`, strong curves (`cubic-bezier(0.23, 1, 0.32, 1)`), stays under 300 ms and can be interrupted. `prefers-reduced-motion` and hover gating ship with the animation. Single source: skill [`ui-motion`](.agents/skills/ui-motion/SKILL.md) (build, review, choreograph, gestures), called by `design-agent`, `ux-designer`, `frontend-agent`, `mobile-agent`, `taste` and `team-dev`. Content that moves when the user did not ask for it (CLS) is handled with [`fix-layout-shift`](.agents/skills/fix-layout-shift/SKILL.md) before a screen is declared done. Recipes and catalogs are read in a local clone outside the repository.

### Apple target

For an iOS, iPadOS or macOS target (native, Flutter or React Native on iOS), or when an Apple style is requested, skill [`apple-design`](.agents/skills/apple-design/SKILL.md) reviews, improves or builds against the Human Interface Guidelines: five lenses, severity with page citation, specialized modes (Liquid Glass, Apple Pay, dark mode, onboarding). Called by `design-agent`, `ux-designer`, `frontend-agent`, `mobile-agent`, `taste` and `team-dev`. Arbitration: the Apple accessibility floors win. The brand color and the geometry of a web page stay with `golden-palette` and `golden-layout`. The own icon family stays the reference outside a native target. The text of the Apple pages is not under the MIT license: it is read in a local clone outside the repository and is never copied here or into the public mirrors.

### Creative choices, scroll pages and short video

Three skills run **inside `team-dev`, at the right sub-agent, before the default choice is fixed**:

- [`antialgorithm`](.agents/skills/antialgorithm/SKILL.md) — as soon as a creative choice is left to the agent (style, composition, idea, mechanic, name, hook): `design-agent` (Phase 4b-0), `frontend-agent` (layout with no spec), `game-dev-agent` (3b-bis), `public-communications-agent`. Standing rules (`DESIGN.md`, `golden-palette`, `icon-design`, 3-element error messages) always win.
- [`scroll-pages`](.agents/skills/scroll-pages/SKILL.md) — Persuade or Experience surfaces (landing, showcase, product page, hero): scroll moment and spec by `design-agent` (4b-0), code and checkpoint capture (desktop and phone) by `frontend-agent`. Never for Operate or Read.
- [`short-video-studio`](.agents/skills/short-video-studio/SKILL.md) — short animation, short, Reel: `design-agent` (4i); picks the route (`animate`, `animate-lemo` or 3D story) and keeps a sourced script, sound, separate captions and the 8.5 review. Any spend (voice, paid service) waits for explicit approval.

## Icons — global convention for all projects

The project's own **icon family** is the reference, frontend and backend alike ([ADR 0084](docs/adr/0084-own-icon-family.md)). It is drawn, extended, and checked with the [`icon-design`](.agents/skills/icon-design/SKILL.md) skill. The skill is called while the design is built (`design-agent`, `ux-designer`, `design-system`, `frontend-agent`) to make the icons the screens need. A project without a family starts with its family rules and a Calibration specimen.

- **Lucide is a fallback**, not a standard: a Concept that is not drawn yet takes the closest Lucide icon (`lucide-react`, `lucide-angular`, `lucide-static`, or the official package of the platform: Filament, Flutter). Mark it "to draw" in the family Registry.
- Never introduce Solar, Heroicons, Material Icons, or another library without explicit agreement. Solar is dropped: its license is GPL-3.0, which does not allow distributing the code ([ADR 0007](docs/adr/0007-solar-icons.md)).
- A Glyph copied from a third-party library keeps its license and its attribution.


**Animation (React only)** — until `shared/animated-icons` is migrated to the own family (plan in ADR 0084), Lucide icons are animated with the **Animate UI** mechanism (`IconWrapper`,
`AnimateIcon`). A shared module (`shared/animated-icons`) supplies them: one file per icon, named
`<LucideName>Icon` (`CircleCheckIcon`, `HouseIcon`...). It uses the animated version drawn by Animate UI when
one exists. Otherwise it generates one with the identical Lucide drawing. In React, import the icons from that
module instead of `lucide-react`. Outside React, the icon stays static.

- **Do not write an icon file by hand.** Add a line to the module's `scripts/solar-to-lucide.json`, then run
  its `scripts/sync-lucide.mjs`. Set a family animation in `scripts/presets.mjs`.
- **Triggers**: the buttons of the design system that carry an icon animate it already. For a native link or
  button that contains an icon, wrap it with the `InteractiveIcons` helper that the module exports (it can be
  disabled). A purely informative icon stays static. Do not wrap a router `NavLink`: its `className` is a function.
- **Hover** (`animateOnHover`) for the icon of a button, link or navigation item. The whole target triggers
  the animation, not only the icon.
- **Click** (`animateOnTap` + `completeOnStop`) for a confirmation or a toggle. It is the only trigger that
  works on touch: pair it with hover on mobile.
- **Controlled** (`animate`) for a state driven by code (loading, success). Never animate continuously.
  Avoid `animateOnView`. Respect `prefers-reduced-motion`.

## Dependencies

- When adding a package: verify on its registry that the targeted version is the maintained line
  (not a dated blog example). Use `context7-mcp` for up-to-date docs.
- Any session that touches a dependency manifest ends with an audit command and reports the result.

## Resilience under load — cross-cutting rule, all projects

Any backend, infra, or mobile implementation must hold up under heavy load. Mandatory checklist
before marking a task "done":

- **DB pool**: pooled connections — never a connection created on the fly per request.
- **Async**: slow operations (mail, PDF, webhook, image processing) offloaded to an async job/queue
  — never synchronous in the HTTP request.
- **Explicit timeouts**: all external I/O (HTTP client, DB, cache, storage) has a defined timeout —
  never leave the default infinite value.
- **Retry with backoff**: calls to third-party services use exponential backoff + jitter + max
  attempts.
- **Rate limiting**: every exposed public endpoint is protected (throttling, middleware, API
  gateway). A per-user business quota (X uses per period Y) uses a **token bucket**: X tokens at most, one token returned every Y/X, shared atomic state (Redis). Never use a fixed window: it allows 2X calls at the boundary. Detail and business model: [ADR 0077](docs/adr/0077-token-bucket-quota-and-business-model.md)
- **Cache**: frequently-read cold data is cached with a reasonable TTL.
- **Graceful degradation**: if a secondary service is down (mail, notifications), the main flow must
  not fail — circuit breaker or explicit fallback.

If any point of this checklist is not covered, flag it explicitly rather than delivering silently.

## Business model and access rights — cross-cutting rule for all projects

Each application declares its level **during alignment**: **fully free** (can carry advertising to the paid applications), **freemium** (free, quota, or reserved functions), or **fully paid**. Detail and reasoning: [ADR 0077](docs/adr/0077-token-bucket-quota-and-business-model.md).

- **An administration backend declares everything**: application level, access per function (free, quota X/Y, reserved), and advertising (internal or third-party network). Nothing is hard-coded.
- **Ask where to put it**: the location of this backend is never imposed. Ask the user through `AskUserQuestion`. Never name a specific service in a rule or a skill.
- **Server-side enforcement only**, with a short cache of the rights and a default behavior when the rights service is unreachable (minimal free access, never full access).
- **A paywall is a response, not an error**: readable code (`quota_exhausted`, `upgrade_required`), date of the next token, proposed action.
- **No loss on expiry**: read access and export of the user data stay possible.
- **Third-party advertising**: only after "marketing" consent (see "Cookie policy"). Internal advertising without trackers stays possible.

**Definition of "done"**: a restricted function is done only when an automated test proves the server-side refusal for a user without the right, and the readable response when the bucket is empty. The deferred topics (conversion measurement, advertising cap, free trial, multiple accounts) are listed in the ADR.

## Payments — cross-cutting rule for all projects

Each development that collects money (Stripe by default, or Mollie, PayPal, Adyen…) calls the `payments` skill ([`skills/payments`](skills/payments/SKILL.md), [ADR 0078](docs/adr/0078-payment-safeguards.md)) **without a request from the user**: agents `backend-agent`, `frontend-agent`, `mobile-agent`, `integration-agent` and skills `laravel-developer`, `dotnet-developer`, `react-developer`, `angular-developer`. **Never assume the provider**: ask with `AskUserQuestion` at development time.

Six mandatory safeguards:

1. **Real confirmation** — a payment is successful only if the server confirmed it with the provider (signed webhook + object read again, amount/currency/reference compared). The return redirect or a simple notification is not enough.
2. **Idempotency** — an operation runs only once: deterministic idempotency key on each financial call, webhooks deduplicated by `event.id` (`UNIQUE` constraint, same transaction as the effect), jobs that replay without a double effect.
3. **Subscriptions** — the provider status controls the rights (one rights function, synchronized by webhooks and reconciliation). If the next payment fails: reminder, explicit grace period, then removal of paid access (data stays readable and exportable, ADR 0077).
4. **Anti-fraud** — Stripe Radar (or equivalent module), 3D Secure, disputes suspend the rights.
5. **Card testing** — rate limits (token bucket), anti-bot verified on the server, anomaly monitoring with an alert.
6. **Cancellation and refund path** — online cancellation and order cancellation confirmed on the server by the provider status; data stays readable and exportable afterward.

**Definition of "done"**: a payment flow is done only if each safeguard has an automated test in the provider test mode (forged webhook refused, browser return without confirmation has no effect, replayed event = one effect, unpaid = server refusal `upgrade_required`, limit reached = readable 429). A payment without one of the six safeguards = task not done.

## Mandatory baseline — projects with user accounts

Every project that registers users produces the six items below, **whatever happens** ([ADR 0083](docs/adr/0083-baseline-for-projects-with-user-accounts.md)). Skills and agents link to this section by its title. Do not copy the table elsewhere.

| # | Requirement | Deliverable | Proof of "done" |
| --- | --- | --- | --- |
| 1 | Privacy policy | `legal/privacy-policy.md`, published and linked from the footer and the signup (`legal-pages`) | page reachable without login |
| 2 | Deletion of own data | "My data" screen: delete the account and export; purge and anonymization of linked tables | automated test: after deletion, the personal data is gone |
| 3 | Cancellation | online subscription cancellation (as easy as signup) and order cancellation before execution, if payments exist | automated server-side test (`payments` safeguard 6) |
| 4 | Breach response plan | `legal/breach-response-plan.md`: detection, containment, authority notification within 72 h, information of persons, register | document present, contacts and roles filled in |
| 5 | Accessibility | WCAG 2.1 AA on the touched screens | `accessibility-lead` audit reported |
| 6 | Passwords | Argon2id or bcrypt through the framework hasher; never in clear text, never reversible, never logged | test: the column does not hold the typed password; no `md5`/`sha1`/reversible encryption |

**Reduced baseline** (internal tool without accounts, pure API, MVP under two weeks): the privacy policy if personal data is processed, and hashing if passwords exist. An item that does not apply (for example cancellation without payments) is declared in the report. It is not omitted silently.

**Definition of "done"**: a project with accounts that lacks one of the six items = task not done.

## Mandatory authentication — projects with user accounts

The sign-in system produces the seven items below ([ADR 0085](docs/adr/0085-mandatory-authentication.md)). Skills and agents link to this section by its title. Do not copy the table elsewhere.

| # | Requirement | Rule | Proof of "done" |
| --- | --- | --- | --- |
| 1 | Confirmed email | One-time link with a short expiry. No access to account functions before confirmation. Resend is rate-limited | test: unconfirmed account refused on the server; replayed or expired link refused |
| 2 | Leaked password | k-anonymity check (first 5 characters of the SHA-1) at sign-up and at password change. Trivial passwords refused. Service unreachable = explicit behavior (refuse or warn), never silent | test: a password known from leaks is refused |
| 3 | Length and composition | 12 characters minimum, uppercase, lowercase, digit, and symbol. Maximum of at least 64. Paste allowed. Rules shown before typing | test: each rule has a refusal case and the message names the missing rule |
| 4 | CAPTCHA | At sign-up. Token verified on the server. Script loaded on that page only and declared in the privacy policy. Accessible alternative (WCAG). Provider asked through `AskUserQuestion`, never assumed | test: sign-up without a valid token refused |
| 5 | Automatic sign-out | 30 minutes of inactivity, 12 hours absolute, server-side invalidation. A sensitive action (password, email, payment) asks for the password again. The screen warns before expiry | test: expired session = redirect to sign-in; replayed token refused |
| 6 | Restricted API keys | Browser key limited to the HTTP referrers of the project domain. Server key limited to IP addresses. Each key limited to the APIs it uses. A secret never goes in client code | review: no unrestricted key; test or capture of the provider console |
| 7 | Fraud detection | Token-bucket rate limit on sign-up and sign-in, detection of credential stuffing, disposable addresses, and abnormal spikes, alert, temporary lock. Payment fraud: `payments` skill | test: N failures = readable 429, alert sent |

The durations and the composition are the owner's defaults (ADR 0085). A project can tighten them. It never loosens them without a written decision. **Definition of "done"**: a project with accounts that lacks one of the seven items = task not done.

## Upfront alignment — before any non-trivial change (cross-cutting rule, all projects)

Before any non-trivial change, run the upfront-alignment discipline to resolve every decision
branch **before** implementing.

### When it applies

**Mandatory** if the request involves any of the following:

- A new feature or capability.
- A redesign, restructuring, or architecture change.
- A structuring decision (stack choice, pattern, integration).
- Any request whose scope, edge cases, or alternatives are not explicitly defined.

**Skip** (no upfront alignment) if:

- An obvious, isolated rename or fix.
- A mechanical change with no ambiguity (e.g. a dependency bump, a typo fix).
- Alignment was already done in the same session for this task.

### What upfront alignment does

A 7-axis interview before any implementation:

1. **Intent** — what real problem, for whom, what observable success?
2. **Scope** — what is in / explicitly out, constraints?
3. **Edge cases** — empty input, concurrency, network failure, insufficient permissions?
4. **Alternatives** — approaches ruled out and why?
5. **Unknowns** — what is undecided and blocks implementation?
6. **Security risks** — does the feature touch auth, permissions, personal data, payment, or user
   input? If so, the most obvious abuse case + the control that prevents it.
7. **Business model and access rights** — if the application has users: fully free, freemium, or fully paid? Which functions are free, quota, or reserved? Where must the administration backend of these rights live (ask the question, never assume)?

A vague answer = an unresolved branch → keep digging. Do not proceed while a decision remains
"we'll see."

### Deliverables

- `CONTEXT.md` at the project root — a pure glossary of domain terms; in a multi-context setup
  (monorepo, distinct domains) a `CONTEXT-MAP.md` at the root points to a `CONTEXT.md` per context.
- An ADR only if the decision is both hard to reverse, surprising without context, and the result of
  a real trade-off (1 to 3 sentences suffice).
- An alignment summary + green light or blocking unknowns before implementing.

Rule of conduct: **facts** (code state, config, dependencies) are the agent's own work — read/grep,
never a question to the user; only **decisions** are submitted to the user.

## Verifiable completion discipline (cross-cutting rule, all projects)

Any substantial task should follow a verifiable-completion discipline before being declared "done."

### When it applies

**Mandatory** if the task involves any of the following:

- Writing or modifying code (any file).
- A multi-file audit or review.
- Any multi-step request (2+ distinct actions).
- Refactoring, migration, service integration.

**Exclusion**: a pure factual answer, a trivial one-line edit, an explanation with no action.

**Idempotence**: if a gates file already exists for this task, check the existing state rather than
creating a new one.

### Core principle

Write **acceptance gates** BEFORE starting the work. A gate is an observable outcome with a
verifiable check command and an expected success token. Never report "done" while a required gate
is unproven or not explicitly abandoned.

```markdown
# Gates: [task name]

- [ ] G1: [observable criterion]
  CHECK: node scripts/verify.mjs
  EXPECT: success
  EVIDENCE: pending
```

### Invariant rules

- **Gates before code**: write the gates file before any implementation, not after.
- **Evidence required**: a checked box with `EVIDENCE: pending` = an unproven gate.
- **Explicit abandonment**: an impossible gate → `ABANDON: <id> <reason>` — never silently remove
  it.
- **Honest reporting**: surface every abandonment; never compose a "done" report with unproven
  gates.

### Gate file placement

- Place in a project-local `.agents/tmp/GATES-<scope>.md` (gitignored) to avoid polluting the
  project repository.

## Agent findings verification

Any Critical/High severity finding produced by a subagent must be re-verified by a direct command
before being reported or triggering an action (especially a destructive one: history rewriting, key
rotation, deletion). An unverified finding is reported as "unconfirmed."

## Continuous friction capture — every session

In **any** session — a skill invoked directly, an agent outside `team-dev`, or a conversation with
no skill at all — as soon as a user correction on approach, a skill gap revealed by usage, or a
pattern that has just repeated a second time occurs, capture it immediately as a short retro note,
without waiting for the end of the task nor an explicit invocation.

## Token & cost optimization

Permanent rules to limit waste. The levers below, from most to least impactful.

### Subagent discipline

- **Do not spawn a subagent by default.** A subagent opens its own context window and bills its own
  requests. It is only justified if: (a) the work is genuinely parallelizable, (b) a large
  multi-file read needs to be isolated from the main context, or (c) the scope exceeds a context
  window. Otherwise, handle it directly.
- **Mandatory model tiering** in frontmatter (`model:`):
  - A lightweight/fast model tier — **mechanical and bounded** tasks: lookup, verification,
    formatting, search, deterministic routing, git operations, file consolidation.
  - A mid-tier model — **default**: domain expertise, development, any synthesis/judgment that
    persists.
  - A top-tier model — reserved for heavy orchestration + architecture.
- **When in doubt about using the lightweight tier → keep the default tier.** A skill that produces
  content re-read in persistent memory, multi-version synthesis, or a decision with an asymmetric
  error cost never drops to the lightweight tier, even if it *looks* mechanical.
- **One level of orchestration at a time**: do not stack subagents that re-spawn subagents without
  necessity.

### Context hygiene

- Compact context at the end of each logical task, especially after reading many files or exploring
  code.
- Clear context on topic change (e.g. switching from a security audit to frontend work) rather than
  keeping the thread.
- Target: avoid crossing roughly 150k tokens in a single session; beyond that, compact by default.

### Session hygiene

- No session left active in the background for hours without intervention (a source of invisible
  waste). Close or compact forgotten sessions.

### MCP hygiene

- MCP tool results stay in context for the whole session. Do not activate an MCP server the session
  does not need — typically a documentation or project-management connector on a pure-code session.
- After a large MCP request, compact context so as not to drag the extra weight along unnecessarily.

## Cookie policy — permanent rule, all web projects

Every web application (frontend, SaaS, public site) must offer a **cookie consent banner** letting
the user choose freely.

### Mandatory rules

1. **Essential cookies** (session, auth, cart, language preference) — always active, no consent
   required.
2. **Non-essential cookies** (analytics, marketing, third-party tracking, A/B testing) — **disabled
   by default**, only enabled after explicit consent.
3. Consent must be **granular by category** (e.g. Analytics | Marketing | Personalization) — an
   "Accept all" button alone is not enough.
4. The user must be able to **change or withdraw** consent at any time (a "Cookie settings" link
   accessible in the footer or in settings).
5. The choice is **persisted** (localStorage or a `consent_*` cookie) so it is not asked again on
   every visit.
6. **No third-party script** (analytics, marketing pixels, etc.) loads before the corresponding
   consent.

### Definition of "done" for a web page/app

A web delivery is not done until:

1. The consent banner is present and functional,
2. Non-essential scripts are conditioned on consent (deferred or blocked loading),
3. Withdrawing consent effectively disables the scripts (verifiable in the browser's Network tab),
4. A "Cookie settings" link is accessible from every page.

A web app without cookie consent management = an unfinished task.

## Baseline technical SEO — permanent rule, all web projects

Every delivered web page (frontend, SaaS, public site) ships eight items, **unless the project
declares the artifact `backend`** (`seo: backend`, `sitemap: backend`... in `README.md` or
`.env.example`): favicon, Open Graph, per-page title, per-page meta description, `alt` on every
image that carries meaning, sitemap, real canonical URL, 301 redirect on every changed URL. Single
source for generation and audit: skill [`seo-geo`](.agents/skills/seo-geo/SKILL.md), invoked by
`frontend-agent` at Phase 0 of every `--build`.

### Definition of "done" for baseline technical SEO

A web delivery is not done until:

1. **Favicon** present (`favicon.ico`/`.svg` + `apple-touch-icon`), referenced in `<head>`.
2. **Open Graph** (`og:title`, `og:description`, `og:url`, `og:image`, `og:type`) on every shareable page.
3. **Title** unique per page — never the same value copied across two routes.
4. **Meta description** unique per page, 120-160 characters, summarizing that page's real content.
5. **`alt`** on every informative image (never the file name); explicit `alt=""` on decorative images; `aria-label` on a text-less icon button.
6. **Sitemap** (`sitemap.xml`) up to date with the real routes, unless delegated to the backend.
7. **Canonical** pointing to the real production URL, never `localhost` or a preview, without sort/pagination/tracking parameters.
8. **301 redirect** (never 302) on every migrated or renamed URL, and on `http→https`/non-www↔www per the chosen canonical domain.

A page shipped without one of these eight items = an unfinished task.

## Product rules — interfaces and back-offices

Several rules apply to any delivery with an interface. **Their detail — completion checklists,
formats, anti-patterns — is in [`PRODUCT-RULES.md`](PRODUCT-RULES.md)**, to be read before shipping
a screen, a form, a navigation, or a user action.

| Rule | In one sentence |
| --- | --- |
| **SaveMe** | A reversible action is confirmed by a toast with an Undo button, not a modal. Modals are reserved for irreversible actions and external distribution |
| **Sidebar** | Maximum 7 root entries, grouped by business intent rather than by table; the main feature in position 1, a pinned quick-action button |
| **Keyboard shortcuts** | Every mouse-accessible action has a shortcut, shown in its tooltip, plus a command palette (`Ctrl+K`) and a `?` help panel |
| **Lazy Principle** | Never ask for data already known, derivable from context, or with no real business value; a specialized component rather than a text field |
| **Impact radar** | A cascading deletion shows the **real names** of affected items, grouped by type, before confirmation |
| **Ikea effect** | On a consumer product, let the user personalize early — and persist that choice server-side, not in `localStorage` |
| **Hick's law** | A single primary action per screen, visually dominant; advanced options hidden by default; never two equal-weight buttons side by side |
| **Legal pages & consent** | Privacy/terms/cookies/refund pages published and editable from bootstrap; any form collecting non-essential data shows explicit, non-pre-checked consent; only necessary data is collected; the consent banner and forms meet WCAG 2.1 AA |
| **Perceived performance** | A click reacts visually in under 100ms; any long task (known progress or not) shows its progress; an important successful step is confirmed explicitly; an error message explains without ever over-disclosing technical or sensitive detail |
| **Direct manipulation** (ADR 0086) | Autosave by default unless financial/legal criticality (stays explicit SaveMe); mandatory skeleton, never a generic spinner, for any content with a known shape; inline editing on direct click in data tables, unless complex cross-validation |

These rules do **not** apply to internal tools without an interface, to APIs, or to validation MVPs
under two weeks.
