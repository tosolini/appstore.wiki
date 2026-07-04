# Repository Management

This guide covers managing app repositories in Container AppStore.

## Overview

Repositories are Git-based sources of container applications. The AppStore clones these repositories and parses their docker-compose files to build the app catalog.

## Default Repositories

The application comes with pre-configured repositories:

| Repository | URL | Description |
|------------|-----|-------------|
| **CasaOS AppStore** | `https://github.com/IceWhaleTech/CasaOS-AppStore.git` | Official CasaOS applications |
| **LinuxServer** | `https://github.com/WisdomSky/CasaOS-LinuxServer-AppStore.git` | LinuxServer Docker images |
| **BigBear** | `https://github.com/bigbeartechworld/big-bear-casaos.git` | BigBear additional applications |

## Managing Repositories

### Via Web UI

1. Go to **Settings** → **App Repositories**
2. View, add, enable/disable, or delete repositories
3. Click **"Sync Now"** to manually sync a repository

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

## Priority & Search Order

Repositories have a priority value (higher = higher priority). When you search for apps, results from higher-priority repositories appear first. Default priorities:

- CasaOS AppStore: 100
- LinuxServer: 90
- BigBear: 80

## Environment Variable Configuration

You can also configure repositories via the `REPOSITORIES` environment variable as a JSON array:

```yaml
REPOSITORIES='[
  {"name": "CasaOS", "url": "https://github.com/IceWhaleTech/CasaOS-AppStore.git", "branch": "main", "enabled": true},
  {"name": "LinuxServer", "url": "https://github.com/WisdomSky/CasaOS-LinuxServer-AppStore.git", "branch": "master", "enabled": false}
]'
```

## Next Steps

- [Settings Guide](Settings-Guide.md) - Full reference for all settings
- [App Installation](App-Installation.md) - Deploy applications
- [Portainer Setup](Portainer-Setup.md) - Configure Portainer integration
- [Arcane Setup](Arcane-Setup.md) - Configure Arcane integration
