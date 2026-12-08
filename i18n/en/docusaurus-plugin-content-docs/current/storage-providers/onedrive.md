---
id: onedrive
title: OneDrive Personal
sidebar_position: 4
---

# OneDrive Personal

Clumoove supports personal Microsoft accounts (**OneDrive Personal**) for file migrations, recurring synchronizations, snapshot backups (including restores), and the Cloud File Manager via the Microsoft Graph API. Shortcuts to shared folders are resolved to their owning remote drive.

For work and school accounts, use [Microsoft 365 (OneDrive & Outlook)](./microsoft-365.md); for SharePoint document libraries, use the dedicated [Microsoft SharePoint](./sharepoint.md) provider.

## Configure the Microsoft Entra app

1. In Microsoft Entra, create a confidential web application.
2. Under supported account types, select **Accounts in any organizational directory (Any Microsoft Entra ID tenant – Multitenant) and personal Microsoft accounts**.
   - **Upgrade note:** If your existing registration only allowed personal accounts and you also want to use Microsoft 365 or SharePoint, apply this one-time change. Your client ID and client secret remain unchanged.
3. Copy the callback URL shown in **Administration → System → OAuth providers** (`<scheme>://<host>/api/oauth/callback`) verbatim as a web redirect URI.
4. Configure the following delegated Microsoft Graph permissions:
   - **Required for files:** `openid`, `profile`, `offline_access`, `User.Read`, `Files.ReadWrite.All` (`Files.ReadWrite` alone is insufficient for shared-folder shortcuts).
   - **Optional for Outlook.com calendars and contacts (read-only):** `Calendars.Read`, `Contacts.Read`.
5. Enter the **Client ID** and **Client Secret** under **Administration → System → OAuth providers → Microsoft (OneDrive & Microsoft 365)**. The same app automatically powers Microsoft 365 and SharePoint.

## Connect

1. Choose **OneDrive Personal** in Clumoove and complete the Microsoft OAuth dialog.
2. If you also want to migrate your own Outlook.com calendars (`.ics`) or contacts (`.vcf`) one-time as a source, enable the optional checkbox **Include Outlook calendars and contacts (read-only)** before signing in. See [Microsoft 365 (OneDrive & Outlook)](./microsoft-365.md#outlook-calendar-migration-source-only) for the full field mapping tables.

File-only connections never request calendar or contact scopes. Existing connections without those scopes offer a reconnect action to add read-only calendar and contact access.

## Automatic skip rules

Non-transferable system content is skipped centrally and logged with its reason:

- **Personal Vault (`specialFolder.name == "vault"`):** Excluded because interactive unlocking cannot happen in background jobs.
- **Office lock files (`~$*`):** Temporary Microsoft Office lock files such as `~$Budget.xlsx`.
- **OneNote notebooks (`package.type == "oneNote"`):** Graph `package` items of type `oneNote`.
- **System folders (`/Forms` at root, `_vti_*`):** Skipped and not traversed.

## Integrity verification and throttling

- **QuickXor with per-file size fallback:** OneDrive exposes `QuickXor` hashes for cryptographic verification. When Microsoft Graph omits a hash for an individual file (for example co-authored Office documents), Clumoove falls back per file to size verification and logs *verified by size only*.
- **Centralized retry handling:** Throttling responses (`HTTP 429` and `503`) are retried up to five times honoring `Retry-After` (or bounded exponential backoff with jitter, capped at 60 seconds per request) and abort immediately when a job is cancelled.
