---
id: architecture
title: Architecture and concepts
sidebar_position: 4
---

# Architecture and concepts

Clumoove separates the web API from background workers. Transfers stream their data; normal file transfers do not use a local file cache.

## Main components

| Component | Responsibility |
|---|---|
| API gateway | Authentication, authorization, UI API, OAuth, scheduler, Server-Sent Events, and creation of sync and restore previews |
| Worker | Migration and sync tasks, backup runs, restores, integrity checks, retries, and notifications |
| PostgreSQL | Durable system data and the native task queue using `SELECT … FOR UPDATE SKIP LOCKED` |
| Redis | Rate limits, distributed locks, worker heartbeats, short-lived download tickets, and cancellation/bandwidth events; not a task queue |

## Migration and sync

For a migration, the indexer traverses selected directories breadth-first. Errors on individual items are recorded instead of stopping the complete job. Workers process the generated tasks concurrently, validate transfers, and publish the completion report.

A sync run derives a new delta from its stored previous state. The final statistics, new sync state, and return to `IDLE` are committed together. If a job is still running at its next due time, the scheduler skips that occurrence.

## Backup and restore

A backup reads selected files in 4 MiB chunks, deduplicates matching SHA-256 blocks, and writes immutable packs of up to 64 MiB to its dedicated repository. After validation, a snapshot is `READY`; it can be `PARTIAL` when non-fatal read errors occurred. Retention removes snapshots beyond the configured limit.

A restore always has two phases: first, Clumoove creates a read-only preview with conflict counts and examples. Only confirming that preview starts the restore run, preventing files from being overwritten without an earlier conflict check.
