# Porting notes

This repository is ported from a private AI coding-assistant configuration (built for a different
CLI-based assistant) into a best-effort format for the **Antigravity** agentic IDE (Google/Gemini).

## Why "best-effort"

A web search conducted on 2026-11-04 found **no single, stable, official specification** for
Antigravity's project-local configuration format.

- **Most reliable source found**: official Gemini API documentation ("Building managed agents").
  It describes an agent automatically loading `.agents/AGENTS.md` (or `/.agents/AGENTS.md`) as
  system instructions at startup, and skills placed under `.agents/skills/<skill-name>/SKILL.md`,
  discovered and registered automatically by the framework.
- **Third-party guides** (IDE-specific blog posts, less authoritative) disagree with each other and
  with the official docs on several points:
  - Some use a singular `.agent/` directory instead of the plural `.agents/`.
  - Global (cross-project) configuration paths vary across IDE versions and across guides
    (different `~/.gemini/...` subpaths cited by different sources).
  - No source found describes a stable frontmatter schema for custom agent files, nor a hook system
    equivalent to a `PreToolUse`/`SessionStart`/`Stop` lifecycle.

Given this, the decision taken for this port was: **follow the official doc's two most-cited paths**
(`AGENTS.md` at the root, `.agents/skills/<name>/SKILL.md`) as the backbone, and carry over
everything else — orchestrator agents, hooks, the Skill Router — as **documentation of intent**,
clearly marked as unverified, rather than omitting them. See the "Known limitations" section of
`AGENTS.md` for the authoritative, in-repo list of what is unconfirmed.

## Status of this port

**Phase 1 (this commit): repository structure + root documentation.**

Completed in this phase:

