# Arcane Setup Guide

> **Versione: v1.1.5** — `ACTIVE_BACKEND=arcane|portainer|auto`, backend tabs in Settings UI.

This guide explains how to configure Container AppStore to use **Arcane** as the deployment backend.

## What is Arcane?

[Arcane](https://getarcane.app) is a modern container management platform. Container AppStore can deploy applications to Arcane through its REST API as an alternative to Portainer.

## Prerequisites

- A running [Arcane](https://getarcane.app) instance (main server or agent)
- An Arcane API key with deploy permissions
- The Arcane environment ID (usually `0`)

## Step 1: Get Your Arcane API Key

1. Open your Arcane instance in a browser (e.g., `http://arcane:3552`)
2. Go to **Settings** → **API Keys**
3. Click **Add API Key**
4. Enter a name (e.g., "AppStore Bridge")
5. Optional: set an expiration date
6. Click **Create API Key**
7. **Copy the key immediately** — it will not be shown again

### Example Key Format

```
arc_zX8kRn6pQ47gUVxcCtj7CZRiap/TV2uJ376PH0VI175=
```

## Step 2: Find Your Environment ID

Arcane organizes deployments into environments. The default environment ID is usually `0`.

### List Environments via API

```bash
curl -s http://arcane:3552/api/environments \
  -H "X-Api-Key: arc_zX8kRn6pQ47gUVxcCtj7CZRiap/TV2uJ376PH0VI175="
```

Look for the `"id"` field in the response to find your environment ID.

## Step 3: Configure Container AppStore

### For Docker Compose

Edit your `docker-compose.yml`:

```yaml
services:
  appstore-api:
    environment:
      # Arcane Configuration
      ARCANE_BASE_URL: http://arcane:3552
      ARCANE_API_KEY: arc_zX8kRn6pQ47gUVxcCtj7CZRiap/TV2uJ376PH0VI175=
      ARCANE_ENVIRONMENT_ID: 0
      ARCANE_VERIFY_SSL: "false"
      ARCANE_MODE: auto

      # Select Arcane as active backend (or "auto" to prefer configured)
      ACTIVE_BACKEND: arcane
```

### For Local Development (.env file)

```
ARCANE_BASE_URL=http://localhost:3552
ARCANE_API_KEY=arc_your_api_key_here
ARCANE_ENVIRONMENT_ID=0
ARCANE_VERIFY_SSL=false
ARCANE_MODE=auto
ACTIVE_BACKEND=arcane
```

## Step 4: Verify Connection

### Via API

```bash
# Check backend status
curl http://localhost:8888/api/settings/backend

# Expected response:
{
  "active_backend": "arcane",
  "available_backends": ["arcane", "portainer"],
  "arcane": {
    "mode": "real",
    "configured": true,
    "connected": true
  }
}
```

### Via Docker Logs

```bash
docker compose logs appstore-api | grep -i arcane
```

Expected output:
```
INFO:src.main:✓ Arcane client (REAL) initialized and validated
INFO:src.main:Active backend: arcane
```

## Step 5: Deploy Your First App

Once connected, you can deploy apps from AppStore directly to Arcane:

```bash
# Deploy Syncthing to Arcane
curl -X POST http://localhost:8888/apps/syncthing/deploy \
  -H "Content-Type: application/json" \
  -d '{
    "stack_name": "my-syncthing",
    "env_overrides": {
      "PUID": "1000",
      "PGID": "1000"
    }
  }'
```

The project will be created in Arcane and you can monitor it through the Arcane UI.

## Troubleshooting

### Connection Refused

**Problem:** `Connection refused` when trying to connect to Arcane

**Solutions:**
- Verify Arcane is running: `docker ps | grep arcane`
- Check that `ARCANE_BASE_URL` is reachable from inside the AppStore container
- If using Docker Compose, ensure both services are on the same network
- Test connectivity: `docker exec -it appstore-api curl -s http://arcane:3552/api/environments`

### Invalid API Key

**Problem:** `401 Unauthorized` or `403 Forbidden`

**Solutions:**
- Verify API key is correct and hasn't expired
- Check for trailing spaces in the key
- Generate a new API key in Arcane **Settings** → **API Keys**

### Wrong Environment ID

**Problem:** `404 on /api/environments/{id}/projects`

**Solutions:**
- List available environments to find the correct ID
- Set `ARCANE_ENVIRONMENT_ID` to the correct ID from the response

### SSL Verification Errors

**Problem:** SSL errors when using HTTPS

**Solutions:**
- Set `ARCANE_VERIFY_SSL: "false"` for self-signed certificates (development only)
- Use valid SSL certificates in production

## Switching Backends

You can switch between Arcane and Portainer at any time:

- **Via Web UI**: Go to **Settings** → **Deployment Backend** and select the desired backend
- **Via API**: `POST /api/settings/backend/select` with `{"backend": "arcane"}` or `{"backend": "portainer"}`
- **Via env var**: Set `ACTIVE_BACKEND=arcane` or `ACTIVE_BACKEND=portainer` or `ACTIVE_BACKEND=auto` (prefer configured)

## Security Best Practices

1. **Never commit API keys** to version control
2. Use `.env` files (listed in `.gitignore`)
3. Rotate API tokens regularly
4. Use different tokens for different environments
5. Restrict API key permissions to the minimum required

## Next Steps

- [Settings Guide](Settings-Guide.md) - Learn about backend selection and all settings
- [App Installation Guide](App-Installation.md) - Deploy applications
- [Repository Management](Repository-Management.md) - Add custom app repositories
