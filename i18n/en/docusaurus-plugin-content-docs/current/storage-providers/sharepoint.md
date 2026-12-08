---
id: sharepoint
title: Microsoft SharePoint
sidebar_position: 6
---

# Microsoft SharePoint

Clumoove supports Microsoft 365 SharePoint Online document libraries through the Microsoft Graph API (`/v1.0/drives/{library-id}`). SharePoint works with one-time migrations, recurring synchronizations, snapshot backups (including restores via `RangeDownloader`), and the Cloud File Manager.

:::info Scope
SharePoint supports files only (`files`) inside document libraries. For OneDrive for Business and Outlook calendars and contacts (source only), use [Microsoft 365 (OneDrive & Outlook)](./microsoft-365.md).
:::

## Configure the Microsoft Entra app

SharePoint **automatically reuses the existing Microsoft OAuth client credentials** configured under **Administration → System → OAuth providers → Microsoft (OneDrive & Microsoft 365)**. No second app registration or extra environment variable is needed.

Verify the following settings on your Microsoft Entra app registration:

1. **Supported account types:** Configure the app for **Accounts in any organizational directory (Any Microsoft Entra ID tenant – Multitenant) and personal Microsoft accounts**.
2. **Web redirect URI:** Copy the exact callback URL shown in **Administration → System → OAuth providers** (`<scheme>://<host>/api/oauth/callback`).
3. **Delegated Microsoft Graph permissions:**
   - `openid`, `profile`, `User.Read` — sign-in identity and display name
   - `offline_access` — refresh tokens for background jobs, syncs, and backups
   - `Files.ReadWrite.All` — read and write access to files
   - `Sites.ReadWrite.All` — search SharePoint sites, list document libraries, and read/write files inside the selected library

### Microsoft 365 tenant limitations

- **Admin consent:** Organizations that block user consent require a tenant administrator to approve the app and its delegated permissions before users can connect. There is no narrower-scope fallback; blocked sign-ins return `OAUTH_ADMIN_CONSENT_REQUIRED`.
- **Account type mismatch:** If the app registration still allows personal accounts only, work or school sign-ins fail with `OAUTH_ACCOUNT_TYPE_NOT_ALLOWED`.
- **Public cloud only:** Authentication and API traffic are pinned to `login.microsoftonline.com` and `graph.microsoft.com`. Sovereign clouds (such as US Government or China/21Vianet) are unsupported.

## Connect and select a document library

1. Choose **Microsoft SharePoint** in Clumoove and complete sign-in with your Microsoft 365 work or school account.
2. Search for a SharePoint site directly inside the connection dialog.
3. Pick the target document library on that site and save the connection.

Clumoove stores the selected library using its Graph-issued library ID as `oauth://sharepoint/<library-id>`. No user-typed SharePoint URL ever reaches the network, avoiding any new SSRF surface.

## Automatic skip rules

To prevent SharePoint system content from being copied or silently dropped, Clumoove applies centralized skip rules and logs every skipped item with its reason (skipped folders are not traversed):

- **Reserved `/Forms` root folder:** A folder named `Forms` (case-insensitive) at the library root. Nested `Forms` folders (such as `/Docs/Forms`) and files remain unaffected.
- **Version-control folders (`_vti_*`):** Folders whose names start with `_vti_` (such as `_vti_cnf`, `_vti_pvt`, `_vti_txt`).
- **Office lock files (`~$*`):** Temporary Microsoft Office lock files such as `~$Budget.xlsx`.
- **OneNote notebooks (`package.type == "oneNote"`):** Graph `package` items of type `oneNote`. Regular `.one` files without the `package` facet are transferred normally.

## Integrity verification and throttling

- **QuickXor with per-file size fallback:** Clumoove verifies files using Microsoft Graph's `QuickXor` hash. When Graph omits a hash for an individual file (common for co-authored Office documents), Clumoove falls back per file to size verification (size mismatches still fail) and records a *verified by size only* entry in the job log while hashed files retain full cryptographic verification.
- **Centralized retry handling:** All Microsoft Graph calls route through one retrying request path. Throttling responses (`HTTP 429 Too Many Requests` and `503 Service Unavailable`) are retried up to five times, honoring `Retry-After` (or bounded exponential backoff with jitter), capping retry waits at 60 seconds per request, and aborting waits immediately on job cancellation.