- `AGENTS.md` (ported from the source's global instructions file)
- `primer.md`, `hindsight.md` (ported and translated)
- `README.md`, `PRODUCT-RULES.md`, `CONTRIBUTING.md`, `SECURITY.md`, `CHANGELOG.md`
- `LICENSE`, `.gitignore`, `.gitattributes`, `keybindings.json`, `.mcp.json`, `settings.json`
- Hook scripts ported to `.agents/scripts/`: `pre-tool-use.sh`, `stop.sh`, `skill-log.sh`,
  `memory.sh`, `play-alert.ps1` — each marked with an unconfirmed-support note at its top.
- Repository skeleton: `.agents/`, `.agents/skills/`, `docs/adr/`, `logs/` (with `.gitkeep`).

**Not yet done, left to subsequent porting passes:**

- Agents (`.agents/*.md`) — the orchestrator-agent files themselves.
- Skills (`.agents/skills/*/SKILL.md`) — the full skill library.
- `.agents/router.json` (ported from the source's Skill Router config).
- `.agents/SKILLS_INDEX.md` (navigation index).
- `docs/adr/*.md` (architecture decision records).
- Final cross-reference verification across the whole repository, once agents and skills exist, to
  confirm no stale old-name reference remains (see `hindsight.md`, 2026-06-23 entry, for why this
  step cannot be skipped on a mass rename).

## Explicitly NOT ported in this phase

- **`install.ps1`** (627 lines in the source) — deeply tied to the source's own checkout-based
  installation mechanism for a different assistant's config directory. Does not make sense to port
  as-is for Antigravity; an Antigravity-appropriate installation guide, if any, should be written
  fresh rather than translated.
- **`personal-agents.json`** — a registry of personal persona agents and their trigger keywords.
  Left out of this phase pending a decision on which (if any) persona agents are appropriate to
  carry into a public repository, and review for any personally-identifying content.
- **`image-templates/`** (~30 template files) — a bundled catalog of image-generation prompt
  templates. Left for a later pass; not reviewed for privacy or relevance to Antigravity yet.
- **`skillspector`** — a security scanner skill for third-party skills/agents/MCP servers. Not
  ported in any phase so far. `.agents/skills/improve-skills/SKILL.md` and
  `.agents/skills/retro/SKILL.md` reference a post-fix verification phase that calls it in the
  source configuration; here that phase is marked as a known limitation (scan step skipped, fix
  still published) rather than silently omitted, pending a decision on whether to port the scanner
  itself.
- **`worktree-agents`** (source ADR 0075) — a skill documenting a `claude -w <name>` CLI workflow
  (one git worktree per parallel session, merged in a dedicated session afterward) and the
  `isolation: worktree` agent frontmatter key. Not ported as a skill: the entire method hinges on a
  Claude Code CLI flag (`claude -w`/`--worktree`) and an `EnterWorktree`/`ExitWorktree` tool pair
  with no confirmed Antigravity equivalent — unlike a frontmatter key, there is no plausible
  best-effort translation for a CLI flag that may not exist in the target product at all. The
  `isolation: worktree` key itself **is** carried over on `backend-agent.md`, `frontend-agent.md`,
  `mobile-agent.md`, `infrastructure-agent.md` and in `settings.json` (`worktree.baseRef`),
  following the same "documentation of intent, unconfirmed interpretation" treatment as every other
  frontmatter key — see "Known limitations" in `AGENTS.md`.

## Privacy filtering applied during this port

Because the source configuration is **private** and this repository is **public**, porting also meant
filtering, not just translating. Applied throughout this phase:

- No email addresses, institutional domain names, or employer hints from the source were carried
  over.
- The source repository's own name and "Claude Code"/Anthropic-specific branding were generalized
  to "a private AI coding-assistant configuration" / "the source configuration" wherever they
  appeared as incidental detail (kept only where genuinely necessary to explain a technical
  convention's origin, and even then de-branded).
- The user's real name appears **only** in `LICENSE` (standard copyright attribution) — nowhere else
  in examples, anecdotes, or hindsight entries, which were generalized to "the repository owner" /
  "a user" phrasing during translation.
- No absolute local file paths, account identifiers, or employer-specific context (e.g. a specific
  public-sector domain) were carried over; `CHANGELOG.md` was rewritten fresh for this repository
  rather than translating the source's detailed internal migration history, which named internal
  project codenames.
- `settings.json`'s `model` field was dropped (it referenced a model identifier from the other
  assistant, meaningless here) rather than translated to a guessed Gemini equivalent.

If a future porting pass finds a case of doubt not covered by the rules above, it should be flagged
here rather than decided unilaterally — see the agent-hierarchy and privacy-filtering rules in
`AGENTS.md`.

## 2026-11-17 — `repomix-mcp` skill and Playwright MCP advanced capabilities

- **`repomix-mcp`** (`.agents/skills/repomix-mcp/SKILL.md`) — ported in full. Its CLI path
  (`npx repomix`) has no Antigravity-specific dependency and works as documented. Its secondary
  path (an optional `repomix` MCP server) assumes MCP servers can be declared for an Antigravity
  session the same way as in the source configuration — no Antigravity-specific MCP registration
  mechanism was confirmed at port time (same open question as the rest of this port's MCP-related
  content). Flagged inline in the skill file itself under "Unconfirmed in Antigravity" rather than
  only here, since it is the kind of detail a reader of that specific skill needs, not just a
  reader of this notes file.
- **Playwright MCP advanced capabilities** section (`AGENTS.md`) — ported as documentation of
  intent. The four tool groups (`storage`, `network`, `devtools`, `testing`) are described as
  optional capabilities of the Playwright MCP server in general; nothing here is specific to the
  source assistant, so no additional unconfirmed-support flag was needed beyond the general MCP
  caveat already stated in "Known limitations".

## 2026-11-17 — Model migration to Claude 5.5 identifiers, and the `audit-reminder` Stop hook

- **Model identifier migration**: the source repository corrected a version drift (its own ADR
  0016, 2026-11-17 revision) where 344 frontmatter files and several root files still pinned the
  prior model generation. The same drift existed here (284 skill files, 39 agent files, plus
  `AGENTS.md` and `docs/adr/0016-model-tiering-haiku-sonnet-opus.md`) and was corrected the same
  way: a `model:` frontmatter line is a plain string this port already carries as documentation of
  intent (see "Known limitations" in `AGENTS.md` — no confirmed model-selection mechanism exists
  for Antigravity agent files), so updating its value is a content fix, not a new unconfirmed
  claim. No Antigravity-specific behavior is implied either way.
- **`audit-reminder.ps1`** (new, `.agents/scripts/audit-reminder.ps1`) — ported from the source
  repository's Claude Code `Stop` hook of the same name, which blocks session end when prompt-surface
  files (`AGENTS.md`, `primer.md`, `hindsight.md`, `.agents/`) have an un-audited content change.
  Whether Antigravity has any `Stop`-equivalent lifecycle hook, and whether it would honor a
  blocking exit code the way Claude Code does, is **unconfirmed** — no source found during this
  port's research (see "Why best-effort" above) describes one. Carried over as documentation of
  intent only, with an unconfirmed-support note at the top of the script itself, following the same
  treatment as the five hook scripts already in `.agents/scripts/` from phase 1.

## 2026-11-17 — `security-agent` continuous watch mode (Phase 0/0a/0b)

- The source repository added a two-level "watch mode" to its security auditor agent: a
  `PostToolUse` hook that scans each modified file as it is written (Phase 0a), plus a lighter
  `OPEN`/`CLOSED` gate that domain agents call manually between implementation steps (Phase 0b).
  Phase 0b is a purely conversational mechanism between agents — it does not depend on the
  harness's hook system, so it was ported as-is, with `cerbere-agent` renamed to `security-agent`
  and `nomade-agent` to `mobile-agent` per `RENAME-MAP.md`.
- Phase 0a depends on a `PostToolUse` tool-call hook with a blocking exit code, the same
  Claude-Code-specific lifecycle mechanism already flagged as unconfirmed for the five scripts in
  `.agents/scripts/` and for `audit-reminder.ps1` above. It is carried over as documentation of
  intent only, with the same unconfirmed-support note inline in `security-agent.md` itself, rather
  than omitted or presented as working.
- Three new static-analysis checks ported alongside watch mode, with no platform-specific
  concern: browser-exposed secrets in the front-end bundle and production source maps, payment
  webhook signature/anti-replay verification, and signup anti-abuse (rate-limit, email
  verification before free credits, per-account AI spend cap) — plus their matching dynamic test
  scenarios (`D-WEBHOOK`, `D-SIGNUP`). Backend/frontend/mobile domain agents were updated to call
  the Phase 0b gate after implementation steps touching auth, payment, a webhook, or a public
  route.

## 2026-11-18 — `goodnight` skill ported best effort (supersedes the earlier "not ported" decision)

The source repository added `goodnight`, an overnight autonomy skill whose promise is that the
subscription usage quota is never exhausted. It was first left out of this mirror, because its
interactive guard (mode A) rests on two Claude Code mechanisms that no source describes for
Antigravity: a `statusLine` command that receives `rate_limits`, and a `PreToolUse` hook that can deny
a tool call. The maintainer asked for every feature to exist in all three repositories, so the skill is
now ported, with the limits stated openly:

- **Mode B (headless supervisor)** is ported in full and does not depend on Antigravity: it needs the
  `claude` command-line tool and Node.js, and it is the only mode with a measured token budget.
- **Mode A (interactive guard)** is ported as **documentation of intent only**. Whether Antigravity
  can run a `statusLine` command or a hook that denies a tool call is **unconfirmed**; this repository
  ships no `settings.json`, so nothing wires it. The skill opens with a compatibility section that
  tells the reader to use mode B when in doubt.
- The self-test (71 cases) checks the scripts, not the wiring: a green self-test does not prove that
  mode A is active.

## 2026-11-19 — Codex delegation skills (best effort, untested)

Five skills are ported: `codex-bridge` (with `scripts/codex-bridge.mjs` and `codex-bridge.sh`),
`codex-delegate`, `codex-review`, `codex-explore` and `transfer`. They give small tasks and second
opinions to Codex (OpenAI). The maintainer decided to include them in this mirror.

- **Untested under Antigravity.** Nobody ran them in this IDE. The only self-check is
  `bash .agents/skills/codex-bridge/scripts/codex-bridge.sh selftest` (17 cases, no network, no login).
- **Requirements.** A shell that can run `wsl.exe` and Node.js 18 or later. Codex runs inside WSL
  (Ubuntu). The user must log in once with a ChatGPT account. The six login steps are in
  `codex-bridge/SKILL.md` and in the README.
- **Why the Codex plugin of the host IDE is not used.** The source uses no plugin. A plugin starts the
  Windows build of Codex, and its sandbox blocks file reads and writes (observed). The bridge calls
  the Codex CLI inside WSL through `wsl.exe`.
- **Not ported: the hook-based pieces.** The `goodnight` option that hands the plan to Codex when the
  quota stops the assistant needs the quota guard of `goodnight` mode A. That guard needs a
  `statusLine` command and a `PreToolUse` hook. Antigravity has no confirmed equivalent. The consent
  hook of the source has the same problem. The consent rule is written as text in `AGENTS.md`
  ("MCP consent"), and the assistant must apply it by itself.
- **Not ported: the `team-dev --codex` mode.** It has no confirmed Antigravity equivalent. `team-dev`
  only has a short note that lists the five skills. The skills are invoked directly.
- **Paths.** The source keeps the quota state in `~/.claude/codex/state.json`, work files in
  `.claude/tmp/` and worktrees in `.claude/worktrees/`. Here: `~/.agents/codex/state.json`,
  `.agents/tmp/` and `.agents/worktrees/` (new `.gitignore` line). `~/.agents/` is a neutral choice:
  no home-folder convention is confirmed for Antigravity.
- **Fallback to `code-reviewer`, `fix-until-green`.** `codex-review` and `codex-delegate` call these
  mirror skills. Both exist here.
- The consent rule for components (a component that a skill needs but the user did not install is
  always offered for installation, unless declined) is added to `AGENTS.md`, section "MCP consent".
  The source also requires an install script entry for each component. This mirror has no install
  script, so the install steps are inside `codex-bridge/SKILL.md`.

## 2026-11-25 — `ship-chain`, `sync-claude-home`, entry gate and hooks (best effort, untested in Antigravity)

- `ship-chain` and `sync-claude-home` are ported as skills. They assume `git`, `gh` and, for `sync-claude-home`, a `~/.claude` checkout: useful only on a machine that also runs Claude Code.
- `team-dev --ship`, the `upfront-alignment` entry gate and the `--full` B1/B1.5/D7 rows are ported as text.
- NOT ported: the `friction-nudge.sh` hook (`UserPromptSubmit`) and the `audit-reminder.ps1` change. Antigravity has no confirmed equivalent for shell hooks.

## 2026-11-25 — `skill-gap-analyzer` skill (best effort, untested in Antigravity)

The skill reads Claude Code transcripts in `~/.claude/projects/*/*.jsonl`. Antigravity has no known
equivalent store, so the script finds nothing there. The skill is useful only on a machine that also
runs Claude Code. The report goes to Notion through the `notion` MCP server, registered by `install.ps1`.

## 2026-11-30 — Lock: green local checks before push and PR

The source repository now blocks `git push` and PR creation until the local checks pass on the
current commit. Ported files: `.agents/scripts/pr-gate.sh` (runs the checks and writes a stamp
linked to the SHA of HEAD), section 4 of `.agents/scripts/pre-tool-use.sh` (refuses the action
without a valid stamp), `.agents/scripts/test-pr-gate.sh` (37 regression tests), and
`.claude/pr-checks.json` (the checks of this repository). The file name `.claude/pr-checks.json`
stays the same as in the source, so that `pr-gate.sh` is identical in both repositories.

- **Unconfirmed**: the lock works only if Antigravity runs `pre-tool-use.sh` before each shell
  command and honors exit code 2. This is the same open question as for the other hook scripts. If
  Antigravity does not run the hook, the rule stays a written rule (see `AGENTS.md`). The agent must
  still run `bash .agents/scripts/pr-gate.sh` first.
- `pr-gate.sh` itself works without any hook: run it by hand before each push.

## 2026-12-02 — `modern-web-guidance` skill and `team-dev --modern-web` mode

- **`modern-web-guidance`** (`.agents/skills/modern-web-guidance/SKILL.md`) — ported in full. The skill
  calls an external npm CLI through `npx`, pinned to one version, with telemetry off
  (`DISABLE_TELEMETRY=1`). The CLI is a plain Node program: it has no Antigravity-specific dependency.
- **Unconfirmed**: the consent step uses `AskUserQuestion` and the registry `.agents/mcp-choices.json`,
  like the other components. No Antigravity-specific equivalent of that question tool was confirmed at
  port time (same open question as the rest of this port). If the question tool is missing, the agent
  must ask the user in plain text and must not run the CLI before the user agrees.
- **Unconfirmed**: the wiring in `team-dev` (Phase 0d, mode `--modern-web`) depends on the same
  orchestration mechanisms as the rest of `team-dev`.
- The `Working branch` paragraph of `team-dev` and the `--ship` lines now follow ADR 0079 (GitHub
  carries only `develop` and `main`). The text of `--ship` still names `CLAUDE.md` in its fallback line:
  this is a leftover of the earlier port and was not changed here.

## 2026-12-04 — `goldfish-*` skills (best effort, untested in Antigravity)

Eight skills for fresh-context review of documents (`goldfish-bootstrap`, `-brainstorm`, `-draft`,
`-drift-report`, `-lite`, `-resolve`, `-review`, `-review-loop`), derived from the Elephant-Goldfish
Model (Apache-2.0, see `.agents/skills/goldfish-review/NOTICE.md`). Personas, standards, and
templates are copied unchanged. Paths point to `.agents/skills/goldfish-review/`.

- **Goldfish isolation is best effort.** The skills need a tool that launches a subagent with a
  fresh context (no conversation history). No such tool is confirmed in Antigravity. The skills
  say "launch a fresh-context subagent with the host subagent tool" and keep the stop rule: if the
  host has no subagent tool, the skills stop and tell the user. They never simulate the reviewers
  in the main context.
- The source skills name the `Agent` and `AskUserQuestion` tools of the source assistant. The port
  uses generic wording (host subagent tool, host question tool).
- This repository has no `.agents/SKILLS_INDEX.md` yet. The index lines of the source were not
  ported.

## 2026-12-04 — `desktop-ui`, `delegation-haiku`, and extensions (best effort, untested in Antigravity)

- `desktop-ui` depends on the external CLI `agent-desktop` (opt-in, installed only with
  `install.ps1 -WithAgentDesktop`, phase 4e; documented in `README.md`, section 5). No confirmed
  equivalent exists in Antigravity. Without the CLI, the skill stops.
- `delegation-haiku` uses generic wording (host subagent tool). Antigravity has no confirmed
  model choice per subagent.
- Extended skills: `web-search` (third-party platform pages), `unlazy` (receipt and handoff),
  `cadrage` (ADR lifecycle).

## 2026-12-07 — `archify` and `code-cycles` skills, `team-dev --cycles` mode (ADR 0082)

- **`code-cycles`** (`.agents/skills/code-cycles/`) — ported in full. It is a plain Node script with no
  dependency. `scripts/`, the tests, and the fixtures are copied byte-identical from the source. The
  script has no Antigravity-specific dependency. Run the tests with
  `node --test .agents/skills/code-cycles/scripts/test/code-cycles.test.mjs` (18 tests). The command
  examples in the skill use `--locale en` and the path `.agents/skills/code-cycles/scripts/`, like the
  other skills of this repository that have scripts.
- **`archify`** (`.agents/skills/archify/SKILL.md`) — ported in full. The skill wraps an external
  package. `install.ps1` and `install.sh` (phase 4g) clone it at a pinned commit into
  `~/.claude/vendor/archify` (gitignored by `/vendor/`). The package is not copied into this repository.
  The vendor folder stays under `~/.claude`, like the install location of this repository (phase 1).
  Archify is a plain Node program with no Antigravity-specific dependency.
- **Unconfirmed**: the consent step uses `AskUserQuestion` and the registry
  `.agents/mcp-choices.json` (key `cli:archify`), like the other components. No Antigravity-specific
  equivalent of the question tool was confirmed at port time. If the question tool is missing, the
  agent must ask the user in plain text and must not run archify before the user agrees.
- **Unconfirmed**: the wiring in `team-dev` (mode `--cycles`, `--audit` Phase A.5, `--full` B5.5 and C3.5)
  and in `architecture-agent` (Phase 2b) depends on the same orchestration mechanisms as the rest of
  `team-dev`. The "call the Skill tool with `<name>`" instructions assume a skill-calling tool. If
  Antigravity has none, the agent must read the `SKILL.md` of the named skill and follow it.
- In `team-dev --full`, the cycle baseline step is "B5.5" (row in the phase table and paragraph). An
  earlier draft used "B6", which collided with the Infrastructure row; the source was fixed the same way.
- There is no `INSTALL.md`, `.agents/SKILLS_INDEX.md`, or skill catalogue in this repository. The
  install notes of the source `INSTALL.md` (section 4g) are in `README.md`, section 6. The index and
  catalogue lines of the source were not ported.
- The CI of the source gained a step that runs the `code-cycles` tests. This repository has no CI
  workflow folder, so there is no equivalent. The tests run through `.claude/pr-checks.json` instead.

## 2026-12-30 — TokenEconomizer plugin: not ported (no Antigravity equivalent)

- **Not ported as a behavioral feature.** The source added a short note about the `TokenEconomizer`
  plugin to its root instructions file, plus install-script steps (`install.ps1`/`install.sh` phase
  4k) that clone it at a pinned commit into `~/.claude/vendor/TokenEconomizer` and run
  `claude plugin marketplace add` / `claude plugin install`. Both the install-script steps and a
  one-line mention in `README.md` are ported here, consistent with how `archify`, Floorplan and
  SkillSpector are handled (install-script-only, no corresponding line in `AGENTS.md`).
- **Why no `AGENTS.md` entry.** `claude plugin marketplace add`/`claude plugin install` is a Claude
  Code CLI-specific mechanism (its own plugin runtime, its own micro-skill learning store under
  `~/.tokeneconomizer`, its own anti-loop judge wired into the Claude Code harness). No equivalent
  plugin system in Antigravity was confirmed at port time. Unlike `archify` (a plain Node program a
  skill can still shell out to and read from), TokenEconomizer's value is entirely inside the Claude
  Code agent loop it patches — there is nothing for an Antigravity skill to call or read.
- If Antigravity later ships an agent-loop plugin mechanism of its own, revisit this entry rather
  than silently porting the behavioral note without one.

## `icon-design` evaluation harness

The evaluation grader (`evals/grade.mjs`) treats a path under `.agents/skills/` as a host-installed skill. The skill lives there in this repository. So one test of the original suite, the absolute-path case of `test_router_requires_the_reference_and_skips_unrelated_references`, is removed. Run the evaluations from a checkout where the skill is at `skills/icon-design/` to cover that case.
