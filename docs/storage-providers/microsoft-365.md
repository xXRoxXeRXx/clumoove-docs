---
id: microsoft-365
title: Microsoft 365 (OneDrive & Outlook)
sidebar_position: 5
---

# Microsoft 365 (OneDrive & Outlook)

Über den Einstieg **Microsoft 365** bindet Clumoove Microsoft-365-Geschäfts- und Schulkonten (**OneDrive for Business**) sowie optional deine eigenen **Outlook-Kalender** und **Outlook-Kontakte** über die Microsoft Graph API an.

- **OneDrive for Business:** Dateien und freigegebene Ordnerverknüpfungen für einmalige Migrationen, wiederkehrende Synchronisationen, Snapshot-Backups (inklusive Wiederherstellung) sowie den Cloud-Dateimanager.
- **Outlook-Kalender & -Kontakte:** Optionale, schreibgeschützte **Quelle** für einmalige Migrationen in Zielsysteme wie Nextcloud (CalDAV/CardDAV) oder Google.
- Für persönliche Konten nutze [OneDrive Personal](./onedrive.md); für SharePoint-Dokumentbibliotheken den eigenen Anbieter [Microsoft SharePoint](./sharepoint.md).

## Microsoft-Entra-App einrichten

**Microsoft 365**, **OneDrive Personal** und **SharePoint** teilen sich eine einzige Microsoft-Entra-App-Registrierung unter **Administration → System → OAuth-Anbieter → Microsoft (OneDrive & Microsoft 365)**.

1. Erstelle unter Microsoft Entra eine vertrauliche Webanwendung.
2. Wähle bei den unterstützten Kontotypen **Konten in einem beliebigen Organisationsverzeichnis (Beliebiges Microsoft Entra ID-Verzeichnis – Mandantenfähig) und persönliche Microsoft-Konten**.
   - **Upgrade-Hinweis:** Bestehende App-Registrierungen aus früheren Clumoove-Versionen müssen einmalig auf diese Option umgestellt werden; Client-ID und Client-Secret bleiben unverändert.
3. Übernimm die unter **Administration → System → OAuth-Anbieter** angezeigte Callback-URL (`<schema>://<host>/api/oauth/callback`) exakt als Web-Redirect-URI.
4. Konfiguriere folgende delegierte Microsoft-Graph-Berechtigungen:
   - **Erforderlich für OneDrive for Business:** `openid`, `profile`, `offline_access`, `User.Read`, `Files.ReadWrite.All`.
   - **Optional für Outlook-Kalender und -Kontakte (nur lesend):** `Calendars.Read`, `Contacts.Read`.
   - **Optional für SharePoint (gemeinsame App):** `Sites.ReadWrite.All`.
5. Hinterlege **Client-ID** und **Client-Secret** unter **Administration → System → OAuth-Anbieter → Microsoft (OneDrive & Microsoft 365)**.

### Einschränkungen in Microsoft-365-Tenants

- **Administrator-Zustimmung:** Blockiert deine Organisation die Benutzerzustimmung, muss ein Tenant-Administrator die App und ihre Berechtigungen freigeben. Abgelehnte Anmeldungen liefern den Fehler `OAUTH_ADMIN_CONSENT_REQUIRED`.
- **Kontotyp-Fehler:** Ist die App-Registrierung noch auf persönliche Konten beschränkt, schlagen Geschäfts- oder Schulanmeldungen mit `OAUTH_ACCOUNT_TYPE_NOT_ALLOWED` fehl.
- **Nur Public Cloud:** Authentifizierung und API-Verkehr sind fest auf `login.microsoftonline.com` und `graph.microsoft.com` begrenzt. Sovereign Clouds (z. B. US Government oder China/21Vianet) werden nicht unterstützt.

## Verbindung herstellen und Outlook-Option wählen

