# Architecture Decision Records

Structuring decisions of this ecosystem and the cross-cutting conventions applied to every project.

- **85 ADRs** — 0001 to 0086 (0075 not yet ported from the source repo), one superseded (0032) and
  three partially superseded (0048 §2 by 0062, 0020 branches and PR by 0079, 0070 by 0083)
- A file duplicated under number 0025 (a leftover from renaming the canary word, ADR 0065) was
  removed on 2026-10-30 — its history stays documented in the amendment of
  [0025](0025-canary-instruction-drift-detection.md) itself, no information lost
- **Template**: [0000-template.md](0000-template.md) — includes the "when an ADR is warranted" rule
- An ADR is never deleted: an abandoned decision moves to `superseded by` or `deprecated` status

---

## Security, secrets, and compliance

| # | Title | Status | Scope |
| --- | --- | --- | --- |
| [0001](0001-session-revocation-auth-logout.md) | Mandatory session revocation after logout | accepted | Auth — front + back |
| [0002](0002-secrets-outside-env.md) | Secrets outside `.env`: a secrets manager is mandatory | accepted | All projects |
| [0034](0034-semgrep-sast-ci-scan.md) | Semgrep SAST + CI-Scan: security gates on PRs | accepted | CI |
| [0035](0035-gdpr-compliance-officer-team-dev-full.md) | GDPR Compliance Officer integrated into `team-dev --full` | accepted | Orchestration |
| [0039](0039-mandatory-granular-cookie-consent.md) | Mandatory granular cookie consent | accepted | Public web |
| [0044](0044-dependencies-maintained-lineage-audit.md) | Dependencies: maintained lineage and an end-of-session audit | accepted | All projects |
| [0045](0045-subagent-findings-reverification.md) | Direct re-verification of Critical/High findings | accepted | Audits |
| [0058](0058-settings-permissions-by-class.md) | `settings.json` permissions by generic classes | accepted | Config |
| [0059](0059-laravel-security-guardrails.md) | Laravel: API Resources, auth by default, secret-free logs | accepted | Laravel backend |
| [0069](0069-legal-pages-multi-jurisdiction-eu.md) | `legal-pages`: multi-jurisdiction EU support | accepted | Legal pages |
| [0074](0074-skillspector-skill-mcp-scan.md) | SkillSpector: security scan for third-party skills/agents/MCP | accepted | Skills, agents, MCP |

## Frontend, UX, and design

| # | Title | Status | Scope |
| --- | --- | --- | --- |
| [0003](0003-ui-states-4-mandatory-states.md) | 4 mandatory UI states for any asynchronous render | accepted — canonical | Frontend |
| [0005](0005-error-messages-3-parts.md) | Mandatory 3-part error messages | accepted | UI + API |
| [0007](0007-solar-icons.md) | Icon library: single standard (Lucide, replaces Solar) | accepted, revised | All projects |
| [0010](0010-ikea-effect-progressive-ownership.md) | Ikea effect: progressive ownership | accepted | B2C |
| [0011](0011-saveme-non-modal-feedback-pattern.md) | SaveMe: non-modal feedback for reversible actions | accepted | UI |
| [0012](0012-impact-readout-cascading-deletion.md) | Impact readout: transparency for cascading deletions | accepted | UI + back |
| [0013](0013-lazy-principle-zero-unnecessary-input.md) | Lazy Principle: zero unnecessary input | accepted | Forms |
| [0032](0032-4-ui-states-loading-error-empty-success.md) | 4 UI states: Loading / Error / Empty / Success | **superseded by 0003** | — |
| [0033](0033-seo-geo-bootstrap-phase-0.md) | SEO/GEO bootstrap: Phase 0 before any frontend dev | accepted | Public frontend |
| [0036](0036-keyboard-shortcuts-full-coverage.md) | Keyboard shortcuts: full coverage + command palette | accepted | Any interface |
| [0037](0037-sidebar-information-architecture.md) | Sidebar: intents, max 7, lead feature | accepted | Back-office + front |
| [0040](0040-per-project-design-context.md) | `DESIGN.md`, `PRODUCT.md`, and the Surface-mode taxonomy | accepted | Frontend projects |
| [0060](0060-diagram-design-reference-system.md) | `diagram-design` as the visual reference system | accepted | Diagrams |
| [0061](0061-taste-anti-slop-design-dials.md) | `taste`: anti-slop dials and visual styles | accepted | Frontend |
| [0068](0068-hicks-law-action-hierarchy.md) | Hick's Law: on-screen action hierarchy | accepted | Any interface |
| [0071](0071-perceived-performance-responsiveness.md) | Perceived performance: immediate responsiveness and success confirmation | accepted | Any interface |
| [0072](0072-ai-visitor-simulation-ux-team-dev.md) | `ai-visitor-simulation`: a hybrid UX simulation, wired into `team-dev` | accepted | Projects with an interface |
| [0086](0086-direct-manipulation-autosave-skeleton-inline-edit.md) | Direct manipulation: autosave by default, mandatory skeleton over a generic spinner, spreadsheet-style inline table editing | accepted | Projects with an interface |

