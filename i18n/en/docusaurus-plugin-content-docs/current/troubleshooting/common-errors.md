---
id: common-errors
title: Error codes and resolutions
sidebar_position: 1
---

# Error codes and resolutions

The API returns machine-readable `error_code` values only. The UI translates them to the selected language; unknown codes fall back to `errors.UNKNOWN`.

## Login and connections

| Code | Meaning and resolution |
|---|---|
| `UNAUTHORIZED` | Log in or renew the session. |
| `CREDENTIALS_INVALID` / `USER_DISABLED` | Check credentials; five failed attempts trigger a 15-minute lockout, while administrative suspension needs an admin. |
| `OAUTH_PROVIDER_MISSING` | An administrator must enter the client ID and secret under **Administration → System**. |
| `REFRESH_TOKEN_INVALID` / `REFRESH_TOKEN_MISSING` | Re-authorize the saved OAuth connection. |
| `SOURCE_URL_INVALID` / `TARGET_URL_INVALID` | Check HTTPS URL and SSRF constraints. Loopback and link-local targets are always invalid. |
| `SOURCE_CONNECTION_FAILED` / `TARGET_CONNECTION_FAILED` | Check URL, credentials, certificate, and network access. |
| `PROFILE_NOT_FOUND` / `PROFILE_NAME_EXISTS` | Choose the correct owned profile or use a unique name. |
| `MEGA_MFA_UNSUPPORTED` | MEGA accounts with MFA cannot be connected. |

## Migration and sync

| Code | Meaning and resolution |
|---|---|
| `MIGRATION_NOT_FOUND` / `MIGRATION_NOT_OWNED` / `SYNC_NOT_FOUND` | Check the correct account and that the job exists. |
| `MIGRATION_INVALID_STATE` / `SYNC_INVALID_STATE` | The action is unavailable in the current state; pause active jobs or let them finish first. |
| `SYNC_INTERVAL_INVALID` | Allowed values are 5, 15, 30, 60, 360, or 1440 minutes. |
| `NO_SOURCE_PATHS` | Select at least one file or folder. |
| `THREADS_OUT_OF_RANGE` / `BANDWIDTH_OUT_OF_RANGE` | Set 1–16 threads or 0–1000 Mbps. |
| `CONFLICT_STRATEGY_INVALID` | Use only `SKIP`, `OVERWRITE`, or `RENAME`. |

## Backup and restore

| Code | Meaning and resolution |
|---|---|
| `BACKUP_CRON_INVALID` / `BACKUP_TIMEZONE_INVALID` / `BACKUP_RETENTION_INVALID` | Check five-field cron expression, IANA time zone, and retention of 1–365. |
| `BACKUP_TARGET_NOT_EMPTY` | Choose an empty target directory dedicated to that backup. |
| `BACKUP_PATHS_INVALID` / `BACKUP_SOURCE_TARGET_OVERLAP` | Use non-overlapping absolute source paths; the repository must not be part of the source. |
| `IMMICH_BACKUP_UNSUPPORTED` | Use another provider for backup source and target. |
| `RESTORE_PREVIEW_EXPIRED` / `RESTORE_PREVIEW_STALE` | Create and confirm a new read-only restore preview. |
| `RESTORE_PACK_CORRUPT` | Start a repository check and inspect missing or damaged pack files at the target. |

## Input

`INVALID_BODY` means invalid or oversized form data. Passwords must be at least 12 and no more than 72 bytes. Resource types are limited to `files`, `calendars`, and `contacts`.
