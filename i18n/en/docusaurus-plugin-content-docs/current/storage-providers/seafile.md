---
id: seafile
title: Seafile
sidebar_position: 7
---

# Seafile (Self-Hosted Cloud)

[Seafile](https://www.seafile.com/) connects via the Seafile Web API v2.1 and supports file migrations and synchronizations with Zero Disk Retention.

:::note Files Only & No Atomic Overwrite
Seafile exclusively supports **files** (`files`). Calendars and contacts are not available. Since Seafile does not support atomic promotion (`.tmp` → final), Clumoove uploads directly to the final path when `OVERWRITE` is selected.
:::

## Prerequisites

- A running Seafile instance (Community or Professional edition)
- Either **Username + Password** or an **API Token**
- **HTTPS** is strictly required (unencrypted HTTP is rejected)

## 1. Create API Token in Seafile (Optional)

Instead of a username/password combination, you can use an API token:

1. Log in to your Seafile instance.
2. Navigate to **Settings → API Tokens**.
3. Generate a new token and copy it.

## 2. Add Connection in Clumoove

Open the **Add Connection** form in Clumoove and select **Seafile**:

| Form Field | Description | Example |
|---|---|---|
| **Server URL** | HTTPS URL of your Seafile instance | `https://seafile.example.com` |
| **Username** | Seafile username (leave blank if using an API token) | `admin` |
| **Password** | Seafile password **or** API Token (when username is left blank) | `xxxx...` |

## Technical Details

- **Account Token Cache**: Workers share an in-memory token cache per server/account. When encountering `429 Too Many Requests`, the server's `Retry-After` header is honored before re-authenticating. Tokens are not persisted and are discarded on `401`/`403` responses.
- **SSRF Protection**: Server URLs undergo SSRF validation. Server-issued download/upload links use a dedicated host-pinned, SSRF-validated client (allowing CDN or object storage hosts to work) without passing the account token cross-origin.
- **Verification**: Seafile exposes internal object IDs rather than a comparable SHA-1 file checksum, so integrity verification relies on **file size and existence matching** (`size_only`).