## Backend, API, and infrastructure

| # | Title | Status | Scope |
| --- | --- | --- | --- |
| [0004](0004-api-response-semantic-codes.md) | Semantic HTTP codes and a unified response format | accepted | API |
| [0006](0006-resilience-under-load.md) | Resilience under load: mandatory checklist | accepted | Back + infra + mobile |
| [0031](0031-dto-architect-single-source-of-truth.md) | DTO Architect: the single source of truth for DTO conventions | accepted | Cross-stack |
| [0041](0041-infrastructure-done-definition-consumer.md) | Infra "done": service + consumer + proof | accepted | Infra |
| [0067](0067-logging-architect-cross-cutting-skill.md) | Logging Architect: a cross-cutting skill instead of one per stack | accepted | Cross-stack |
| [0042](0042-monorepo-extraction-to-shared.md) | Monorepo: extract to `shared/` before duplicating | accepted | Monorepos |
| [0043](0043-new-service-test-harness-inheritance.md) | New service: inherit the test harness from the sibling | accepted | Monorepos |

## Working method

| # | Title | Status | Scope |
| --- | --- | --- | --- |
| [0008](0008-upfront-alignment.md) | Upfront alignment: before any non-trivial change | accepted | All projects |
| [0009](0009-unlazy-acceptance-gates.md) | Unlazy: acceptance gates before any substantial task | accepted | All projects |
| [0019](0019-session-hygiene-context-compaction.md) | Session hygiene and context compaction | accepted | Sessions |
| [0028](0028-ponytail-minimal-code.md) | Ponytail: minimal-code discipline before writing | accepted | Any code |
| [0029](0029-karpathy-guidelines-guardrails.md) | Karpathy Guidelines: behavioral guardrails | accepted | Any code |
| [0030](0030-spec-driven-development.md) | Integrated Spec-Driven Development (SDD) workflow | accepted | Product chain |
| [0038](0038-retro-environment-retrospective.md) | Retro: end-of-session environment retrospective | accepted | Sessions |
| [0046](0046-subagent-discipline-mcp-hygiene.md) | Subagent discipline and MCP hygiene | accepted | Sessions |
| [0056](0056-project-bootstrap-kit.md) | The project-bootstrap kit produced by `project-bootstrap-agent` | accepted | New projects |
| [0070](0070-project-bootstrap-legal-compliance-track.md) | `project-bootstrap-agent`: a conditional legal-compliance track (complements 0056) | accepted | New projects |
| [0076](0076-shared-country-md-jurisdiction.md) | `.claude/country.md`, a jurisdiction file shared between `legal-pages`/`compliance-officer`/`dpo-toolkit` | accepted | dpo-toolkit, legal-pages, project-bootstrap-agent |
| [0077](0077-token-bucket-quota-and-business-model.md) | Token bucket quota and business model (free / freemium / paid) per application | accepted | upfront alignment, sales-offers-agent, laravel-api |
| [0078](0078-payment-safeguards.md) | Mandatory payment safeguards (confirmation, idempotency, subscriptions, anti-fraud, card testing) | accepted | payments, backend-agent, frontend-agent, laravel-developer, react-developer |
| [0079](0079-develop-main-workflow.md) | Git workflow: GitHub carries only `develop` and `main`, one `develop` → `main` PR for each batch (replaces 0020 for branches and PR) | accepted | pre-tool-use.sh, git-workflow, ship-chain, all repos |
| [0080](0080-modern-web-guidance.md) | Up-to-date web guides: `modern-web-guidance` as a wrapper skill, pinned CLI, telemetry off, consent | accepted | modern-web-guidance, frontend-agent, team-dev |
| [0082](0082-archify-and-code-cycles.md) | Nodes and loops of the code: `archify` as a wrapper of a pinned clone outside the repository, in-house `code-cycles` for PHP and C# | accepted | archify, code-cycles, team-dev, architecture-agent |
| [0083](0083-baseline-for-projects-with-user-accounts.md) | Mandatory baseline for projects with user accounts: privacy policy, data deletion, cancellation, breach plan, accessibility, hashing (partially supersedes 0070) | accepted | All projects with accounts |
| [0084](0084-own-icon-family.md) | Own icon family drawn with `icon-design`, Lucide as fallback, migration plan for animated icons (partially supersedes 0007) | accepted | All projects |
| [0085](0085-mandatory-authentication.md) | Mandatory authentication requirements: confirmed email, leaked-password check, 12 characters with composition, CAPTCHA, automatic sign-out, restricted API keys, fraud detection (completes 0083 and 0078) | accepted | Projects with accounts |

