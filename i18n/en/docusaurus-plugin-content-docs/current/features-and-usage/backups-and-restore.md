---
id: backups-and-restore
title: Backups, snapshots, and restore
sidebar_position: 5
---

# Backups, snapshots, and restore

A backup creates immutable point-in-time snapshots of selected files. Clumoove splits files into 4 MiB blocks, deduplicates matching SHA-256 blocks, and stores them in a dedicated repository directory on the target. Use an empty target directory exclusively for that backup.

## Create a backup

1. In the transfer wizard, select **Backup** and choose saved source and target connections. Immich cannot be a backup source or target.
2. Choose non-overlapping absolute source paths and an empty repository directory.
3. Set retention (1–365 snapshots), threads, and a schedule. In addition to hourly, daily, weekly, and monthly options, you can use a five-field cron expression in an IANA time zone.
4. Run it now or wait for the next scheduled time. Each run publishes a `READY` snapshot after pack validation, or `PARTIAL` when non-fatal read errors occurred.

Snapshots older than the retention limit are pruned automatically. Do not manually delete repository files.

## Verify a repository

From the snapshot browser, start a **metadata**, budgeted, or full check. It verifies the catalog and pack files; progress remains visible and can be cancelled when needed.

## Restore safely

1. Open a snapshot, select the paths to restore, and choose a target profile or direct target connection.
2. Set the target directory, conflict strategy, threads, and optional bandwidth limit.
3. Create the preview. It reads the target only and shows conflicts, directory merges, renames, skips, and example paths.
4. Review the preview and explicitly confirm it. That creates a restore run with progress and a CSV report.

A preview is short-lived and bound to its exact configuration. Changing the target, selection, or conflict strategy requires a new preview.
