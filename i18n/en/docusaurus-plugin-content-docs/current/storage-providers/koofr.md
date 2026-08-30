---
id: koofr
title: Koofr
sidebar_position: 8
---

# Koofr Personal Cloud

Koofr uses a fixed public endpoint. Self-hosted, white-label, or compatible Koofr endpoints, and manual mount selection, are not supported.

## Create a connection

1. Create an app password in your Koofr account.
2. Select **Koofr** in Clumoove.
3. Enter your email address or username and the app password, then save the connection.

Clumoove resolves the account's primary mount automatically. The connection needs no custom server URL.

## Particulars

Koofr treats file names case-insensitively. `OVERWRITE` writes directly to the target name because atomic promotion of a temporary object is not guaranteed. Koofr exposes a normalized MD5 hash that Clumoove can use for verification.
