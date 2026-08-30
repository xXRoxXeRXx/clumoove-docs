---
id: conflict-strategies
title: Conflict strategies (SKIP, OVERWRITE, RENAME)
sidebar_position: 3
---

# Conflict strategies for file collisions

When an object with the same name already exists at the target, Clumoove first sanitizes the file name and handles collisions on case-insensitive targets. It then applies the selected strategy.

| Strategy | Result |
|---|---|
| `SKIP` | Matching files are skipped; an existing but different target remains unchanged and the task is recorded as skipped or conflicted. |
| `OVERWRITE` | The source state replaces the target. With atomic rename support, Clumoove first uploads to `.tmp` and promotes it only after transfer succeeds; other targets are written directly. |
| `RENAME` | The source state is retained under a suffix such as `_1` if needed. Clumoove tries at most 100 names. |

## Provider-specific limits

S3, Seafile, and Koofr cannot atomically promote a temporary object, so `OVERWRITE` writes directly there. Immich detects duplicates natively and supports only this `SKIP` behavior for migrations—no overwrite or rename.

:::note Calendars and contacts
Calendars and contacts are always overwritten during migrations. Sync jobs support files only.
:::
