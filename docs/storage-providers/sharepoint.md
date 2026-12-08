---
id: sharepoint
title: Microsoft SharePoint
sidebar_position: 6
---

# Microsoft SharePoint

Clumoove unterstützt Dokumentbibliotheken in Microsoft 365 SharePoint Online über die Microsoft Graph API (`/v1.0/drives/{library-id}`). SharePoint steht für einmalige Migrationen, wiederkehrende Synchronisationen, Snapshot-Backups (inklusive Wiederherstellung über `RangeDownloader`) sowie den Cloud-Dateimanager zur Verfügung.

:::info Funktionsumfang
SharePoint unterstützt ausschließlich Dateien (`files`) innerhalb von Dokumentbibliotheken. Für OneDrive for Business sowie Outlook-Kalender und -Kontakte (Quelle) nutze den Einstieg [Microsoft 365 (OneDrive & Outlook)](./microsoft-365.md).
:::

## Microsoft-Entra-App einrichten

SharePoint **verwendet automatisch die bestehende Microsoft-OAuth-Konfiguration** aus **Administration → System → OAuth-Anbieter → Microsoft (OneDrive & Microsoft 365)**. Du benötigst weder eine zweite App-Registrierung noch zusätzliche Umgebungsvariablen.

Prüfe in deiner Microsoft-Entra-App-Registrierung folgende Punkte:

1. **Unterstützte Kontotypen:** Die App muss für **Konten in einem beliebigen Organisationsverzeichnis (Beliebiges Microsoft Entra ID-Verzeichnis – Mandantenfähig) und persönliche Microsoft-Konten** konfiguriert sein.
2. **Web-Redirect-URI:** Übernimm exakt die unter **Administration → System → OAuth-Anbieter** angezeigte Callback-URL (`<schema>://<host>/api/oauth/callback`).
3. **Delegierte Microsoft-Graph-Berechtigungen:**
   - `openid`, `profile`, `User.Read` — Anmeldeidentität und Anzeigename
   - `offline_access` — Refresh-Tokens für Hintergrundjobs, Syncs und Backups
   - `Files.ReadWrite.All` — Lesen und Schreiben von Dateien
   - `Sites.ReadWrite.All` — SharePoint-Sites suchen, Dokumentbibliotheken auflisten sowie Dateien in der gewählten Bibliothek lesen und schreiben

### Einschränkungen in Microsoft-365-Tenants

- **Administrator-Zustimmung:** Blockiert deine Organisation die Benutzerzustimmung für Apps, muss ein Microsoft-365-Tenant-Administrator die App und ihre delegierten Berechtigungen freigeben. Es gibt keinen Fallback auf kleinere Scopes; abgelehnte Anmeldungen melden den Fehlercode `OAUTH_ADMIN_CONSENT_REQUIRED`.
- **Kontotyp-Fehler:** Lässt die App-Registrierung noch ausschließlich persönliche Konten zu, schlägt die Anmeldung mit `OAUTH_ACCOUNT_TYPE_NOT_ALLOWED` fehl.
- **Nur Public Cloud:** Clumoove bindet Authentifizierung und API-Verkehr fest an `login.microsoftonline.com` und `graph.microsoft.com`. Sovereign Clouds (z. B. US Government oder China/21Vianet) werden nicht unterstützt.

## Verbindung und Dokumentbibliothek auswählen

1. Wähle in Clumoove **Microsoft SharePoint** als Anbieter und schließe die Anmeldung mit deinem Microsoft-365-Geschäfts- oder Schulkonto ab.
2. Suche direkt im Verbindungsdialog nach einer SharePoint-Site.
3. Wähle die gewünschte Dokumentbibliothek der Site aus und speichere die Verbindung.

Clumoove speichert die gewählte Bibliothek intern über die von Microsoft Graph ausgegebene Bibliotheks-ID im Format `oauth://sharepoint/<library-id>`. Nutzer geben keine freien SharePoint-URLs ein, sodass keine zusätzliche SSRF-Angriffsfläche entsteht.

## Automatische Überspringregeln

Damit SharePoint-Systeminhalte weder unerwartet kopiert noch stillschweigend ausgelassen werden, überspringt Clumoove bestimmte Objekte zentral und protokolliert jeden Eintrag mit Begründung im Job-Log (übersprungene Ordner werden nicht durchlaufen):

- **Reservierter Stammordner `/Forms`:** Ein Ordner namens `Forms` (Groß-/Kleinschreibung ignoriert) direkt auf Bibliotheksebene. Verschachtelte Ordner (z. B. `/Dokumente/Forms`) oder Dateien bleiben unberührt.
- **Versionskontrollordner (`_vti_*`):** Ordner, deren Name mit `_vti_` beginnt (z. B. `_vti_cnf`, `_vti_pvt`, `_vti_txt`).
- **Office-Sperrdateien (`~$*`):** Temporäre Microsoft-Office-Sperrdateien wie `~$Budget.xlsx`.
- **OneNote-Notizbücher (`package.type == "oneNote"`):** Graph-Paketobjekte vom Typ `oneNote`. Reguläre `.one`-Dateien ohne Paket-Facette werden normal behandelt.

## Integritätsprüfung und Drosselung (Throttling)

- **QuickXor mit Größen-Fallback:** Clumoove prüft Dateien über den von Microsoft Graph gelieferten `QuickXor`-Hash. Liefert Graph für einzelne Dateien keinen Hash (typisch bei gemeinsam bearbeiteten Office-Dokumenten), fällt Clumoove pro Datei auf den Größenvergleich zurück, prüft die exakte Größe und vermerkt im Job-Log einen Eintrag (*verified by size only*). Dateien mit Hash behalten die vollständige kryptografische Prüfung.
- **Zentrale Wiederholungslogik:** Alle Microsoft-Graph-Aufrufe laufen über einen zentralen Retry-Pfad. Drosselungen (`HTTP 429 Too Many Requests` und `503 Service Unavailable`) werden bis zu fünfmal wiederholt. Dabei berücksichtigt Clumoove den `Retry-After`-Header (oder exponentielles Backoff mit Jitter), begrenzt die Wartezeit pro Anfrage auf maximal 60 Sekunden und bricht Wartezeiten bei Job-Abbruch sofort ab.
