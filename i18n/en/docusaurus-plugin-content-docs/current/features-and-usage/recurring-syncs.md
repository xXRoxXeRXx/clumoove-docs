---
id: recurring-syncs
title: Recurring Sync Jobs & Schedules
sidebar_position: 3
---

# Recurring Sync Jobs & Schedules

In addition to one-time migrations, Clumoove enables automatic folder synchronization on a recurring schedule.

:::note Sync is Strictly File-Based
Sync jobs work **exclusively with files** (`files`). Calendars and contacts are not supported in sync jobs (the rule that calendars/contacts are always overwritten applies only to **single migrations**). Immich as a sync target is not supported.
:::

## Mode Selection

- **One-Way Sync (`one_way`)**: Mirrors changes from source to target (source always wins; conflict strategy is not triggered).
- **Two-Way Sync (`two_way`)**: Synchronizes changes bidirectionally. Here, the selected conflict strategy (`SKIP`, `OVERWRITE`, `RENAME`) resolves collisions.
- **Delete Propagation**: Optional (disabled by default). Files deleted at the source are removed from the target; in two-way mode, vice versa as well. An incomplete scan fails the run rather than forging deletions.

## Intervals

Sync jobs run at fixed intervals. The Web UI offers the following selectable options:

| Interval | Value |
|---|---|
| 5 Minutes | `5` |
| 15 Minutes | `15` |
| 30 Minutes | `30` |
| 1 Hour | `60` |
| 6 Hours | `360` |
| 24 Hours | `1440` |

Other interval values are rejected when editing (`SYNC_INTERVAL_INVALID`).

## Bandwidth Limits (Mbps)

You can set a **live bandwidth limit** (0 to 1000 Mbps; 0 = unlimited) per sync job, which is updated in real-time even during an active sync run (Redis Pub/Sub notifies active workers without requiring a process restart).

## Overlap Protection

The Clumoove scheduler automatically prevents duplicate job execution: If a 60-minute sync run is still active after 60 minutes, the next run is skipped and the subsequent execution time is calculated. Statuses `RUNNING`, `INDEXING`, `VERIFYING`, and `PAUSED_CONNECTION_LOSS` block a new execution start.

---

## Editing Existing Sync Jobs

Existing sync jobs do not need to be deleted and recreated when requirements change. In the **Sync Dashboard**, click **Edit** (pencil icon) on a job to open the edit modal. Editable settings include:

- **Adjust Source Paths**: Use the built-in file browser to select or deselect additional folders/files.
- **Change Target Directory**: Open the target browser to adjust the target directory.
- **Mode & Options**: Switch between one-way (`one_way`) and two-way sync (`two_way`), enable/disable delete propagation, or change the conflict strategy (`SKIP`, `OVERWRITE`, `RENAME`).
- **Interval**: Choose one of the allowed intervals listed above.
- **Bandwidth**: Adjust the live bandwidth limit.

:::warning Non-Editable: Connection Credentials
The **source and target connections themselves** (provider, URL, username, password, OAuth tokens) **cannot be modified** after creation and are shown as read-only in the edit modal. If credentials change, create a new sync job. Modifying the scope or mode resets the sync state (`sync_state`), so the next run builds a fresh delta. Editing is only permitted when the job is not actively running (`RUNNING`, `INDEXING`, and `VERIFYING` are rejected).
:::
