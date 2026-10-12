# Wiki - Container AppStore Documentation

> **Versione documentata: v1.1.5** (main @ `e75a42b`, 07-10-2026).
> Ultima release pubblicata: [v1.1.4](https://github.com/tosolini/appstore/releases/tag/v1.1.4) (30-09-2026).
> Branch attivi: `main`, `release/1.1.5`. Zero issue/PR aperte al 12-10-2026.

Welcome to the Container AppStore documentation. Here you'll find comprehensive guides for getting started, configuration, and usage.

Container AppStore Bridge **v1.1.5** is a Docker app store with dual-backend support (Portainer + Arcane), resilient **GitHub and Docker Hub app importing**, full backup/restore, a tabbed imports management page, a **New apps** page with version snapshots, and a premium dark-first UI.

Browse and deploy containerized applications from CasaOS-compatible app stores (or any custom Git repository) to your chosen container management platform.

## Getting Started

- **[Getting Started Guide](Getting-Started.md)** - Installation and first steps
  - Prerequisites and installation methods (Docker Compose + local dev)
  - `Makefile` shortcuts (`make up/down/build/rebuild/logs/shell/ps`)
  - Accessing the dashboard (`http://localhost:8888`, `/docs`, `/redoc`)
  - Browsing available apps + favorites
  - Quick backend setup (Portainer or Arcane)
  - Persistent data (`./data/appstore.db` + `appstore_cache` volume)
  - Production deploy via GHCR (`ghcr.io/tosolini/appstore`)

## Core Guides

### [Portainer Setup Guide](Portainer-Setup.md)
Learn how to integrate Container AppStore with Portainer for app deployment.
- Creating API tokens in Portainer
- Finding your endpoint ID
- Configuring SSL verification
- Testing the connection
- Troubleshooting connection issues

### [Arcane Setup Guide](Arcane-Setup.md)
Learn how to integrate Container AppStore with Arcane for app deployment.
- Creating API keys in Arcane
- Finding your environment ID
- Configuring the connection
- Testing and troubleshooting

### [Settings Guide](Settings-Guide.md)
Complete reference for all Container AppStore settings.
- **Backend Selection**: Portainer vs Arcane (`ACTIVE_BACKEND=auto|portainer|arcane`)
- **Portainer Settings**: Mock mode vs Real mode
- **Arcane Settings**: Connection configuration
- **Repository Management**: Add, enable, disable repositories
- **Synchronization**: Manual and automatic sync (`GIT_SYNC_INTERVAL`)
- **Cache Management**: View, clear, and optimize cache
- **Imports, Backup & Reset**: GitHub/Docker Hub imports, full backup, reset to default
- API reference for all settings endpoints

### [App Installation Guide](App-Installation.md)
Step-by-step guide for discovering and installing applications.
- Discovering apps via UI and API (search, category, pagination, `/new`, favorites)
- Viewing app details and configuration
- Architecture compatibility warnings
- Understanding port mappings, volumes, and environment variables
- Deploying apps with custom settings (dynamic deploy form)
- Monitoring deployments
- Common scenarios and troubleshooting

### [Repository Management](Repository-Management.md)
Manage app sources for the catalog.
- Default repositories (CasaOS, LinuxServer, BigBear, Coolstore)
- Adding, updating, and deleting repositories
- Priority and search order (100 / 98 / 96 / 95)
- Repository structure
- `REPOSITORIES` env var as JSON array

### [Imports Guide (GitHub + Docker Hub)](Imports-Guide.md)
Import any app into the catalog — **new in v1.1.x**.
- GitHub imports: `docker-compose.yml` / `Dockerfile` variants, API + git fallback, canonical dedup
- Docker Hub imports: `hub.docker.com/r/...` + official `hub.docker.com/_/...`, compose-from-description or generated stack
- Imports page (`/imports`) with GitHub / Docker Hub tabs, search + pagination
- Per-app Resync, error modal, debug badges (`github-api`, `git-fallback`, `dockerhub-generated`, …)
- `GITHUB_TOKEN` tip to avoid rate-limit 403s

### [Backup & Restore](Backup-Restore.md)
Full catalog backup without GitHub/Docker Hub calls — **new in v1.1.3+**.
- Export full backup (`.tar.gz` with compose + images + metadata, covers both sources)
- One-click restore (no rate-limit issues, legacy `.json` still accepted)
- Full Reset to Default (restores bundled `github-imports-backup.tar.gz`)
- Auto-populate on first boot + auto-merge on redeploy
- Snapshots (`/new` page, NEW badges, nav counter)

## FAQ & Troubleshooting

| Issue | Guide |
|-------|-------|
| Can't connect to Portainer | [Portainer Setup - Troubleshooting](Portainer-Setup.md#troubleshooting) |
| Can't connect to Arcane | [Arcane Setup - Troubleshooting](Arcane-Setup.md#troubleshooting) |
| Apps not loading | [Settings Guide - Cache Issues](Settings-Guide.md#common-cache-issues) |
| Port conflicts during deployment | [App Installation - Scenario 2](App-Installation.md#scenario-2-custom-port-port-conflict) |
| Wrong backend being used | [Settings Guide - Backend Selection](Settings-Guide.md#backend-selection) |
| SSL certificate errors | [Portainer Setup - SSL Errors](Portainer-Setup.md#ssl-certificate-errors) |
| GitHub import 403 rate-limit | [Imports Guide - GITHUB_TOKEN](Imports-Guide.md#github-token-optional-but-recommended) |
| Imported app outdated | [Backup & Restore - Resync](Backup-Restore.md#resync-di-una-singola-app) |
| SPA refresh 404 on `/imports`, `/app/...` | Fixed in v1.1.x — backend serves SPA fallback, deep links work |
| Broken app icons | Fixed in v1.1.x — automatic placeholder fallback |

## Quick Reference

### API Endpoints

**Backend & Settings**
```bash
GET    /health                            # Health check (includes version 1.1.5)
GET    /status                            # Sync status + apps_loaded
GET    /api/settings/backend              # Get active backend
POST   /api/settings/backend/select       # Switch backend
GET    /api/settings/portainer            # Get Portainer config
GET    /api/settings/portainer-mode       # Get current mode
POST   /api/settings/portainer-mode/toggle # Toggle mock/real
GET    /api/settings/cache/status         # Get cache info
POST   /api/settings/cache/clear          # Clear and resync
```

**Repositories**
```bash
GET    /api/repositories                # List repositories
POST   /api/repositories                # Add repository
PUT    /api/repositories/{id}           # Update repository
DELETE /api/repositories/{id}           # Delete repository
POST   /api/repositories/{id}/sync      # Manually sync
```

**Apps**
```bash
GET    /apps                            # List apps
GET    /apps/search?q=query             # Search apps
GET    /apps/{app_id}                   # Get app details
POST   /apps/{app_id}/deploy            # Deploy app
GET    /health                          # Health check
```

**Imports — GitHub (v1.1.3+)**
```bash
GET    /api/imports/github                        # List GitHub imports
POST   /api/imports/github                        # Import repos {"repositories": ["https://github.com/owner/repo", ...]}
GET    /api/imports/github/export?format=json|urls|full  # Export
POST   /api/imports/github/restore                # Restore full backup (multipart upload)
POST   /api/imports/github/reset                  # Reset to bundled defaults
POST   /api/imports/github/{id}/resync            # Resync one import
POST   /api/imports/github/by-app/{app_id}/resync # Resync from detail page
POST   /api/imports/github/snapshot               # Record catalog baseline
GET    /api/imports/github/new                    # Apps added since previous version
GET    /api/imports/github/new-ids                # IDs for NEW badges
DELETE /api/imports/github/{id}                  # Delete one import
```

**Imports — Docker Hub (v1.1.4+)**
```bash
GET    /api/imports/dockerhub                        # List Docker Hub imports
POST   /api/imports/dockerhub                        # Import {"repositories": ["https://hub.docker.com/r/ns/repo", "https://hub.docker.com/_/nginx"]}
POST   /api/imports/dockerhub/{id}/resync            # Resync one image
POST   /api/imports/dockerhub/by-app/{app_id}/resync # Resync from detail page
DELETE /api/imports/dockerhub/{id}                  # Delete one import
```

Full interactive docs at `/docs` (Swagger) when the server is running.

### Environment Variables

| Variable | Default | Purpose |
|----------|---------|---------|
| `HOST` | 0.0.0.0 | Bind address |
| `PORT` | 8888 | API port |
| `CACHE_DIR` | /app/cache | Cache location (volume `appstore_cache`) |
| `GIT_SYNC_INTERVAL` | 604800 | Sync interval (seconds, 7 days) |
| `REPOSITORIES` | see `docker-compose.yml` | JSON array of repos (name, url, branch, priority, enabled) |
| `ACTIVE_BACKEND` | auto | Backend selection: `portainer`, `arcane`, or `auto` |
| `PORTAINER_BASE_URL` | http://host.docker.internal:9443 | Portainer URL |
| `PORTAINER_API_KEY` | - | Portainer API key |
| `PORTAINER_ENDPOINT_ID` | 3 | Portainer endpoint ID |
| `PORTAINER_VERIFY_SSL` | false | Verify SSL certs for Portainer |
| `MOCK_MODE` | false | Enable mock mode (Portainer) |
| `ARCANE_BASE_URL` | - | Arcane URL |
| `ARCANE_API_KEY` | - | Arcane API key |
| `ARCANE_ENVIRONMENT_ID` | 0 | Arcane environment ID |
| `ARCANE_VERIFY_SSL` | false | Verify SSL certs for Arcane |
| `ARCANE_MODE` | auto | Arcane mode (auto/real/mock) |
| `GITHUB_TOKEN` | - | GitHub PAT to avoid API rate-limit 403s during imports |
| `APPSTORE_IMAGE` | ghcr.io/tosolini/appstore:latest | Image used by `docker-compose.prod.yml` (e.g. `:v1.1.5`) |
| `DEBUG_MODE` | false | Enable debug logs |

Persistent data:

| Mount | Path in container | Stores |
|-------|-------------------|--------|
| `./data/` | `/app/data` | SQLite DB (`appstore.db`: settings, repos, deploy logs, encryption key, favorites) |
| `appstore_cache` | `/app/cache` | Cloned Git repos (app metadata) |

### Version history (recent)

- **v1.1.5** (main, 07-10-2026): security hardening — `vue` 3.5.39 → **3.5.43** (GHSA-g2v6-rqmx-r4w6), `source-map-js` 1.2.1 → **1.2.2** (GHSA-68fv-2mgg-jv7q). `npm audit` 0 vuln. Version alignment frontend + backend `/health`.
- **v1.1.4** (release 30-09-2026): Docker Hub importer + Imports tabs + unified backup; security `axios` → **1.20.0**, `GitPython` → **3.1.62**; fix token leakage to Docker Hub, CodeQL ReDoS + stack-trace fixes.
- **v1.1.3**: tar.gz backups, full catalog loading, detail side tabs.
- **v1.1.1 / v1.1.0**: snapshots, NEW badges, premium dark-first UI.

See [Releases](https://github.com/tosolini/appstore/releases) for full notes.

## Development & Contributing

Interested in contributing to Container AppStore? Check out:
- GitHub Repository: [tosolini/appstore](https://github.com/tosolini/appstore)
- Architecture: `frontend/` (Vue 3 SPA + Vite) + `src/` (FastAPI: `main.py`, `portainer/`, `arcane/`, `github_import/`, `dockerhub_import/`, `parsers/`, `git_sync/`, `db/`, `models/`, `security/`)
- Issues: Report bugs or request features
- Pull Requests: Submit improvements

## Support

- Read the relevant guide above
- Open an issue on GitHub
- Check existing issues for solutions

## Navigation

| | |
|---|---|
| ← [Back to Main README](README.md) | [Getting Started Guide →](Getting-Started.md) |
