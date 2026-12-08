---
id: box
title: Box
sidebar_position: 7
---

# Box

Clumoove supports file migrations, recurring synchronizations, snapshot backups (including restores), and the Cloud File Manager for Box via the Box Content API v2 with OAuth 2.0.

:::info Scope
Box supports files only (`files`). Calendars and contacts are unavailable. Because Box does not support atomic rename, `OVERWRITE` uploads a new file version directly to the existing file ID.
:::

## Developer setup: Create an app in the Box Developer Console

### Step 1: Create a Custom App
1. Open the [Box Developer Console](https://app.box.com/developers/console).
2. Click **Create New App** and select **Custom App**.
3. Enter an app name (for example `Clumoove`), pick a purpose, and choose **User Authentication (OAuth 2.0)** as the authentication method.
4. Click **Create App**.

### Step 2: Configure the redirect URI and scopes
1. Open the **Configuration** tab of your app.
2. Under **OAuth 2.0 Redirect URIs**, add the exact callback URL shown in **Administration → System → OAuth providers** (`<scheme>://<host>/api/oauth/callback`, for example `https://clumoove.example.com/api/oauth/callback`).
3. Under **Application Scopes**, enable read and write access for files and folders (**Read and write all files and folders stored in Box**).
4. Click **Save Changes**.
5. Under **OAuth 2.0 Credentials**, copy the **Client ID** and **Client Secret**.

:::note Scope handling
Clumoove intentionally omits the `scope` query parameter during OAuth authorization so Box applies the exact application scopes configured in the Box Developer Console.
:::

### Step 3: Store credentials in Clumoove
1. Sign in as an administrator and open **Administration → System → OAuth providers**.
2. Select **Box**.
3. Enter the **Client ID** and **Client Secret** and save. Credentials are stored AES-256-GCM encrypted in PostgreSQL.

## Connect in Clumoove

1. Open **Settings → Connections → New connection** (or a task's connection dialog) and select **Box**.
2. Click **Connect with Box** and approve access in the Box OAuth prompt.

Box issues single-use rotating refresh tokens. Clumoove serializes every token refresh with compare-and-swap rotation locks so concurrent worker threads or scheduled jobs cannot invalidate each other's refresh token. If Box revokes authorization externally, re-authorize the connection.

## Uploads, overwrite behavior, and integrity verification

- **Integrity verification (`cryptographic_hash`):** Box exposes native SHA-1 file hashes, normalized by Clumoove to `SHA1:<hex>` and verified against the source and in-memory stream.
- **Upload strategy:** Files up to `50,000,000` bytes (50 MB) use a single-request multipart upload carrying the SHA-1 checksum. Larger files stream through Box chunked upload sessions with zero local disk buffering.
- **`OVERWRITE` behavior:** Because Box does not support atomic rename from a temporary file (`SupportsAtomicRename() == false`), `OVERWRITE` uploads a new file version directly to the existing Box file ID (`POST /files/{id}/content` or `POST /files/{id}/upload_sessions`). If an upload fails, the previous version remains intact in Box.
- **Backups and restores:** Box implements `RangeDownloader`, allowing snapshot restores to read individual 4 MiB blocks from pack files directly.

## Skipped items, restrictions, and naming rules

- **Automatically skipped items:** Box Notes (`.boxnote`), Box Canvas (`.boxcanvas`), and `web_link` items cannot be exported as regular files. Clumoove flags them during indexing, skips them, and records the skip reason in the job log.
- **Download-restricted files:** Files blocked from download by Box policy (HTTP `403`) fail permanently without retries.
- **Naming rules:** Box folder listings are case-insensitive. For target paths, Clumoove sanitizes `/` and `\`, trims leading and trailing spaces, prefixes `.` and `..`, and enforces a 255-character limit.
- **Downloads and Cloud File Manager:** `302` download redirects to `dl.boxcloud.com` are SSRF-validated and strip the `Authorization` header. In the Cloud File Manager, Box uses native folder and file IDs (root `"0"`), native server-side copy, and `.png`/`.jpg` thumbnails.
