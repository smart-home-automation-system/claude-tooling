# claude-tooling

Claude Code plugin marketplace for the
[smart-home-automation-system](https://github.com/smart-home-automation-system) organization.

Contains the `smart-home` plugin with skills shared across all repositories:

| Skill | Purpose |
|---|---|
| `new-service` | Scaffold a complete new Spring Boot microservice (pom, Dockerfile, workflows, README, CLAUDE.md, GitHub repo) |
| `new-library` | Scaffold a new shared Maven library (GitHub Packages release flow) |
| `service-review` | Review code against organization conventions (reactive rules, shared libs, contracts, versions) |
| `release` | Guided release checklist for services (Docker Hub) and libraries (GitHub Packages) |
| `cleanup-releases` | Prune old GitHub releases + GitHub Packages versions of a shared library — keep only the 3 newest (git tags untouched, consumer poms checked first) |
| `cleanup-dockerhub` | Prune all Docker Hub repos of the account — keep the 2 newest version tags + `latest` per repo; full deletion plan accepted by the user first (k8s manifests checked) |
| `sync-org-docs` | Keep `organization.md` and the org profile README in sync with reality |
| `deps-update` | Audit dependency versions across all workspace repos, plan upgrades |
| `update-readme` | Bring a repo README up to org standard: badges, description, API docs |
| `sync-bruno` | Keep the Bruno collection (`D:\OneDrive\Bruno\home`) in sync with the services' endpoints, following its conventions; every change shown to and accepted by the user before it is written |
| `waste-schedule` | Import the yearly waste collection schedule from a photo of the leaflet: read, checked, the whole table accepted by the user, one write of the year to `database-service`, read back and compared |
| `jira-backlog` | Feature description → scoped Jira tasks with DoD checklists, created in the HAS backlog after user acceptance (credentials in `<workspace>/.env`, read only by `organization-repository/claude/scripts/jira-api.sh` — see `organization-repository/claude/SETUP.md` 4a) |
| `jira-sprint` | Monthly sprint management on the HAS board: status, close at ≥7 Done, carry-over into a new element-named sprint, top-up to ≥10 tasks with the user |
| `quality-gate` | DoD gate for a task: judge which items apply, verify the rest with evidence (PRs, CI, releases, docs), report pass/fail; ticks checkboxes in Jira after confirmation |

## Installation

Once, on any machine:

```
/plugin marketplace add smart-home-automation-system/claude-tooling
/plugin install smart-home@smart-home-tooling
```

For local development of the skills, add the marketplace from the workspace path instead:

```
/plugin marketplace add /path/to/workspace/claude-tooling
```

Enable the plugin globally (all projects) in `~/.claude/settings.json` so the skills are
available in every repository of the workspace.

## Assumptions

The skills assume the standard workspace layout: all organization repositories cloned side
by side, with the shared context in `organization-repository/claude/organization.md`
(see `organization-repository/claude/SETUP.md`).
