---
id: single-migrations
title: One-time migrations
sidebar_position: 1
---

# Run a one-time migration

A migration transfers selected files and folders once. Nextcloud and Google Drive can additionally transfer calendars and contacts, and OneDrive Personal and Microsoft 365 support Outlook calendars and contacts as a source for one-time migrations. Immich supports files only and only in one-time migrations.

## Configure a migration

1. Start a new transfer from the dashboard, then connect source and target or choose saved [connections](./connection-profiles.md).
2. In the browser, choose paths to transfer and the target root directory.
3. Set resource types, conflict strategy, threads (1–16), and an optional bandwidth limit.
4. Start immediately or select a one-time schedule. Scheduled migrations are indexed and run at that time.

`SKIP`, `OVERWRITE`, and `RENAME` are described in the [conflict strategy reference](./conflict-strategies.md). Calendars and contacts always overwrite their target state so obsolete dynamic data is not retained.

## Progress, control, and report

The detail view shows files, bytes, active transfers, and errors live over an authenticated connection. Depending on status, you can pause, resume, or cancel, and adjust thread count or bandwidth.

An indexing error on an individual path does not stop the complete migration. After completion, a CSV report is available for failed tasks and indexing errors. The [integrity check](./verification.md) explains what happens after a transfer.
