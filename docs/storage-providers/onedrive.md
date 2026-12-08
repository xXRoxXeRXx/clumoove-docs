---
id: onedrive
title: Microsoft OneDrive
sidebar_position: 4
---

# Microsoft OneDrive (Personal & Business)

Clumoove unterstützt sowohl persönliche Microsoft-Konten (**OneDrive Personal**) als auch Microsoft-365-Geschäfts- und Schulkonten (**OneDrive for Business**) über die Microsoft Graph API und den `/common`-OAuth-Endpunkt. Der Kontotyp (`personal` oder `business`) wird zur Laufzeit automatisch über `driveType` erkannt; bestehende Personal-Verbindungen laufen ohne erneute Anmeldung weiter.

Verknüpfungen zu freigegebenen Ordnern werden auf das zugehörige Remote-Drive aufgelöst. Für SharePoint-Dokumentbibliotheken steht der eigene Anbieter [Microsoft SharePoint](./sharepoint.md) bereit.

## Microsoft-Entra-App einrichten

1. Erstelle unter Microsoft Entra eine vertrauliche Webanwendung.
2. Wähle bei den unterstützten Kontotypen **Konten in einem beliebigen Organisationsverzeichnis (Beliebiges Microsoft Entra ID-Verzeichnis – Mandantenfähig) und persönliche Microsoft-Konten**.
   - **Upgrade-Hinweis:** Wenn du eine bestehende App-Registrierung von einer älteren Clumoove-Version übernimmst, stelle den Kontotyp einmalig auf diese Option um. Client-ID und Client-Secret bleiben unverändert.
3. Übernimm die unter **Administration → System → OAuth-Anbieter** angezeigte Callback-URL (`<schema>://<host>/api/oauth/callback`) exakt als Web-Redirect-URI.
4. Konfiguriere folgende delegierte Microsoft-Graph-Berechtigungen:
   - **Erforderlich für Dateien:** `openid`, `profile`, `offline_access`, `User.Read`, `Files.ReadWrite.All` (`Files.ReadWrite` allein reicht für freigegebene Ordnerverknüpfungen nicht aus).
   - **Optional für Outlook-Kalender und -Kontakte (nur lesend):** `Calendars.Read`, `Contacts.Read`.
   - **Optional für SharePoint (gemeinsame App):** `Sites.ReadWrite.All`.
5. Hinterlege **Client-ID** und **Client-Secret** unter **Administration → System → OAuth-Anbieter → OneDrive**. Die Angaben werden verschlüsselt in PostgreSQL gespeichert und automatisch auch von [Microsoft SharePoint](./sharepoint.md) genutzt.

### Einschränkungen in Microsoft-365-Tenants

- **Administrator-Zustimmung:** Blockiert ein Microsoft-365-Tenant die Benutzerzustimmung, muss ein Tenant-Administrator die App und ihre Berechtigungen vorab freigeben. Abgelehnte Anmeldungen liefern den Fehler `OAUTH_ADMIN_CONSENT_REQUIRED`.
- **Kontotyp-Fehler:** Ist die App noch auf persönliche Konten beschränkt, schlagen Geschäfts- oder Schulanmeldungen mit `OAUTH_ACCOUNT_TYPE_NOT_ALLOWED` fehl.
- **Nur Public Cloud:** Authentifizierung und API-Verkehr sind fest auf `login.microsoftonline.com` und `graph.microsoft.com` begrenzt. Sovereign Clouds (z. B. US Government oder China/21Vianet) werden nicht unterstützt.

## Verbindung herstellen und Outlook-Option wählen

1. Wähle in Clumoove **Microsoft OneDrive** und starte den Microsoft-OAuth-Dialog.
2. Wenn du zusätzlich Outlook-Kalender oder -Kontakte migrieren möchtest, aktiviere vor der Anmeldung das optionale Häkchen für Kalender und Kontakte.

Clumoove speichert die tatsächlich gewährten Scopes pro Verbindungsprofil. Bei reinen Dateiverbindungen werden `Calendars.Read` und `Contacts.Read` nie angefragt, sodass keine zusätzliche Admin-Zustimmung ausgelöst wird. Bestehende Verbindungen ohne diese Scopes zeigen in der Übersicht eine Option zum erneuten Verbinden mit Kalender- und Kontaktzugriff. Schreibrechte für Kalender oder Kontakte (`Calendars.ReadWrite`, `Contacts.ReadWrite`) fragt Clumoove grundsätzlich nicht an.

