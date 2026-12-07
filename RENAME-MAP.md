# Rename Map

Mapping from the source configuration's original names (some French, some code names/personas) to
this repository's clear English names.

Populated incrementally as each porting pass completes. See `PORTING-NOTES.md` for overall port
status.

## Agents

39 real agents ported, 20 pure aliases eliminated (an alias had no instructions of its own — it
only delegated to the real agent; merging it loses nothing).

| Original name | New name | Notes |
| --- | --- | --- |
| algorave-agent (alias) | algorave-agent | Alias eliminated, zack-delarocha-agent's content became the canonical file under this name |
| arcade-agent | game-dev-agent | — |
| architecture-agent (alias) | architecture-agent | Alias eliminated, vitruve-agent's content became the canonical file under this name |
| argus-agent | qa-lead-agent | — |
| atlas-agent | infrastructure-agent | — |
| avocat-du-diable-agent | devils-advocate-agent | — |
| backend-agent | backend-agent | Already clear, kept as-is |
| bard-agent | game-master-agent | Persona merges tabletop RPG + camp cooking |
| bard-chef-agent (alias) | — | Pure alias of bard-agent, eliminated |
| bolt-agent | sprint-agent | — |
| boussole-agent | product-agent | — |
| canaveral-agent | release-agent | — |
| cerbere-agent | security-agent | — |
| commercial-agent | sales-offers-agent | — |
| communication-agent | public-communications-agent | — |
| compostel-agent | pilgrimage-route-agent | References the Camino de Santiago |
| consultant-agent | paid-consultant-agent | — |
| coordination-agent (alias) | coordination-agent | Alias eliminated, maestro-agent's content became the canonical file under this name |
| data-agent (alias) | data-agent | Alias eliminated, pythie-agent's content became the canonical file under this name |
| design-agent (alias) | design-agent | Alias eliminated, iris-agent's content became the canonical file under this name |
| directeur-creatif-agent | creative-director-agent | — |
| documentation-agent (alias) | documentation-agent | Alias eliminated, gutenberg-agent's content became the canonical file under this name |
| formateur-agent | trainer-agent | — |
| forge-agent | cli-forge-agent | New in this pass; `cli-anything` and `cli-hub` skills keep their names |
| frontend-agent | frontend-agent | Already clear, kept as-is |
| gamedev-agent (alias) | — | Pure alias of arcade-agent, eliminated |
| gutenberg-agent | documentation-agent | — |
| hermes-agent | integration-agent | — |
| ict-agent | ict-agent | Already clear, kept as-is |
| infra-agent (alias) | — | Pure alias of atlas-agent, eliminated |
| integration-agent (alias) | integration-agent | Alias eliminated, hermes-agent's content became the canonical file under this name |
| iris-agent | design-agent | — |
| itops-agent (alias) | — | Pure alias of sentinelle-agent, eliminated |
| maestro-agent | coordination-agent | — |
| marches-agent | public-procurement-agent | — |
| mentor-agent | mentor-agent | Already clear, kept as-is |
| mobile-agent (alias) | mobile-agent | Alias eliminated, nomade-agent's content became the canonical file under this name |
| nomade-agent | mobile-agent | — |
| pdg-agent | ceo-decision-agent | — |
| policier-agent | legal-compliance-agent | — |
| pr-review-agent (alias) | pr-review-agent | Alias eliminated, themis-agent's content became the canonical file under this name |
| product-agent (alias) | product-agent | Alias eliminated, boussole-agent's content became the canonical file under this name |
| pythie-agent | data-agent | — |
| qa-agent (alias) | — | Pure alias of argus-agent, eliminated |
| quartermaster-agent (alias) | — | Pure alias of survivaliste-agent, eliminated |
| race-engineer-agent (alias) | — | Pure alias of schumi-agent, eliminated |
| release-agent (alias) | release-agent | Alias eliminated, canaveral-agent's content became the canonical file under this name |
| rh-agent | hr-agent | — |
| schumi-agent | race-engineering-agent | — |
| security-agent (alias) | security-agent | Alias eliminated, cerbere-agent's content became the canonical file under this name |
| sensei-agent | productivity-coach-agent | — |
| sentinelle-agent | it-operations-agent | — |
| socle-agent | project-bootstrap-agent | — |
| socratique-agent | socratic-method-agent | — |
| sprint-agent (alias) | sprint-agent | Alias eliminated, bolt-agent's content became the canonical file under this name |
| survivaliste-agent | survival-logistics-agent | — |
| szikra-agent | creativity-theory-agent | "Szikra" = "spark" in Hungarian |
| themis-agent | pr-review-agent | — |
| vitruve-agent | architecture-agent | — |
| zack-delarocha-agent | algorave-agent | — |

