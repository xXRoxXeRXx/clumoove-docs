---
id: immich
title: Immich (photos and videos)
sidebar_position: 13
---

# Immich photo and video storage

[Immich](https://immich.app/) is a media provider for files in one-time migrations. It can be a source or target, but not a sync source/target, backup source/target, or restore target.

## Particulars

As a source, Immich exposes the virtual `/Timeline` and `/Albums` areas. As a target, one target directory maps to one Immich album; nested target directories are unavailable.

Immich detects duplicates natively. Existing media is skipped. `OVERWRITE`, `RENAME`, and deletion are unavailable. Verification uses the asset ID and Immich checksum (SHA-1), with a size fallback.

## Create a connection

1. In Immich, create an API key under **Account Settings → API Keys**.
2. Select **Immich** in Clumoove.
3. Enter the HTTPS server URL and put the API key in the password field; leave username empty.
4. Save and test the connection.

The server address is checked for prohibited targets before each connection. Plain HTTP is rejected.
