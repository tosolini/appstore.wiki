# Repository Management

> **Versione: v1.1.5** — default repos + `REPOSITORIES` env + sync via DB.

This guide covers managing app repositories in Container AppStore.

## Overview

Repositories are Git-based sources of container applications. The AppStore clones these repositories and parses their docker-compose files to build the app catalog. Settings are persisted in SQLite (`./data/appstore.db`), with `REPOSITORIES` env used to seed/update on boot.

Imported GitHub / Docker Hub apps live in the **same catalog** alongside repo apps (see [Imports Guide](Imports-Guide.md)).

## Default Repositories

The application comes with pre-configured repositories (see `docker-compose.yml` / `.env.example`):

| Repository | URL | Branch | Priority | Enabled (dev compose) | Enabled (prod / .env.example) |
|------------|-----|--------|----------|-----------------------|-------------------------------|
| **CasaOS AppStore** | `https://github.com/IceWhaleTech/CasaOS-AppStore.git` | `main` | 100 | true | false |
| **LinuxServer** | `https://github.com/WisdomSky/CasaOS-LinuxServer-AppStore.git` | `main` | 98 | false | false |
| **BigBear** | `https://github.com/bigbeartechworld/big-bear-casaos.git` | `master` | 96 | false | false |
| **Coolstore** | `https://github.com/WisdomSky/CasaOS-Coolstore.git` | `main` | 95 | false | false |

> Note: older docs listed priorities 100/90/80 for 3 repos. Since v1.1.x the bundled set is 4 repos with priorities **100 / 98 / 96 / 95**. Fresh installs are auto-populated from the bundled `github-imports-backup.tar.gz` instead of cloning all repos on first boot.

## Managing Repositories

### Via Web UI

1. Go to **Settings** → **App Repositories** (backend tabs group Portainer/Arcane settings separately)
2. View, add, enable/disable, or delete repositories
3. Click **"Sync Now"** to manually sync a repository
4. Use **Cache Management** → **Clear Cache & Resync** for a full refresh

### Via API

#### List Repositories

```bash
curl http://localhost:8888/api/repositories
```

#### Add a Repository

```bash
curl -X POST http://localhost:8888/api/repositories \
  -H "Content-Type: application/json" \
  -d '{
    "name": "My Custom Apps",
    "url": "https://github.com/username/my-apps.git",
    "branch": "main",
    "priority": 100,
    "enabled": true
  }'
```

#### Update a Repository

```bash
curl -X PUT http://localhost:8888/api/repositories/1 \
  -H "Content-Type: application/json" \
  -d '{"enabled": false}'
```

#### Delete a Repository

```bash
curl -X DELETE http://localhost:8888/api/repositories/1
```

#### Sync a Repository

```bash
curl -X POST http://localhost:8888/api/repositories/1/sync
```

## Repository Structure

Each repository should contain docker-compose app definitions. The expected structure:

```
repo-root/
├── apps/
│   ├── app-name/
│   │   ├── docker-compose.yml
│   │   └── icon.png (optional)
│   └── ...
└── ...
```

The GitHub importer (v1.1.x) is more flexible than classic repos: it also accepts non-standard compose names (`docker-compose.dev.yaml`, any `*.yml/*.yaml` in `docker/`), plus `Dockerfile` variants anywhere in the repo (see [Imports Guide](Imports-Guide.md)).

## Priority & Search Order

Repositories have a priority value (higher = higher priority). When you search for apps, results from higher-priority repositories appear first. Current defaults:

- CasaOS AppStore: **100**
- LinuxServer: **98**
- BigBear: **96**
- Coolstore: **95**

## Environment Variable Configuration

You can also configure repositories via the `REPOSITORIES` environment variable as a JSON array (used to seed/update the DB on startup):

```yaml
REPOSITORIES='[
  {"name": "CasaOS", "url": "https://github.com/IceWhaleTech/CasaOS-AppStore.git", "branch": "main", "priority": 100, "enabled": true},
  {"name": "LinuxServer", "url": "https://github.com/WisdomSky/CasaOS-LinuxServer-AppStore.git", "branch": "main", "priority": 98, "enabled": false}
]'
```

In `docker-compose.yml` this is a multi-line `|` block — see Getting Started.

Sync interval is controlled by `GIT_SYNC_INTERVAL` (default `604800` = 7 days). Cache lives in the `appstore_cache` volume (`/app/cache`).

## Next Steps

- [Settings Guide](Settings-Guide.md) - Full reference for all settings
- [App Installation](App-Installation.md) - Deploy applications
- [Imports Guide](Imports-Guide.md) - Import GitHub / Docker Hub apps directly
- [Backup & Restore](Backup-Restore.md) - Export, restore, reset
- [Portainer Setup](Portainer-Setup.md) - Configure Portainer integration
- [Arcane Setup](Arcane-Setup.md) - Configure Arcane integration
