---
id: architecture
title: Architecture & Concepts
sidebar_position: 4
---

# System Architecture & Core Concepts

Clumoove is designed modularly to provide maximum resilience and high concurrency for large file transfers.

## Core Components

1. **API Gateway (`cmd/api`)**:
   - Handles HTTP/REST API requests, user authentication (JWT), TOTP-2FA, and roles (`USER`/`ADMIN`).
   - Runs the **background scheduler** (`scheduler.Run`), which triggers due migrations and sync jobs every minute (Redis `SET NX` locking per schedule prevents multi-instance double triggers).
   - Manages OAuth2 authorization flows and runs the **OAuth rotation daemon** (`RunOAuthRotationDaemon`), which rotates refresh tokens for Dropbox, Google, OneDrive, and HiDrive before expiration.
   - Enforces rate limiting, SSRF protection, and security headers.

2. **Migration Worker (`cmd/worker`)**:
   - Claims tasks from the PostgreSQL queue via `SELECT FOR UPDATE SKIP LOCKED` (`RUNNING`/`INDEXING` for migrations, `RUNNING` for sync passes).
   - Executes file streams (in-memory buffering, zero disk retention), directory indexing (BFS), and 3-way checksum verifications.
   - Operates multiple background schedulers: worker liveness heartbeat, retry scheduler, connection recovery, orphaned task recovery, notifier (durable outbox), progress reconciler, and checksum verifier.
   - Delivers notifications (Email, Gotify, ntfy, Telegram, Discord) via the durable notification outbox.

3. **PostgreSQL Database**:
   - Persists users, connection profiles, migrations, tasks, sync jobs, audit logs, schedules, instance-wide SMTP/OAuth configurations, and the notification outbox.
   - Serves as a native task queue (Skip-Locked) and single-writer fencing mechanism for verification passes (lease/generation).

4. **Redis Queue & Locks**:
   - Stores worker liveness heartbeats, distributed scheduler/recovery/OAuth locks (`SET NX`), fixed-window rate limiting, and cancellation/bandwidth Pub/Sub.
   - Redis is password-protected and not exposed to the host network.

## Migration Flow

```
1. User starts migration
        │
        ▼
2. Indexer scans source storage (BFS, visited-map for cycle prevention)
        │  · Individual file/folder errors recorded and skipped
        ▼
3. Worker processes tasks concurrently (RAM streaming, configurable 1–16 threads)
        │  · io.TeeReader calculates provider hash during stream
        ▼
4. Checksum Verifier (3-way hash: Source · Stream · Target)
        │  · Fallback to file size matching when hashes are incompatible
        ▼
5. Completion: Status, stats & CSV audit report; notifications via Outbox
```

## Sync Jobs

Sync passes run as API goroutines (Coordinator). They build a delta against the persisted `sync_state` baseline, generate upload/download/delete tasks (one-way or two-way), and atomically commit new statistics, the reconciled baseline, and the `IDLE` transition at completion. A baseline write error rolls back success and fails the run. Upon cancellation, the Coordinator holds its cross-instance pass lock while workers drain (30-second grace period).
