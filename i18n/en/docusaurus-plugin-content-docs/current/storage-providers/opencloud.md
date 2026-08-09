---
id: opencloud
title: OpenCloud (oCIS)
sidebar_position: 3
---

# OpenCloud / ownCloud Infinite Scale

[OpenCloud](https://github.com/opencloud-eu/opencloud) (ownCloud Infinite Scale / oCIS) is supported as a WebDAV-based cloud storage provider for file migrations.

:::note Files Only
OpenCloud exclusively supports **files** (`files`). CalDAV/calendars and CardDAV/contacts are not available for OpenCloud.
:::

## Prerequisites

- A running OpenCloud instance with an accessible WebDAV endpoint (`/dav/spaces` or `/remote.php/webdav/`)
- An **App Password** or a **Bearer Token** (machine token) from your OpenCloud user settings
- **HTTPS** is strictly required (unencrypted HTTP will be rejected)

## 1. Create App Password / Token in OpenCloud

1. Log in to your OpenCloud instance.
2. Open your **User Settings → Security**.
3. Create an **App Password** or generate a **Machine Token** (Bearer).
4. Copy the token value.

## 2. Add Connection in Clumoove

Open the **Add Connection** form in Clumoove and select **OpenCloud**:

| Form Field | Description | Example |
|---|---|---|
| **Server URL** | HTTPS URL of your OpenCloud instance | `https://cloud.example.com` |
| **Username** | Your OpenCloud username (leave blank for pure Bearer token usage) | `admin` |
| **Password** | App Password **or** Bearer Token (if username is left blank, the password field is interpreted as a Bearer token) | `xxxx-xxxx-xxxx` |

Clumoove automatically detects the WebDAV path (`/dav/spaces` or `/remote.php/webdav/`). The target address undergoes SSRF validation (loopback and link-local addresses are blocked).

## Verification
OpenCloud does not provide comparable cryptographic file hashes, so integrity verification relies on **file size and existence matching** (`size_only`).
