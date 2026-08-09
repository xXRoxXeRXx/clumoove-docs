---
id: conflict-strategies
title: Conflict Resolution (SKIP, OVERWRITE, RENAME)
sidebar_position: 2
---

# Conflict Resolution Strategies for File Collisions

When a file with an identical name already exists at the destination, Clumoove applies your chosen conflict strategy. Prior to executing the strategy, **filename sanitization** and **case-collision resolution** (for case-insensitive targets) are always performed.

## 1. `SKIP` (Skip Existing)
- **Behavior**: Checks the target file size. If the file exists and the size matches, the upload is skipped (short-circuit).
- **Use Case**: Ideal for fast resume of interrupted transfers.

## 2. `OVERWRITE` (Safe Overwrite)
- **Behavior**: Clumoove initially uploads the new file to a temporary file (`filename.tmp`) on the target server. After successful streaming and hash/size verification, the file is **atomically renamed** (promoted) — provided the provider supports atomic promotion.
- **Benefit**: In case of connection drops, the original target file remains undamaged.
- **Non-atomic Providers**: S3, Seafile, and Immich do not support atomic promotion. On these providers, Clumoove uploads **directly to the final path** (overwriting the existing file). Immich also does not natively support `OVERWRITE` and uses duplicate `SKIP` logic instead.

## 3. `RENAME` (Automatic Rename)
- **Behavior**: If `document.pdf` exists, Clumoove automatically creates `document_1.pdf` (trying up to **100 suffix attempts**).
- **Benefit**: Existing data is never overwritten.
- **Immich**: `RENAME` is not supported for Immich targets.

:::note Calendars & Contacts
Calendars (CalDAV) and contacts (CardDAV) are **always overwritten** (`OVERWRITE`) during single migrations, regardless of the chosen strategy. A `SKIP` strategy would leave stale entries behind and is prohibited for dynamic data. This rule applies only to **single migrations** — sync jobs are strictly file-based.
:::