## Orchestration — agents and skills

| # | Title | Status | Scope |
| --- | --- | --- | --- |
| [0014](0014-3-level-orchestration-architecture.md) | 3-level orchestration architecture | accepted | Ecosystem |
| [0015](0015-skill-router-weighted.md) | Centralized Skill Router with a weighted strategy | accepted | Ecosystem |
| [0016](0016-model-tiering-haiku-sonnet-opus.md) | Model tiering: Haiku / Sonnet / Opus | accepted | All skills |
| [0018](0018-skill-invocation-log.md) | Structured logging of skill selection | accepted | Observability |
| [0021](0021-mandatory-skill-md-frontmatter.md) | Mandatory frontmatter metadata in SKILL.md | accepted | All skills |
| [0025](0025-canary-instruction-drift-detection.md) | Canary: instruction-drift detection | accepted — word changed by 0065 | All sessions |
| [0047](0047-subagent-stop-isolation.md) | `<SUBAGENT-STOP>`: isolating root-agent instructions | accepted | Bootstraps |
| [0049](0049-personal-agents-registry.md) | The `personal-agents.json` registry and PO creation | accepted | Personal POs |
| [0050](0050-skill-md-writing-conventions.md) | SKILL.md writing conventions outside the frontmatter | accepted | All skills |
| [0052](0052-business-entry-points-outside-team-dev.md) | Business entry points outside the `team-dev` hierarchy | accepted | ICT + procurement |
| [0054](0054-project-specific-domain-skills.md) | Project-specific domain skills in the global config | accepted | Creativity-theory, pilgrimage |

## Environment and configuration