1. Wähle in Clumoove **Microsoft 365**.
2. Aktiviere vor der Anmeldung das Häkchen **Outlook-Kalender und -Kontakte einbeziehen (nur Lesen)**, wenn du neben Dateien auch Kalender oder Kontakte migrieren möchtest.
3. Klicke auf **Mit Microsoft 365 verbinden** und melde dich mit deinem Geschäfts- oder Schulkonto an.

Clumoove speichert die gewährten Scopes pro Verbindungsprofil. Ohne aktives Häkchen werden `Calendars.Read` und `Contacts.Read` nie angefragt, sodass reine Datei-Nutzer keine zusätzliche Admin-Zustimmung auslösen. Schreibrechte (`Calendars.ReadWrite`, `Contacts.ReadWrite`) fragt Clumoove grundsätzlich nicht an. Bestehende Verbindungen ohne Outlook-Scopes bieten in der Übersicht die Aktion **Mit Kalendern & Kontakten neu verbinden**.

## Outlook-Kalender migrieren (nur Quelle)

Mit gewährter Berechtigung `Calendars.Read` überträgt Clumoove die **eigenen** Outlook-Kalender des angemeldeten Kontos einmalig in ein kalenderfähiges Zielsystem (z. B. Nextcloud CalDAV oder Google Kalender).

- **Einschränkungen:** Ausschließlich als **Quelle** für **einmalige Migrationen** (kein Ziel, kein Sync, kein Backup/Restore). Freigegebene, delegierte, Gruppen- und Ressourcen-/Raumkalender werden herausgefiltert. Bestehende Zieltermine werden bei Konflikten immer überschrieben.
- **Konvertierung nach RFC 5545 (`.ics`):**

| Microsoft-Graph-Feld | iCalendar (`VEVENT`) | Hinweise |
|---|---|---|
| `iCalUId` (Fallback: `id`) | `UID` | Bevorzugt `iCalUId` für systemübergreifende Zuordnung |
| `lastModifiedDateTime` / `createdDateTime` | `DTSTAMP`, `LAST-MODIFIED`, `CREATED` | UTC (`YYYYMMDDTHHMMSSZ`) |
| `start`, `end`, `isAllDay` | `DTSTART`, `DTEND` | Ganztägige Termine als `VALUE=DATE`; Windows-Zeitzonen werden in IANA-Zeitzonen übersetzt (z. B. `W. Europe Standard Time` → `Europe/Berlin`) |
| `subject` | `SUMMARY` | RFC-5545-escaped |
| `body` (`text` / `html`) | `DESCRIPTION` | HTML-Inhalte werden in Klartext umgewandelt und im Log vermerkt (`body.html`) |
| `location` (`displayName`, `address`) | `LOCATION` | Kombiniert Anzeigename und Adressbestandteile |
| `recurrence` (`pattern`, `range`) | `RRULE` | Unterstützt tägliche, wöchentliche, monatliche und jährliche Muster sowie `COUNT`/`UNTIL` |
| `isReminderOn`, `reminderMinutesBeforeStart` | `VALARM` | `ACTION:DISPLAY`, `TRIGGER:-PT{N}M` |
| `organizer`, `attendees[]` | `ORGANIZER`, `ATTENDEE` | Inklusive Rolle (`REQ-PARTICIPANT`, `OPT-PARTICIPANT`, `RESOURCE`) und Antwortstatus |
| `isCancelled`, `showAs`, `sensitivity`, `importance`, `categories[]` | `STATUS`, `TRANSP`, `CLASS`, `PRIORITY`, `CATEGORIES` | Outlook-spezifische Werte (`oof`, `workingElsewhere`) werden verworfen und protokolliert |

Eigenschaften ohne Standard-Entsprechung in RFC 5545 werden verworfen und im Job-Log unter `[CONVERSION_DROPPED]` aufgeführt: `onlineMeeting` / `onlineMeetingUrl` / `isOnlineMeeting`, `hasAttachments`, `responseRequested=false`, `showAs` (`oof`, `workingElsewhere`), `body.html` sowie unbekannte Zeitzonen oder nicht unterstützte Wiederholungsmuster.

