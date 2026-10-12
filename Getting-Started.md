# Getting Started with Container AppStore

> **Versione: v1.1.5** — Dashboard at `http://localhost:8888`, API docs at `/docs`.

Welcome to Container AppStore! This guide will help you get started with the application quickly.

## Prerequisites

- Docker and Docker Compose (or `docker compose` command)
- Python 3.11+ (for local development)
- Node 20+ / npm (only to rebuild the Vue frontend manually)
- Git
- Portainer or Arcane (optional, for deployment features)
- Optional: a GitHub PAT (`GITHUB_TOKEN`) to avoid API rate-limit 403s during imports

## Installation

### Option 1: Docker Compose (Recommended)

The easiest way to get started is using Docker Compose:

```bash
# Clone the repository
git clone https://github.com/tosolini/appstore.git
cd appstore

# Copy environment template
cp .env.example .env

# Edit .env with your Arcane or Portainer details + optional GITHUB_TOKEN
# Then start:
docker compose up -d --build
```

The app will be available at `http://localhost:8888`
Swagger UI: `http://localhost:8888/docs`
ReDoc: `http://localhost:8888/redoc`

> **First boot:** the catalog auto-populates from the bundled `github-imports-backup.tar.gz` — no manual GitHub import needed. On redeploy with a newer image, newer bundled backups are auto-merged (new apps added, existing updated, manual imports never deleted).

### Option 2: Production (prebuilt GHCR image)

No local build needed — pulls `ghcr.io/tosolini/appstore`:

```bash
cp .env.example .env.production
# Edit .env.production, then:
docker compose -f docker-compose.prod.yml --env-file .env.production up -d
```

Override the image with `APPSTORE_IMAGE` (e.g. `APPSTORE_IMAGE=ghcr.io/tosolini/appstore:v1.1.5`).
CI builds and pushes the image automatically on push to `main`/`master`.

### Option 3: Local Development

If you want to run it locally for development:

```bash
# Clone repository
git clone https://github.com/tosolini/appstore.git
cd appstore

# Create virtual environment
python -m venv venv
source venv/bin/activate  # On Windows: venv\Scripts\activate

# Install dependencies
pip install -r requirements.txt

# Copy environment template
cp .env.example .env

# Run the application
python -m uvicorn src.main:app --reload --host 0.0.0.0 --port 8888
```

## Common Commands (Makefile)

A `Makefile` wraps the most common tasks:

```bash
make up        # Start containers in background
make down      # Stop and remove containers
make build     # Build the image
make rebuild   # Build → down → up (full restart with fresh image)
make restart   # Restart containers
make logs      # Follow API logs
make shell     # Interactive shell in the API container
make ps        # Container status
make frontend  # Rebuild Vue and hot-copy dist into the running container (no image rebuild)
make help      # List all commands
```

## Persistent Data

Data persists across restarts and image updates:

| Mount | Path in container | Stores |
|-------|-------------------|--------|
| `./data/` | `/app/data` | SQLite DB (`appstore.db`: settings, repos, deploy logs, encryption key, favorites) |
| `appstore_cache` | `/app/cache` | Cloned Git repositories (app metadata) |

To reset everything:

```bash
docker compose down -v
rm -rf data/
```

Or use **Full Reset to Default** in Settings to restore the bundled default catalog without wiping the DB.

## First Steps

### 1. Access the Dashboard

Open your browser and navigate to:
- **App**: http://localhost:8888 (Vue 3 SPA: Home, New apps, App detail, Settings, Imports)
- **API Documentation**: http://localhost:8888/docs
- **Alternative Documentation**: http://localhost:8888/redoc

> SPA deep links (`/settings`, `/app/...`, `/imports`, `/imports/github`, `/imports/dockerhub`, `/new`) work directly and on refresh — no 404.

### 2. Check Status

```bash
curl http://localhost:8888/health
curl http://localhost:8888/status
```

`GET /health` returns `version: "1.1.5"` plus `active_backend`, connection flags and `apps_loaded`.

### 3. Browse Available Apps

```bash
# List all apps
curl http://localhost:8888/apps

# List apps from a specific category
curl http://localhost:8888/apps?category=Backup

# Search for an app
curl http://localhost:8888/apps/search?q=syncthing

# Paginated
curl 'http://localhost:8888/apps?category=Backup&limit=20'
```