| # | Title | Status | Scope |
| --- | --- | --- | --- |
| [0017](0017-security-modes-safe-dev-audit.md) | Security modes: safe / dev / audit | accepted | All sessions |
| [0020](0020-workflow-git-conventional-commits.md) | Global Git workflow and Conventional Commits | partially superseded by 0079 (branches and PR) | All repos |
| [0073](0073-local-validation-before-pr.md) | Mandatory local validation before any Pull Request (complements 0020) | accepted | All repos |
| [0022](0022-context7-up-to-date-documentation.md) | Context7 MCP: systematic up-to-date documentation | accepted | Third-party libraries |
| [0023](0023-hugging-face-mcp-image-video.md) | Hugging Face MCP: image / video generation | accepted | Media |
| [0024](0024-memory-system-primer-hindsight.md) | Cross-session memory system | accepted | Ecosystem |
| [0026](0026-global-hooks-stop-pretooluse.md) | Global hooks (SessionStart, Stop, PreToolUse) | accepted — amended 2026-09-17 | Global config |
| [0027](0027-temporary-file-hygiene.md) | Temporary file hygiene | accepted | All projects |
| [0048](0048-source-repo-mirror-of-claude-dir.md) | The source repo as a versioned mirror of `~/.claude` | **§2 superseded by 0062** | Ecosystem |
| [0051](0051-shared-memory-logs-private-tag.md) | `<private>` and collision-safe shared-log writes | accepted | Memory + logs |
| [0053](0053-mcp-fleet-selective-activation.md) | The MCP fleet: a versioned scope and selective activation | accepted | MCP tooling |
| [0057](0057-memory-and-reports-naming.md) | Naming conventions for memory and reports | accepted | Memory |
| [0062](0062-claude-dir-is-a-git-checkout.md) | `~/.claude` is a git checkout, not a copy | accepted | Ecosystem |
| [0063](0063-mit-license-shared-publication.md) | MIT license and contribution governance | accepted | Shared repo |
| [0064](0064-personas-named-by-function-personal-overlay-repo.md) | Personas named by function, an overlaid repo for personal profile | accepted | `~/.claude` |
| [0065](0065-slimming-down-claude-md.md) | Slimming down the steering file: one rule, one source | accepted | Instructions |
| [0066](0066-api-finder-static-snapshot.md) | `api-finder`: a static snapshot rather than a runtime clone | accepted | Skills |

## Domain-specific

| # | Title | Status | Scope |
| --- | --- | --- | --- |
| [0055](0055-public-procurement-conventions.md) | Public-procurement domain conventions | accepted — dated thresholds | Illustrated with one EU jurisdiction |

---

## Dependency chains worth knowing

Some ADRs complement each other and read together:

- **Orchestration** — 0014 (hierarchy) → 0015 (router) → 0047 (leaf isolation) → 0052 (ICT/procurement exception)
- **Cold review** — 0081 (`goldfish-*`, context isolation) completes 0014 (hierarchy) and 0046 (one level of subagents)
- **Session cost** — 0016 (tiering) + 0019 (compaction) + 0046 (subagents & MCP) + 0053 (the MCP fleet)
- **Skills** — 0021 (frontmatter) + 0050 (SKILL.md body)
- **Memory** — 0024 (system) + 0051 (`<private>`, collision-safe) + 0057 (naming)
- **Before execution** — 0008 (alignment, before deciding) then 0009 (gates, before implementing)
- **Monorepo** — 0042 (duplication) + 0043 (test harness)
- **Secrets & config** — 0002 (secrets) + 0026 (hooks) + 0058 (permissions)
- **Git workflow** — 0020 (Conventional Commits) → 0079 (GitHub carries only develop and main) + 0073 (local validation before a push or a PR)
- **Legal compliance** — 0069 (multi-jurisdiction `legal-pages`) → 0070 (`project-bootstrap-agent` bootstrap, complements 0056) → 0076 (shared `country.md`, `dpo-toolkit` register/DPIA) → 0083 (mandatory baseline for projects with accounts)
- **Perceived UX before production** — 0071 (responsiveness/confirmation) + 0072 (AI visitor simulation), both complementary to 0003/0005/0006/0011 without duplicating them