Not ported: `team-dev` and `team-selector` are skills (`skills/team-dev/`, `skills/team-selector/`),
not agent files — they're handled by the skills porting pass, not this one.
`family-context` (scope: personal) is excluded entirely, per the shared anonymization rule.

## Skills

All 196 skills ported. Nearly all kept their original name (already in kebab-case, already
descriptive); only 3 were renamed for clarity or naming consistency with other ported skills.

| Original name | New name | Notes |
| --- | --- | --- |
| arcade-router | game-dev-router | English name, kept its `references/routing-table.md` file |
| croquis-editorial | editorial-sketch | English name, kept its 6 `references/` files |
| human | structure-humanizer | Describes what it does: it rewrites the structure of a text, not its surface (that is `no-ai-slop`) |
| investigue | investigate | English name |
| no | encode-correction | The short name "no" (as in "no, do it like this") doesn't translate; renamed to describe what it does — encoding a behavior correction |
| team-dev | team-dev | Already English, kept as-is — confirmed ported with all flags translated |
| team-selector | team-selector | Already English, kept as-is |
| unlazy | unlazy | Already English, kept as-is |
| areopage | areopage | Proper noun, kept as-is |
| dpo-toolkit | dpo-toolkit | Already English, kept as-is |

## Skills added after the first pass — Codex delegation

Five skills added on 2026-11-19. All kept their source names (already English, already descriptive).

| Original name | New name | Notes |
| --- | --- | --- |
| codex-bridge | codex-bridge | Already English, kept as-is. Its scripts are in `scripts/` |
| codex-delegate | codex-delegate | Already English, kept as-is |
| codex-review | codex-review | Already English, kept as-is. Modes translated: `rapport` → `report`, `second-avis` → `second-opinion`, `docs` → `docs` |
| codex-explore | codex-explore | Already English, kept as-is |
| transfer | transfer | Already English, kept as-is |

## Skill added after the Codex pass — UX details audit

One skill added on 2026-11-25. It kept its source name (already English, already descriptive).

| Original name | New name | Notes |
| --- | --- | --- |
| ux-details-audit | ux-details-audit | Already English, kept as-is. Its script is in `scripts/` |
| skill-gap-analyzer | skill-gap-analyzer | New. Already English, kept as-is. Its script is in `scripts/` |
| ship-chain | ship-chain | New. Already English, kept as-is |
| submodule-ci | submodule-ci | New. Already English, kept as-is |
| sync-claude-home | sync-claude-home | New. Already English, kept as-is |
| instagram-* (13 skills) | instagram-* | Instagram pack. Already English, kept as-is. Scripts and data files sit in each skill folder |

## Skills added after the modern-web pass — Goldfish family

Eight skills added on 2026-12-04. All kept their source names (functional name kept).

| Original name | New name | Notes |
| --- | --- | --- |
| goldfish-bootstrap | goldfish-bootstrap | Functional name kept. Templates and schema in `references/` |
| goldfish-brainstorm | goldfish-brainstorm | Functional name kept |
| goldfish-draft | goldfish-draft | Functional name kept. Template in `references/` |
| goldfish-drift-report | goldfish-drift-report | Functional name kept |
| goldfish-lite | goldfish-lite | Functional name kept |
| goldfish-resolve | goldfish-resolve | Functional name kept |
| goldfish-review | goldfish-review | Functional name kept. Personas, standards, `execution-rules.md`, `NOTICE.md`, and `LICENSE` sit in its folder |
| goldfish-review-loop | goldfish-review-loop | Functional name kept |
| desktop-ui | desktop-ui | Functional name kept |
| delegation-haiku | delegation-haiku | Functional name kept |

## Skills added after the Goldfish pass — code map

Two skills added on 2026-12-07. Both kept their source names (functional name kept). The repository has 328 skills on disk after this pass.

| Original name | New name | Notes |
| --- | --- | --- |
| archify | archify | Functional name kept. Wrapper of the archify package, cloned at a pinned commit into `~/.claude/vendor` (not in this repository) |
| code-cycles | code-cycles | Functional name kept. Its scripts, tests, and fixtures are in `scripts/` and are copied byte-identical from the source |