## Outlook-Kalender migrieren (nur Quelle)

Mit gewährter Berechtigung `Calendars.Read` kann Clumoove die **eigenen** Outlook-Kalender des angemeldeten Kontos einmalig in ein kalenderfähiges Zielsystem (z. B. Nextcloud CalDAV oder Google Kalender) übertragen.

- **Einschränkungen:** Ausschließlich als **Quelle** für **einmalige Migrationen** (kein Ziel, kein Sync, kein Backup/Restore). Freigegebene, delegierte, Gruppen- und Ressourcen-/Raumkalender werden herausgefiltert. Bestehende Zieltermine werden bei Konflikten immer überschrieben.
- **Konvertierung:** Microsoft-Graph-Termine werden an der Provider-Grenze nach RFC 5545 (`.ics`) umgewandelt:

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

Eigenschaften ohne Standard-Entsprechung in RFC 5545 werden nicht stillschweigend verändert, sondern verworfen und im Job-Log unter `[CONVERSION_DROPPED]` aufgeführt: `onlineMeeting` / `onlineMeetingUrl` / `isOnlineMeeting`, `hasAttachments`, `responseRequested=false`, `showAs` (`oof`, `workingElsewhere`), `body.html` sowie unbekannte Zeitzonen oder nicht unterstützte Wiederholungsmuster.

## Outlook-Kontakte migrieren (nur Quelle)

Mit gewährter Berechtigung `Contacts.Read` liest Clumoove die **eigenen** Kontaktordner des angemeldeten Kontos (`/v1.0/me/contactFolders` sowie den Standardordner `/v1.0/me/contacts`) und überträgt sie einmalig als RFC 2426 vCard 3.0 (`.vcf`) in ein kontaktfähiges Ziel (z. B. Nextcloud CardDAV oder Google Kontakte).

- **Einschränkungen:** Ausschließlich als **Quelle** für **einmalige Migrationen** (kein Ziel, kein Sync, kein Backup/Restore). Freigegebene oder delegierte Postfächer werden nicht abgefragt. Bestehende Zielkontakte werden bei Konflikten immer überschrieben.
- **Konvertierung:**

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

## Automatische Überspringregeln

Nicht übertragbare Systeminhalte überspringt Clumoove zentral und dokumentiert jeden übersprungenen Eintrag im Job-Log (übersprungene Ordner werden nicht durchsucht):

- **Personal Vault (`specialFolder.name == "vault"`):** Ausgeschlossen, weil die interaktive Entsperrung in Hintergrundjobs nicht möglich ist.
- **Reservierter Stammordner `/Forms`:** Ordner `Forms` direkt im Wurzelverzeichnis einer Bibliothek.
- **Versionskontrollordner (`_vti_*`):** Ordner mit Präfix `_vti_` (z. B. `_vti_cnf`, `_vti_pvt`).
- **Office-Sperrdateien (`~$*`):** Temporäre Sperrdateien wie `~$Budget.xlsx`.
- **OneNote-Notizbücher (`package.type == "oneNote"`):** Graph-Paketobjekte vom Typ `oneNote`.

## Integritätsprüfung und Drosselung (Throttling)

- **QuickXor mit Größen-Fallback:** OneDrive liefert `QuickXor`-Hashes für die kryptografische Prüfung. Stellt Microsoft Graph für eine einzelne Datei keinen Hash bereit (z. B. bei gemeinsam bearbeiteten Office-Dokumenten), fällt Clumoove für diese Datei auf den Größenvergleich zurück und vermerkt *verified by size only* im Job-Log.
- **Zentrale Wiederholungslogik:** Alle Graph-Anfragen laufen über denselben Retry-Pfad. Bei `HTTP 429` oder `503` wiederholt Clumoove bis zu fünfmal (gemäß `Retry-After` oder exponentiellem Backoff mit Jitter), begrenzt Wartezeiten pro Anfrage auf maximal 60 Sekunden und bricht sofort ab, wenn der Job gestoppt wird.
