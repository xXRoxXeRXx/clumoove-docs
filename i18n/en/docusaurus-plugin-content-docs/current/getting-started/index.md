---
id: index
title: Overview and introduction
sidebar_position: 1
---

# Clumoove documentation

Clumoove is a self-hosted platform for one-time migrations, recurring file synchronizations, and versioned backups. Every job and saved connection belongs to one user account.

:::tip What Clumoove covers
- 19 storage providers for files; Nextcloud and Google Drive additionally support calendars and contacts, plus Microsoft OneDrive as a source for Outlook calendars and contacts
- immediate or scheduled migrations, one- and two-way sync jobs, and scheduled snapshots
- encrypted connection profiles, a profile-bound file manager, and live progress
- checksum comparison, size fallback, and exportable CSV reports
:::

## Quick navigation

- [Install with Docker Compose](./installation.md)
- [Initial administrator setup](./initial-setup.md)
- [Connect storage providers](../storage-providers/index.md)
- [Migrations, syncs, backups, and restores](../features-and-usage/single-migrations.md)
- [Connections and file manager](../features-and-usage/connection-profiles.md)
- [Error codes and troubleshooting](../troubleshooting/common-errors.md)

## The three workflows

| Workflow | Purpose | Scheduling |
|---|---|---|
| Migration | Transfer selected files, folders, calendars, or contacts once | immediately or at one scheduled time |
| Synchronization | Compare file changes repeatedly in one or both directions | 5-minute to 24-hour interval |
| Backup | Create point-in-time snapshots and restore them later | Cron schedule in an IANA time zone |

The [architecture overview](./architecture.md) explains how the API, workers, PostgreSQL, and Redis protect these workflows.
