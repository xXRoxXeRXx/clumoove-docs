---
id: mega
title: MEGA (Personal Cloud Drive)
sidebar_position: 8
---

# MEGA Personal Cloud Drive

[MEGA](https://mega.nz/) is supported as a personal cloud drive storage provider for file migrations.

:::note Files Only & Personal Accounts
MEGA exclusively supports **files** (`files`) for personal accounts (Personal Cloud Drive). Calendars and contacts are not available. Accounts with enabled **MFA/2FA are not supported** and will be rejected upon connection (`MEGA_MFA_UNSUPPORTED`).
:::

## Prerequisites

- A MEGA Personal account **without** Multi-Factor Authentication (MFA) enabled
- MEGA email address and password

## Adding a Connection in Clumoove

Open the **Add Connection** form in Clumoove and select **MEGA**:

| Form Field | Description | Example |
|---|---|---|
| **Email** | Your MEGA account email address | `user@example.com` |
| **Password** | Your MEGA password | `••••••••` |

## Technical Details

- **Enforced HTTPS**: All connections to MEGA are made strictly over HTTPS.
- **Secure Session Persistence**: Clumoove securely persists a reusable session ID along with encrypted master key material, eliminating repeated logins.
- **Unique File Names**: MEGA allows multiple files with identical names in the same folder. Clumoove **rejects ambiguous sibling files with identical names** to prevent target conflicts.
- **Verification**: MEGA does not expose comparable hashes for direct matching, so integrity verification uses **file size matching** (`size_only`).
- **Atomic Overwrite**: Supported (`OVERWRITE` via `.tmp` staging and atomic promotion).
