---
id: onedrive
title: Microsoft OneDrive
sidebar_position: 4
---

# Microsoft OneDrive (Personal & Business)

Clumoove supports both personal Microsoft accounts (**OneDrive Personal**) and Microsoft 365 work or school accounts (**OneDrive for Business**) through the Microsoft Graph API and the `/common` OAuth authority. The account type (`personal` vs `business`) is detected automatically at runtime from Graph `driveType`; existing personal connections continue working without reconnecting.

Shortcuts to shared folders are resolved to their owning remote drive. For SharePoint document libraries, use the dedicated [Microsoft SharePoint](./sharepoint.md) provider.

## Configure the Microsoft Entra app

1. In Microsoft Entra, create a confidential web application.
2. Under supported account types, select **Accounts in any organizational directory (Any Microsoft Entra ID tenant – Multitenant) and personal Microsoft accounts**.
   - **Upgrade note:** If you are upgrading an existing app registration from an earlier Clumoove release, apply this one-time change to the existing registration. Your client ID and client secret remain unchanged.
3. Copy the callback URL shown in **Administration → System → OAuth providers** (`<scheme>://<host>/api/oauth/callback`) verbatim as a web redirect URI.
4. Configure the following delegated Microsoft Graph permissions:
   - **Required for files:** `openid`, `profile`, `offline_access`, `User.Read`, `Files.ReadWrite.All` (`Files.ReadWrite` alone is insufficient for shared-folder shortcuts).
   - **Optional for Outlook calendars and contacts (read-only):** `Calendars.Read`, `Contacts.Read`.
   - **Optional for SharePoint (shared app):** `Sites.ReadWrite.All`.
5. Enter the **Client ID** and **Client Secret** under **Administration → System → OAuth providers → OneDrive**. They are stored encrypted in PostgreSQL and are automatically shared by [Microsoft SharePoint](./sharepoint.md).

### Microsoft 365 tenant limitations

- **Admin consent:** Tenants that block user consent require a tenant administrator to approve the app and its delegated permissions before users can connect. Blocked sign-ins fail with `OAUTH_ADMIN_CONSENT_REQUIRED`.
- **Account type mismatch:** If the app registration still permits personal accounts only, work or school sign-ins fail with `OAUTH_ACCOUNT_TYPE_NOT_ALLOWED`.
- **Public cloud only:** Authentication and API traffic are pinned to `login.microsoftonline.com` and `graph.microsoft.com`. Sovereign clouds (such as US Government or China/21Vianet) are unsupported.

## Connect and opt in to Outlook data

1. Choose **Microsoft OneDrive** in Clumoove and complete the Microsoft OAuth dialog.
2. If you also want to migrate Outlook calendars or contacts, enable the optional calendar/contact checkbox before signing in.

Clumoove persists granted scopes per connection profile. File-only connections never request `Calendars.Read` or `Contacts.Read`, avoiding unnecessary admin consent prompts. Existing connections without those scopes offer a reconnect action to add read-only calendar and contact access. Clumoove never requests calendar or contact write scopes (`Calendars.ReadWrite` / `Contacts.ReadWrite`).

## Outlook calendar migration (source only)

When `Calendars.Read` has been granted, Clumoove can migrate the signed-in user's **own** Outlook calendars one-time to any calendar-capable target (such as Nextcloud CalDAV or Google Calendar).

- **Limits:** Strictly **source-only** and **one-time migration only** (no target support, no sync, no backup or restore). Shared, delegated, group, and resource/room calendars are excluded. Existing target events are always overwritten on conflict.
- **Conversion:** Microsoft Graph events are converted to RFC 5545 iCalendar (`.ics`) at the provider boundary:

| Microsoft Graph field | iCalendar (`VEVENT`) | Notes |
|---|---|---|
| `iCalUId` (fallback: `id`) | `UID` | Prefers `iCalUId` for cross-system identity |
| `lastModifiedDateTime` / `createdDateTime` | `DTSTAMP`, `LAST-MODIFIED`, `CREATED` | UTC (`YYYYMMDDTHHMMSSZ`) |
| `start`, `end`, `isAllDay` | `DTSTART`, `DTEND` | All-day events emit `VALUE=DATE`; Windows timezone names translate to IANA (e.g. `W. Europe Standard Time` → `Europe/Berlin`) |
| `subject` | `SUMMARY` | RFC 5545 text-escaped |
| `body` (`text` / `html`) | `DESCRIPTION` | HTML bodies are stripped to plain text and logged (`body.html`) |
| `location` (`displayName`, `address`) | `LOCATION` | Combines display name and non-duplicate address parts |
| `recurrence` (`pattern`, `range`) | `RRULE` | Maps daily, weekly, monthly, and yearly patterns plus `COUNT`/`UNTIL` |
| `isReminderOn`, `reminderMinutesBeforeStart` | `VALARM` | `ACTION:DISPLAY`, `TRIGGER:-PT{N}M` |
| `organizer`, `attendees[]` | `ORGANIZER`, `ATTENDEE` | Includes role (`REQ-PARTICIPANT`, `OPT-PARTICIPANT`, `RESOURCE`) and response status |
| `isCancelled`, `showAs`, `sensitivity`, `importance`, `categories[]` | `STATUS`, `TRANSP`, `CLASS`, `PRIORITY`, `CATEGORIES` | Outlook-specific states (`oof`, `workingElsewhere`) are dropped and logged |