In the UI you can also:
- **Search + filter by category + paginate** long catalogs
- Mark **favorites** for quick access
- Open **New apps** (`/new`) to see apps added since the previous version (NEW badge + nav counter)
- Use the floating **Back to top** button on Browse / New once the list gets long

### 4. Configure a Backend (Optional)

To enable deployment features, configure either Portainer or Arcane:

#### Portainer

Set environment variables in `docker-compose.yml` / `.env`:
```yaml
PORTAINER_BASE_URL: https://host.docker.internal:9443
PORTAINER_API_KEY: your_api_key_here
PORTAINER_ENDPOINT_ID: 3
PORTAINER_VERIFY_SSL: "false"
```

See [Portainer Setup Guide](Portainer-Setup.md) for detailed instructions.

#### Arcane

Set environment variables in `docker-compose.yml` / `.env`:
```yaml
ARCANE_BASE_URL: http://arcane:3552
ARCANE_API_KEY: arc_your_api_key_here
ARCANE_ENVIRONMENT_ID: 0
ARCANE_VERIFY_SSL: "false"
ACTIVE_BACKEND: arcane
```

See [Arcane Setup Guide](Arcane-Setup.md) for detailed instructions.

### 5. Manage Repositories

Add, remove, or update app repositories through the Settings API:

```bash
# View current repositories
curl http://localhost:8888/api/repositories

# Add a new repository
curl -X POST http://localhost:8888/api/repositories \
  -H "Content-Type: application/json" \
  -d '{
    "name": "My Custom Apps",
    "url": "https://github.com/username/my-apps.git",
    "branch": "main",
    "priority": 100
  }'
```

Default bundled repos (see [Repository Management](Repository-Management.md)): CasaOS (100), LinuxServer (98), BigBear (96), Coolstore (95).

### 6. Import Custom Apps (v1.1.x)

Paste GitHub or Docker Hub URLs in **Settings** or the **Imports** page (`/imports` → GitHub / Docker Hub tabs):

```bash
# GitHub
curl -X POST http://localhost:8888/api/imports/github \
  -H 'Content-Type: application/json' \
  -d '{"repositories": ["https://github.com/owner/repo"]}'

# Docker Hub
curl -X POST http://localhost:8888/api/imports/dockerhub \
  -H 'Content-Type: application/json' \
  -d '{"repositories": ["https://hub.docker.com/r/msdeluise/plant-it-server", "https://hub.docker.com/_/nginx"]}'
```

> Tip: set `GITHUB_TOKEN` in `.env` to avoid GitHub API rate-limit 403s. Without it the importer falls back to shallow `git clone` / HTML metadata (slower but working). Docker Hub needs no token.

See [Imports Guide](Imports-Guide.md) and [Backup & Restore](Backup-Restore.md).

## Next Steps

- [Portainer Setup Guide](Portainer-Setup.md) - Configure Portainer integration
- [Arcane Setup Guide](Arcane-Setup.md) - Configure Arcane integration
- [Settings Guide](Settings-Guide.md) - Understand all settings and options
- [App Installation Guide](App-Installation.md) - Deploy apps using the AppStore
- [Repository Management](Repository-Management.md) - Add and manage app sources
- [Imports Guide](Imports-Guide.md) - Import GitHub / Docker Hub apps
- [Backup & Restore](Backup-Restore.md) - Export, restore, reset, snapshots

## Troubleshooting

### Container won't start
```bash
# Check logs
docker compose logs appstore-api

# Verify environment variables
docker compose config | grep -E "PORTAINER|ARCANE|ACTIVE_BACKEND"
```

### Apps not loading
- Ensure you have internet access for repository cloning
- Check that Git repositories are accessible
- Fresh installs auto-populate from the bundled backup — check logs for `github-imports-backup.tar.gz`
- See [Settings Guide](Settings-Guide.md) for cache management (`POST /api/settings/cache/clear`)

### Health check failing
- Verify the port 8888 is accessible
- Check container logs: `docker compose logs appstore-api`

### GitHub import 403 rate-limit
- Set `GITHUB_TOKEN` in `.env` and restart
- See [Imports Guide - GITHUB_TOKEN](Imports-Guide.md#github-token-optional-but-recommended)

## Support

For more help:
- Open an issue on GitHub
- Check the [Settings Guide](Settings-Guide.md)
