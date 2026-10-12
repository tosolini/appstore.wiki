# Backup & Restore

> **Versione: v1.1.5** — full `.tar.gz` backup since **v1.1.3**, unified GitHub + Docker Hub since **v1.1.4**.
> Covers **both sources**, restores with **no GitHub/Docker Hub calls** (no rate limits). Legacy `.json` restores still accepted.

## Overview

- **Export Full Backup** — complete app snapshot (compose content, images, metadata) as a single `.tar.gz` archive
- **One-click Restore** — from backup file, instant even for 100+ apps
- **Full Reset to Default** — restores the bundled `github-imports-backup.tar.gz` shipped with the image
- **Auto-populate / Auto-merge** — fresh installs boot from bundled backup; redeploys merge newer bundled backups (add new, update existing, never delete manual imports)
- **Snapshots / New apps** — catalog baseline per frontend version → `/new` page, NEW badges, nav counter

Database itself persists separately in `./data/appstore.db` (settings, repos, deploy logs, encryption key, favorites); cloned repos in `appstore_cache` volume.

## Export

### Via Web UI

1. Go to **Settings** or **Imports** (`/imports`)
2. Click **Export Full Backup** (or Export JSON / URL list for lightweight lists)
3. Save the `.tar.gz`

### Via API

```bash
# Full backup (recommended)
curl 'http://localhost:8888/api/imports/github/export?format=full' -o appstore-backup.tar.gz

# Lightweight variants
curl 'http://localhost:8888/api/imports/github/export?format=json' -o imports.json
curl 'http://localhost:8888/api/imports/github/export?format=urls' -o imports.txt

# List current imports (both sources share catalog/snapshots)
curl http://localhost:8888/api/imports/github
curl http://localhost:8888/api/imports/dockerhub
```

## Restore

### Via Web UI

1. Go to **Settings** → Backup / **Imports** page
2. **Upload** a `.tar.gz` (or legacy `.json`) backup
3. Confirm — catalog restores **without contacting GitHub or Docker Hub**

### Via API

```bash
curl -X POST http://localhost:8888/api/imports/github/restore \
  -F "file=@appstore-backup.tar.gz"
```

> Restoring requires no tokens and hits no rate limits — ideal for offline restores or CI seeding.

## Full Reset to Default

Wipes current imports and restores the **bundled default set** (`github-imports-backup.tar.gz` inside the image):

- **Via Web UI**: Settings → **Full Reset to Default** → confirm
- **Via API**: `POST /api/imports/github/reset`

```bash
curl -X POST http://localhost:8888/api/imports/github/reset
```

Use it to recover from a broken catalog or to get the latest bundled apps after an image update (though auto-merge usually already did it — see below).

## Auto-populate & Auto-merge on boot

- **Fresh install**: catalog auto-populates from the bundled backup — **no GitHub calls on first boot**.
- **Redeploy with newer image**: startup **auto-merges** the newer bundled backup — new apps added, existing updated, manual imports never deleted, not everything flagged as NEW.
- Check logs: `docker compose logs appstore-api | grep -i -E "backup|import|snapshot"`

To wipe DB + cache completely instead:

```bash
docker compose down -v
rm -rf data/
docker compose up -d --build
```

## Snapshots & New apps (`/new`)

The **New apps page** (`/new`) shows apps added since the previous version, with **NEW** badges on browse cards and a nav counter:

```bash
# Record catalog baseline for a frontend version
curl -X POST http://localhost:8888/api/imports/github/snapshot \
  -H 'Content-Type: application/json' \
  -d '{"version": "1.1.5"}'

# Query new apps
curl http://localhost:8888/api/imports/github/new
curl http://localhost:8888/api/imports/github/new-ids
```

Frontend (`Browse`, `NewApps`) uses `/new-ids` for badges/counter and shows a floating **Back to top** button on long lists.

## Resync di una singola app

Every imported app has a **Resync button** on its detail page (after the Import row):

```bash
# GitHub
curl -X POST http://localhost:8888/api/imports/github/123/resync
curl -X POST http://localhost:8888/api/imports/github/by-app/my-app/resync

# Docker Hub
curl -X POST http://localhost:8888/api/imports/dockerhub/123/resync
curl -X POST http://localhost:8888/api/imports/dockerhub/by-app/my-app/resync
```

Use it when an imported app looks outdated instead of clearing the whole cache.

## Troubleshooting

| Problem | Fix |
|---------|-----|
| Restore is slow / hits rate limits | Use `?format=full` `.tar.gz` restores — they need **zero** GitHub/Docker Hub calls. |
| Legacy `.json` backup | Still accepted on restore, but re-fetches from network — prefer `.tar.gz`. |
| Catalog empty after update | Check logs for backup merge; use **Full Reset to Default** if needed. |
| Everything flagged NEW | Baseline snapshot missing — `POST /api/imports/github/snapshot` with current version. |
| DB corrupted | `docker compose down -v && rm -rf data/` then reboot (re-seeds from bundled backup). Remember `./data/appstore.db` can be backed up directly at host level. |

## Next Steps

- [Imports Guide](Imports-Guide.md) - GitHub + Docker Hub imports
- [Settings Guide](Settings-Guide.md) - Cache, sync, backend tabs
- [Getting Started](Getting-Started.md) - Persistent data + production deploy