Properties without a standard RFC 5545 equivalent are dropped rather than silently altered and logged under `[CONVERSION_DROPPED]`: `onlineMeeting` / `onlineMeetingUrl` / `isOnlineMeeting`, `hasAttachments`, `responseRequested=false`, `showAs` (`oof`, `workingElsewhere`), `body.html`, and unrecognized timezones or unsupported recurrence patterns.

## Outlook contacts migration (source only)

When `Contacts.Read` has been granted, Clumoove lists the signed-in user's **own** contact folders (`/v1.0/me/contactFolders` plus the default folder at `/v1.0/me/contacts`) and migrates them one-time as RFC 2426 vCard 3.0 (`.vcf`) to any contact-capable target (such as Nextcloud CardDAV or Google Contacts).

- **Limits:** Strictly **source-only** and **one-time migration only** (no target support, no sync, no backup or restore). Shared or delegated mailboxes are never queried. Existing target contacts are always overwritten on conflict.
- **Conversion:**

| Microsoft Graph field | vCard 3.0 | Notes |
|---|---|---|
| `id` | `UID` | Stable identifier for CardDAV matching |
| `displayName` | `FN` | Falls back to given + surname, first email, or `Unknown` |
| `surname`, `givenName`, `middleName`, `title`, `generation` | `N` | Structured (`Family;Given;Additional;Prefixes;Suffixes`) |
| `nickName` | `NICKNAME` | Escaped text value |
| `emailAddresses[].address` | `EMAIL;TYPE=INTERNET` | One line per address |
| `mobilePhone`, `homePhones[]`, `businessPhones[]` | `TEL;TYPE=CELL` / `HOME,VOICE` / `WORK,VOICE` | One line per number |
| `homeAddress`, `businessAddress`, `otherAddress` | `ADR;TYPE=HOME` / `WORK` / `OTHER` | Omitted when all components are empty |
| `companyName`, `department`, `jobTitle` | `ORG`, `TITLE` | Company, department, and title |
| `birthday`, `businessHomePage`, `categories[]`, `personalNotes`, `lastModifiedDateTime` | `BDAY`, `URL`, `CATEGORIES`, `NOTE`, `REV` | `BDAY` as `YYYY-MM-DD`, `REV` in UTC |

Outlook-specific properties without a direct vCard 3.0 mapping (`imAddresses`, `manager`, `assistantName`, `spouseName`, `children`, `officeLocation`, `profession`, `yomiGivenName`, `yomiSurname`, `yomiCompanyName`, `initials`, `fileAs`) are dropped and recorded in the job log.

## Automatic skip rules

Non-transferable system content is skipped centrally and logged with its reason (skipped folders are not traversed):

- **Personal Vault (`specialFolder.name == "vault"`):** Excluded because interactive unlocking cannot happen in background jobs.
- **Reserved `/Forms` root folder:** A folder named `Forms` at the root of a library.
- **Version-control folders (`_vti_*`):** Folders starting with `_vti_` (such as `_vti_cnf`, `_vti_pvt`).
- **Office lock files (`~$*`):** Temporary lock files such as `~$Budget.xlsx`.
- **OneNote notebooks (`package.type == "oneNote"`):** Graph `package` items of type `oneNote`.

## Integrity verification and throttling

- **QuickXor with per-file size fallback:** OneDrive exposes `QuickXor` hashes for cryptographic verification. When Microsoft Graph omits a hash for an individual file (for example co-authored Office documents), Clumoove falls back per file to size verification and logs *verified by size only*.
- **Centralized retry handling:** All Graph calls route through one retrying request path. `HTTP 429` and `503` responses are retried up to five times (honoring `Retry-After` or bounded exponential backoff with jitter), capped at 60 seconds per request, and aborted immediately when a job is cancelled.
