---
id: onedrive
title: OneDrive Personal
sidebar_position: 4
---

# OneDrive Personal

Clumoove unterstützt persönliche Microsoft-Konten (**OneDrive Personal**) für Datei-Migrationen, wiederkehrende Synchronisationen, Snapshot-Backups (inklusive Wiederherstellung) sowie den Cloud-Dateimanager über die Microsoft Graph API. Verknüpfungen zu freigegebenen Ordnern werden auf das jeweilige Remote-Drive aufgelöst.

Für Geschäfts- und Schulkonten nutze den Einstieg [Microsoft 365 (OneDrive & Outlook)](./microsoft-365.md); für SharePoint-Dokumentbibliotheken den eigenen Anbieter [Microsoft SharePoint](./sharepoint.md).

## Microsoft-Entra-App einrichten

1. Erstelle unter Microsoft Entra eine vertrauliche Webanwendung.
2. Wähle als unterstützten Kontotyp **Konten in einem beliebigen Organisationsverzeichnis (Beliebiges Microsoft Entra ID-Verzeichnis – Mandantenfähig) und persönliche Microsoft-Konten**.
   - **Upgrade-Hinweis:** Wenn deine App bisher nur für persönliche Konten konfiguriert war und du zusätzlich Microsoft 365 oder SharePoint nutzen möchtest, stelle den Kontotyp einmalig auf diese Option um. Client-ID und Client-Secret bleiben unverändert.
3. Übernimm die unter **Administration → System → OAuth-Anbieter** angezeigte Callback-URL (`<schema>://<host>/api/oauth/callback`) exakt als Web-Redirect-URI.
4. Konfiguriere folgende delegierte Microsoft-Graph-Berechtigungen:
   - **Erforderlich für Dateien:** `openid`, `profile`, `offline_access`, `User.Read`, `Files.ReadWrite.All` (`Files.ReadWrite` allein reicht für freigegebene Ordnerverknüpfungen nicht aus).
   - **Optional für Outlook.com-Kalender und -Kontakte (nur lesend):** `Calendars.Read`, `Contacts.Read`.
5. Hinterlege **Client-ID** und **Client-Secret** unter **Administration → System → OAuth-Anbieter → Microsoft (OneDrive & Microsoft 365)**. Dieselbe App bedient automatisch auch Microsoft 365 und SharePoint.

## Verbindung herstellen

1. Wähle in Clumoove **OneDrive Personal** und schließe den Microsoft-OAuth-Dialog ab.
2. Möchtest du zusätzlich eigene Outlook.com-Kalender (`.ics`) oder -Kontakte (`.vcf`) einmalig als Quelle migrieren, aktiviere vor der Anmeldung das optionale Häkchen **Outlook-Kalender und -Kontakte einbeziehen (nur Lesen)**. Die vollständigen Mapping-Tabellen findest du unter [Microsoft 365 (OneDrive & Outlook)](./microsoft-365.md#outlook-kalender-migrieren-nur-quelle).

Bei reinen Dateiverbindungen werden keine Kalender- oder Kontaktberechtigungen angefragt. Bestehende Verbindungen ohne diese Scopes zeigen in der Übersicht eine Option zum erneuten Verbinden mit Kalender- und Kontaktzugriff.

## Automatische Überspringregeln

Nicht übertragbare Systeminhalte überspringt Clumoove automatisch und protokolliert jeden Eintrag im Job-Log:

- **Personal Vault (`specialFolder.name == "vault"`):** Ausgeschlossen, weil die interaktive Entsperrung nicht in einem Hintergrundjob erfolgen kann.
- **Office-Sperrdateien (`~$*`):** Temporäre Microsoft-Office-Sperrdateien wie `~$Budget.xlsx`.
- **OneNote-Notizbücher (`package.type == "oneNote"`):** Graph-Paketobjekte vom Typ `oneNote`.
- **Systemordner (`/Forms` am Root, `_vti_*`):** Werden ebenfalls nicht kopiert und nicht durchsucht.

## Integritätsprüfung und Drosselung

- **QuickXor mit Größen-Fallback:** OneDrive liefert `QuickXor`-Hashes für die kryptografische Prüfung. Stellt Microsoft Graph für eine einzelne Datei keinen Hash bereit (z. B. bei gemeinsam bearbeiteten Office-Dokumenten), fällt Clumoove pro Datei auf den Größenvergleich zurück und vermerkt *verified by size only* im Job-Log.
- **Zentrale Wiederholungslogik:** Drosselungen (`HTTP 429` und `503`) werden bis zu fünfmal gemäß `Retry-After` (oder exponentiellem Backoff mit Jitter, maximal 60 Sekunden pro Anfrage) wiederholt und bei Job-Abbruch sofort beendet.
