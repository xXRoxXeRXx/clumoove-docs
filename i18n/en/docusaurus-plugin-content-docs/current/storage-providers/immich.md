---
id: immich
title: Immich (Photos & Videos)
sidebar_position: 12
---

# Immich Photo & Video Storage

[Immich](https://immich.app/) is a self-hosted photo and video management solution. Clumoove enables you to migrate or back up media directly from your Immich library.

:::info Library-based Virtual Provider
Immich connects as a flat media library without traditional folder hierarchies. It supports virtual `/Timeline` and `/Albums` source directories for browsing. Immich targets allow **no direct overwriting, atomic renaming, or folder deletions** because Immich indexes uploaded assets by checksum. Existing photos/videos natively use the `SKIP` duplicate strategy. A single target folder maps to an Immich album; nested target subdirectories are not supported.
:::

:::warning Single Migrations Target Only
Immich is supported **only as a target for single migrations** (file uploads). Sync jobs with Immich as the target are rejected (`IMMICH_SYNC_UNSUPPORTED`). Calendars and contacts are not available.
:::

## 1. Create API Key in Immich

1. Log in to your Immich web interface.
2. Go to **Account Settings > API Keys**.
3. Click **New API Key**.
4. Provide a description (e.g., `Clumoove`) and create the key.
5. Copy the key.

## 2. Add Connection in Clumoove

1. Select **Add Connection > Immich**.
2. **Server URL**: `https://immich.example.com` (**HTTPS required**).
3. **API Key**: The key created in Step 1 entered into the Password field (no username).

The server address undergoes SSRF validation (loopback and link-local addresses are blocked).

## Verification
Immich assets are verified using their Asset ID plus Base64 SHA-1 checksum (normalized as `SHA1:<hex>`), with an Asset ID size fallback. ETags are never used as proof of integrity.
