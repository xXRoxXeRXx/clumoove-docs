---
id: installation
title: Installation and Docker Compose
sidebar_position: 2
---

# Installation and Docker Compose

A Clumoove stack consists of PostgreSQL, Redis, the API, at least one worker, and the web UI. PostgreSQL and Redis are not published on host ports.

## Prerequisites

- Docker Engine and Docker Compose v2
- at least 2 CPU cores and 2 GB RAM for a small test deployment
- network access from API and worker containers to the storage providers you use

## 1. Prepare the repository and keys

```bash
git clone https://github.com/xXRoxXeRXx/clumoove.git
cd clumoove
cp .env.example .env
openssl rand -base64 32 # run twice
```

Add two distinct random values and strong database and Redis passwords to `.env`:

```env
ENCRYPTION_SECRET_KEY=<first-random-value>
JWT_SECRET_KEY=<different-random-value>
REDIS_PASSWORD=<strong-unique-password>
DB_PASSWORD=<strong-postgresql-password>
```

The API and workers refuse to start without an effective encryption and Redis secret. The API also requires a JWT secret of at least 32 bytes that differs from the encryption secret.

## 2. Optional configuration

| Variable | Purpose |
|---|---|
| `LOCAL_STORAGE_HOST_PATH` | Host directory for the isolated Local Storage provider |
| `TRUSTED_PROXY=1` | Only behind a trusted reverse proxy that sanitizes incoming `X-Forwarded-*` headers |
| `MIGRATION_BLOCK_PRIVATE=1` | Also block RFC1918/ULA egress; normally leave `0` for internal self-hosted storage |
| `CLUMOOVE_API_URL` | Origin of a separate production API, e.g. `https://api.example.com`; leave empty for same-origin proxying |
| `CORS_ALLOWED_ORIGIN` | Matching SPA origin when the production API is separate |
| `MAX_THREADS` | Maximum worker tasks per process (production defaults to 50, development to 16) |
| `MAX_BACKUP_PACK_WRITERS` / `MAX_RESTORE_PACK_READERS` | Worker limits from 1 to 4 for backup pack writers and full-pack reads |

Configure OAuth providers in the admin UI after installation, not through `.env`.

## 3. Start containers

```bash
# Production: build local production images
docker compose up --build -d

# Development: Go hot reload and Vite HMR
docker compose -f docker-compose.dev.yml up --build -d
```

The web UI is then available at `http://localhost:3001` and the API at `http://localhost:8001`. To add workers, for example run `docker compose up --scale migration-worker=4 -d`; adjust `POSTGRES_MAX_CONNECTIONS` when needed.

## Reverse proxy and HTTPS

For a public deployment, enforce HTTPS at the reverse proxy and set `TRUSTED_PROXY=1`. With an empty `CLUMOOVE_API_URL`, the frontend proxies `/api` same-origin. With a separate API origin, `CLUMOOVE_API_URL` must contain exactly that origin and `CORS_ALLOWED_ORIGIN` must be the public SPA origin.
