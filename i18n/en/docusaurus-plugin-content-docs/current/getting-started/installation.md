---
id: installation
title: Installation & Docker Compose
sidebar_position: 2
---

# Installation & Docker Compose

Clumoove is primarily deployed as a containerized Docker stack consisting of PostgreSQL, Redis, API gateway, migration workers, and the frontend SPA.

## Prerequisites

- **Docker Engine** >= 20.10 & **Docker Compose** v2
- Minimum **2 GB RAM** and **2 CPU cores**
- Network connectivity to your source and target cloud storages

## 1. Clone Repository & Prepare Environment

```bash
git clone https://github.com/xXRoxXeRXx/clumoove.git
cd clumoove
cp .env.example .env
```

## 2. Configure Environment Variables (`.env`)

Generate two independent, random keys:

```bash
# Linux/macOS
openssl rand -base64 32
```

Configure the required variables in your `.env`:

```env
# REQUIRED: AES-256-GCM encryption key for cloud passwords & tokens.
# Any key length is accepted (internally normalized to 32 bytes via SHA-256).
ENCRYPTION_SECRET_KEY=YourGeneratedBase64Key=

# REQUIRED: HMAC key for JWT sessions (MUST differ from ENCRYPTION_SECRET_KEY).
# MUST be at least 32 bytes long.
JWT_SECRET_KEY=YourSecondGenerated32ByteBase64Key=

# REQUIRED: Strong, unique Redis password (no default or weak values).
REDIS_PASSWORD=AStrongUniqueSecretPassword999!

# PostgreSQL credentials (for Docker Compose only). For publicly accessible
# hosts, a strong password MUST be configured (postgres:postgres is rejected).
DB_USER=postgres
DB_PASSWORD=AStrongPostgresPassword
```

### Optional Variables

```env
# Local filesystem storage (host directory mounted into container).
LOCAL_STORAGE_HOST_PATH=./local-storage

# Set to 1 if API runs behind a trusted reverse proxy (Nginx/Traefik/Caddy).
# Required for correct IP detection & HTTPS header validation.
TRUSTED_PROXY=0

# SSRF protection: Set to 1 to block outgoing connections to private RFC1918 networks.
# Default 0 allows self-hosting / internal LAN servers.
MIGRATION_BLOCK_PRIVATE=0

# Production API origin for frontend. Leave blank for same-origin reverse proxy.
# Must be a clean origin (e.g., https://api.example.com).
CLUMOOVE_API_URL=

# Allowed CORS origin for production API requests (e.g., https://clumoove.example.com).
CORS_ALLOWED_ORIGIN=

# Frontend base URL (for email links / reset flows).
FRONTEND_URL=http://localhost:5173

# Max parallel worker tasks per process (Default: 50 prod, 16 dev).
MAX_THREADS=50

# Max duration (minutes) for BFS source indexing (Default: 60).
INDEXING_TIMEOUT_MINUTES=60
```

:::danger Startup Refusal (Security Contract)
The API server and worker **refuse to start** if:
- `ENCRYPTION_SECRET_KEY` is missing (both processes);
- `JWT_SECRET_KEY` is missing, **shorter than 32 bytes**, or identical to `ENCRYPTION_SECRET_KEY` (API only);
- `REDIS_PASSWORD` is missing or uses a known weak value (`redis_secret`, `dev_redis_secure_pass_999`);
- the database DSN uses `postgres:postgres@` on a publicly accessible host.

Always configure strong, unique values.
:::

:::note OAuth Providers are Configured in the Web UI
Client credentials for Google, OneDrive, Dropbox, and HiDrive are **not** set via environment variables. An administrator configures them after initial installation under **Administration → System → OAuth Providers** (stored encrypted in the `instance_oauth_providers` table). The OAuth redirect URI is always `<schema>://<host>/api/oauth/callback` and is displayed as read-only in the admin interface. See the respective provider pages and [Initial Setup](./initial-setup.md).
:::

## 3. Start Containers

```bash
docker compose up -d
```

After starting, access your endpoints:
- **Clumoove Web App**: `http://localhost:3001`
- **API Backend**: `http://localhost:8001`

Container ports are mapped in `docker-compose.yml` (frontend `3001:3000`, API `8001:8000`). PostgreSQL and Redis are only accessible internally and not exposed on the host.
