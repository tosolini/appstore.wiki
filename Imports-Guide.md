# Imports Guide — GitHub + Docker Hub

> **Versione: v1.1.5** (GitHub imports since v1.1.0, Docker Hub imports + Imports tabs since **v1.1.4**).
> UI: `/imports` with **GitHub / Docker Hub tabs**, search + pagination (20/page), Back to top.
> API docs: `/docs` (Swagger).

Imported repos/images are persisted and merged into the normal app list — they appear in browse/search/detail/favorites like any other app, with source labels + debug badges.

## Overview

| Source | URL formats accepted | What it builds |
|--------|----------------------|----------------|
| **GitHub** | `https://github.com/owner/repo` (`.git` suffix, trailing slash, case variants all canonicalized) | App page auto-generated from `docker-compose.yml` **or** `Dockerfile` |
| **Docker Hub** | `https://hub.docker.com/r/{namespace}/{repo}`, official `https://hub.docker.com/_/{repo}` | Reuses compose snippet from image description if it parses, else generates single-service stack (`latest` tag, ports from `ExposedPorts`, arch from registry manifest) |

Smart duplicate detection: importing the same URL twice (even with `.git`/slash/case variants) **updates** the existing entry instead of duplicating. GitHub and Docker Hub each have their own canonical form. Unified backup/snapshot/dedup across both sources.

## GitHub Imports

### What is accepted

- Standard `docker-compose.yml` / `docker-compose.yaml`
- Non-standard compose names: `docker-compose.dev.yaml` and similar Docker YAML variants, plus any `*.yml` / `*.yaml` inside a `docker/` directory
- `Dockerfile` variants (`Dockerfile.alpine`, `Dockerfile.custom`, `*.dockerfile`, …) anywhere in the repo, with explicit fallback search inside `docker/`
- Container image manifests are inspected when possible → **arch compatibility warnings** if the host arch is not published

### Import strategies (debug badges)

The detail page shows how the app was built:
- `github-api` — via GitHub API metadata/tree
- `git-fallback` — shallow `git clone` when API is rate-limited
- `docker-dir-fallback` — compose found in `docker/`
- `dockerfile-fallback` — generated from `Dockerfile`
- Import **error modal** shows exactly why a repo was skipped

### Via Web UI

1. Open **Settings** or **Imports** (`/imports` → **GitHub tab**)
2. Paste **one URL per line**, or upload an exported URL list
3. Click Import — progress + per-repo results
4. Manage long catalogs with **live search (name/repo/URL) + pagination**
5. Per-app **Resync button** on detail pages re-imports on demand
6. **Delete / Export** from the same tab

### Via API

```bash
curl -X POST http://localhost:8888/api/imports/github \
  -H 'Content-Type: application/json' \
  -d '{
    "repositories": [
      "https://github.com/mostafa-wahied/portracker",
      "https://github.com/gamosoft/NoteDiscovery"
    ]
  }'

# List
curl http://localhost:8888/api/imports/github

# Resync one (by import id or app_id)
curl -X POST http://localhost:8888/api/imports/github/123/resync
curl -X POST http://localhost:8888/api/imports/github/by-app/my-app/resync

# Delete one
curl -X DELETE http://localhost:8888/api/imports/github/123
```

## Docker Hub Imports (v1.1.4+)

Reads public Hub API metadata (description, categories, stars/pulls):

- If the image **full description embeds a compose snippet** that parses → reused as-is (e.g. multi-service stacks documented on the Hub page). Badge: `dockerhub-description-compose`.
- Else generates a **single-service compose** for the image (`latest` tag) with ports inferred from image config `ExposedPorts` and arch from registry manifest. Badge: `dockerhub-generated`.

> Security fix v1.1.4: Docker Hub importer no longer forwards `GITHUB_TOKEN` / session Authorization to `hub.docker.com` / `registry-1.docker.io`.

### Via Web UI

1. Open **Imports** (`/imports` → **Docker Hub tab**)
2. Paste Hub page URLs (one per line), e.g.:
   - `https://hub.docker.com/r/msdeluise/plant-it-server`
   - `https://hub.docker.com/_/nginx`
3. Import → detail card shows Docker Hub source/import labels + resync
4. Search + paginate, resync/delete/export as for GitHub

### Via API

```bash
curl -X POST http://localhost:8888/api/imports/dockerhub \
  -H 'Content-Type: application/json' \
  -d '{
    "repositories": [
      "https://hub.docker.com/r/msdeluise/plant-it-server",
      "https://hub.docker.com/_/nginx"
    ]
  }'

# List
curl http://localhost:8888/api/imports/dockerhub

# Resync / delete
curl -X POST http://localhost:8888/api/imports/dockerhub/123/resync
curl -X POST http://localhost:8888/api/imports/dockerhub/by-app/my-app/resync
curl -X DELETE http://localhost:8888/api/imports/dockerhub/123
```

## GITHUB_TOKEN (optional but recommended)

> Set `GITHUB_TOKEN` in `.env` to avoid GitHub API rate-limit `403`s during imports. Without a token the importer falls back to shallow `git clone` / HTML metadata, which still works but is slower and less reliable for large catalogs. Docker Hub imports need no token.

```bash
# Generate at https://github.com/settings/tokens (public read is enough)
GITHUB_TOKEN=ghp_...
```

Restart after setting: `docker compose restart appstore-api` (or `make restart`).

## Export / Backup / Snapshots

Covered in detail in [Backup & Restore](Backup-Restore.md):

```bash
# Export (json list | url list | full .tar.gz backup)
curl 'http://localhost:8888/api/imports/github/export?format=json' -o imports.json
curl 'http://localhost:8888/api/imports/github/export?format=urls' -o imports.txt
curl 'http://localhost:8888/api/imports/github/export?format=full' -o backup.tar.gz

# New apps since previous version (feeds /new page + NEW badges)
curl http://localhost:8888/api/imports/github/new
curl http://localhost:8888/api/imports/github/new-ids
```

## Troubleshooting

| Problem | Fix |
|---------|-----|
| `403` rate-limit on GitHub import | Set `GITHUB_TOKEN`, restart, retry. Fallback `git clone` still works but slower. |
| Repo skipped | Open the import error modal — it shows the exact reason (no compose/Dockerfile found, …). |
| Duplicate after re-import with `.git`/slash/case variant | Expected: canonicalized → existing entry **updated**, not duplicated. |
| `401/403` on Docker Hub resync | Hub image private or removed; verify URL is public. |
| Token leaked to Hub (pre-1.1.4) | Upgrade to v1.1.4+ — fixed, with regression tests. |
| Imported app shows arch warning | One or more images lack your host arch — check manifest, avoid deploying or use another tag. |

## Next Steps

- [Backup & Restore](Backup-Restore.md) - Full backup, restore, reset, snapshots
- [App Installation](App-Installation.md) - Deploy imported apps
- [Settings Guide](Settings-Guide.md) - All settings + API table
