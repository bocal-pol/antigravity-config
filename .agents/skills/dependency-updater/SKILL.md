---
name: dependency-updater
description: "Analyzes outdated dependencies, proposes safe upgrades, flags breaking changes. Auto-invoke on mention of: outdated dependencies, npm update, pip upgrade, package updates, outdated dependencies."
model: claude-haiku-5-5
user-invocable: true
type: utility
priority: low
scope: cross
dependencies: []
conflicts: []
---

# Dependency Updater

Audit of outdated dependencies with criticality classification and ready-to-use update commands.

## Optional input (if invoked from release-agent)

Receive: manifest paths. Return the report without writing a file.

## Workflow

### Phase 1 — Detection and audit

Check for manifests via Bash, then run the matching tool:

- `package.json` present → `npm outdated --json 2>/dev/null || true` — ⚠️ if output is empty or invalid: log `⚠️ npm unavailable` and continue
- `requirements.txt` present → `pip list --outdated --format=json 2>/dev/null` — ⚠️ if error: log `⚠️ pip unavailable` and continue
- `composer.json` present → `composer outdated 2>/dev/null` — ⚠️ if error: log `⚠️ composer unavailable` and continue

If no manifest is found: display `⚠️ No dependency manifest detected` and stop.

### Phase 2 — Criticality classification

- **MAJOR**: major version bump — potential breaking change
- **MINOR**: minor version bump — new features, backward-compatible
- **PATCH**: patch version bump — bugfix or security fix

### Phase 3 — Structured report

```
## Dependency Report — YYYY-MM-DD

### MAJOR (potential breaking changes)
| Package | Current | Available | Notes |
|---------|--------|-----------|-------|

### MINOR
| Package | Current | Available | Notes |

### PATCH
| Package | Current | Available | Notes |

### Update commands
# Safe PATCH updates
npm update [packages]

# MINOR — check changelogs
npm install package@latest

# MAJOR — migration required
# See changelogs before applying
```

**Composer in a container**: `docker run composer:2` on a repository that declares a `path` repository needs `shared/` mounted on `/var/www/shared` (otherwise: "url supplied for the path does not exist"). To update one package, transitive packages included: `composer update <package> --no-install --ignore-platform-reqs`.

### Phase 4 — Conditional persistence

- **Standalone**: create the folder via Bash (`mkdir -p reports/dependency-updater`), write `reports/dependency-updater/YYYY-MM-DD_dependency-updater.md`
- **Orchestrated from release-agent**: return the Markdown content without writing
</content>