## Outlook-Kontakte migrieren (nur Quelle)

Mit gewährter Berechtigung `Contacts.Read` liest Clumoove die **eigenen** Kontaktordner des angemeldeten Kontos (`/v1.0/me/contactFolders` sowie den Standardordner `/v1.0/me/contacts`) und überträgt sie einmalig als RFC 2426 vCard 3.0 (`.vcf`) in ein kontaktfähiges Ziel (z. B. Nextcloud CardDAV oder Google Kontakte).

- **Einschränkungen:** Ausschließlich als **Quelle** für **einmalige Migrationen** (kein Ziel, kein Sync, kein Backup/Restore). Freigegebene oder delegierte Postfächer werden nicht abgefragt. Bestehende Zielkontakte werden bei Konflikten immer überschrieben.
- **Konvertierung nach vCard 3.0 (`.vcf`):**

| Microsoft-Graph-Feld | vCard 3.0 | Hinweise |
|---|---|---|
| `id` | `UID` | Stabile ID für CardDAV-Zuordnung |
| `displayName` | `FN` | Fallback auf Vor-/Nachname, erste E-Mail oder `Unknown` |
| `surname`, `givenName`, `middleName`, `title`, `generation` | `N` | Strukturiert (`Nachname;Vorname;Weitere;Präfix;Suffix`) |
| `nickName` | `NICKNAME` | Escaped |
| `emailAddresses[].address` | `EMAIL;TYPE=INTERNET` | Eine Zeile pro Adresse |
| `mobilePhone`, `homePhones[]`, `businessPhones[]` | `TEL;TYPE=CELL` / `HOME,VOICE` / `WORK,VOICE` | Eine Zeile pro Rufnummer |
| `homeAddress`, `businessAddress`, `otherAddress` | `ADR;TYPE=HOME` / `WORK` / `OTHER` | Wird ausgelassen, wenn alle Felder leer sind |
| `companyName`, `department`, `jobTitle` | `ORG`, `TITLE` | Organisation, Abteilung und Position |
| `birthday`, `businessHomePage`, `categories[]`, `personalNotes`, `lastModifiedDateTime` | `BDAY`, `URL`, `CATEGORIES`, `NOTE`, `REV` | `BDAY` als `YYYY-MM-DD`, `REV` als UTC |

Outlook-spezifische Felder ohne direkte vCard-3.0-Zuordnung (`imAddresses`, `manager`, `assistantName`, `spouseName`, `children`, `officeLocation`, `profession`, `yomiGivenName`, `yomiSurname`, `yomiCompanyName`, `initials`, `fileAs`) werden verworfen und im Job-Log protokolliert.

## Automatische Überspringregeln, Integrität und Drosselung

- **Überspringregeln:** Systeminhalte wie der Stammordner `/Forms`, `_vti_*`-Ordner, Office-Sperrdateien (`~$*`), OneNote-Pakete (`package.type == "oneNote"`) und Personal Vault werden zentral übersprungen und mit Begründung im Job-Log festgehalten.
- **QuickXor mit Größen-Fallback:** Dateien werden per `QuickXor`-Hash verifiziert. Liefert Microsoft Graph für eine Datei keinen Hash (z. B. bei gemeinsam bearbeiteten Office-Dokumenten), prüft Clumoove pro Datei Existenz und Größe und vermerkt *verified by size only* im Job-Log.
- **Zentrale Wiederholungslogik:** Alle Graph-Aufrufe wiederholen `HTTP 429` und `503` bis zu fünfmal gemäß `Retry-After` (oder exponentiellem Backoff mit Jitter), begrenzt auf maximal 60 Sekunden pro Anfrage, und brechen Wartezeiten bei Job-Abbruch sofort ab.
