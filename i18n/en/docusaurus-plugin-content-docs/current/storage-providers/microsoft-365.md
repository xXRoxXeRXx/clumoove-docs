---
id: microsoft-365
title: Microsoft 365 (OneDrive & Outlook)
sidebar_position: 5
---

# Microsoft 365 (OneDrive & Outlook)

The **Microsoft 365** entry point connects Microsoft 365 work and school accounts (**OneDrive for Business**) and optionally your own **Outlook calendars** and **Outlook contacts** via the Microsoft Graph API.

- **OneDrive for Business:** Files and shared-folder shortcuts for one-time migrations, recurring synchronizations, snapshot backups (including restores), and the Cloud File Manager.
- **Outlook calendars & contacts:** Optional read-only **source** for one-time migrations to calendar/contact-capable targets such as Nextcloud (CalDAV/CardDAV) or Google.
- For personal Microsoft accounts, use [OneDrive Personal](./onedrive.md); for SharePoint document libraries, use the dedicated [Microsoft SharePoint](./sharepoint.md) provider.

## Configure the Microsoft Entra app

**Microsoft 365**, **OneDrive Personal**, and **SharePoint** share a single Microsoft Entra app registration under **Administration → System → OAuth providers → Microsoft (OneDrive & Microsoft 365)**.

1. In Microsoft Entra, create a confidential web application.
2. Under supported account types, select **Accounts in any organizational directory (Any Microsoft Entra ID tenant – Multitenant) and personal Microsoft accounts**.
   - **Upgrade note:** Existing app registrations from earlier Clumoove releases require this one-time change; your client ID and client secret remain unchanged.
3. Copy the callback URL shown in **Administration → System → OAuth providers** (`<scheme>://<host>/api/oauth/callback`) verbatim as a web redirect URI.
4. Configure the following delegated Microsoft Graph permissions:
   - **Required for OneDrive for Business:** `openid`, `profile`, `offline_access`, `User.Read`, `Files.ReadWrite.All`.
   - **Optional for Outlook calendars and contacts (read-only):** `Calendars.Read`, `Contacts.Read`.
   - **Optional for SharePoint (shared app):** `Sites.ReadWrite.All`.
5. Enter the **Client ID** and **Client Secret** under **Administration → System → OAuth providers → Microsoft (OneDrive & Microsoft 365)**.

### Microsoft 365 tenant limitations

- **Admin consent:** Tenants that block user consent require a tenant administrator to approve the app and its delegated permissions before users can connect. Blocked sign-ins fail with `OAUTH_ADMIN_CONSENT_REQUIRED`.
- **Account type mismatch:** If the app registration still allows personal accounts only, work or school sign-ins fail with `OAUTH_ACCOUNT_TYPE_NOT_ALLOWED`.
- **Public cloud only:** Authentication and API traffic are pinned to `login.microsoftonline.com` and `graph.microsoft.com`. Sovereign clouds (such as US Government or China/21Vianet) are unsupported.

## Connect and opt in to Outlook data

1. Choose **Microsoft 365** in Clumoove.
2. Enable **Include Outlook calendars and contacts (read-only)** before signing in if you want to migrate calendars or contacts alongside files.
3. Click **Connect with Microsoft 365** and sign in with your work or school account.

Clumoove persists granted scopes per connection profile. Without the opt-in checkbox, `Calendars.Read` and `Contacts.Read` are never requested, so file-only users never trigger additional admin consent. Clumoove never requests write scopes (`Calendars.ReadWrite`, `Contacts.ReadWrite`). Existing connections without Outlook scopes offer a **Reconnect with calendars & contacts** action.

## Outlook calendar migration (source only)

When `Calendars.Read` has been granted, Clumoove migrates the signed-in user's **own** Outlook calendars one-time to any calendar-capable target (such as Nextcloud CalDAV or Google Calendar).

- **Limits:** Strictly **source-only** and **one-time migration only** (no target support, no sync, no backup or restore). Shared, delegated, group, and resource/room calendars are excluded. Existing target events are always overwritten on conflict.
- **RFC 5545 (`.ics`) conversion:**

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

Properties without a standard RFC 5545 equivalent are dropped and logged under `[CONVERSION_DROPPED]`: `onlineMeeting` / `onlineMeetingUrl` / `isOnlineMeeting`, `hasAttachments`, `responseRequested=false`, `showAs` (`oof`, `workingElsewhere`), `body.html`, and unrecognized timezones or unsupported recurrence patterns.

## Outlook contacts migration (source only)

When `Contacts.Read` has been granted, Clumoove lists the signed-in user's **own** contact folders (`/v1.0/me/contactFolders` plus `/v1.0/me/contacts`) and migrates them one-time as RFC 2426 vCard 3.0 (`.vcf`) to any contact-capable target (such as Nextcloud CardDAV or Google Contacts).

- **Limits:** Strictly **source-only** and **one-time migration only** (no target support, no sync, no backup or restore). Shared or delegated mailboxes are never queried. Existing target contacts are always overwritten on conflict.
- **vCard 3.0 (`.vcf`) conversion:**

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

## Automatic skip rules, integrity, and throttling

- **Skip rules:** System content including the root `/Forms` folder, `_vti_*` folders, Office lock files (`~$*`), OneNote packages (`package.type == "oneNote"`), and Personal Vault is skipped centrally and logged with its reason.
- **QuickXor with per-file size fallback:** Files are verified via `QuickXor` hashes. When Microsoft Graph omits a hash for an individual file (for example co-authored Office documents), Clumoove verifies existence and size per file and logs *verified by size only*.
- **Centralized retry handling:** All Graph calls retry `HTTP 429` and `503` up to five times honoring `Retry-After` (or bounded exponential backoff with jitter), capped at 60 seconds per request, and abort immediately on job cancellation.
