---
id: box
title: Box
sidebar_position: 7
---

# Box

Clumoove unterstützt Datei-Migrationen, wiederkehrende Synchronisationen, Snapshot-Backups (inklusive Wiederherstellung) sowie den Cloud-Dateimanager für Box über die Box Content API v2 mit OAuth 2.0.

:::info Funktionsumfang
Box unterstützt ausschließlich Dateien (`files`). Kalender und Kontakte stehen nicht zur Verfügung. Da Box kein atomares Umbenennen unterstützt, lädt Clumoove bei `OVERWRITE` eine neue Dateiversion direkt auf die bestehende Datei-ID hoch.
:::

## Entwickler-Einrichtung: App in der Box Developer Console erstellen

### Schritt 1: Custom App anlegen
1. Öffne die [Box Developer Console](https://app.box.com/developers/console).
2. Klicke auf **Create New App** und wähle **Custom App**.
3. Gib einen App-Namen ein (z. B. `Clumoove`), wähle einen Verwendungszweck und wähle als Authentifizierungsmethode **User Authentication (OAuth 2.0)**.
4. Klicke auf **Create App**.

### Schritt 2: Redirect-URI und Berechtigungen (Scopes) konfigurieren
1. Öffne in der App den Reiter **Configuration**.
2. Trage unter **OAuth 2.0 Redirect URIs** exakt die Callback-URL aus **Administration → System → OAuth-Anbieter** ein (`<schema>://<host>/api/oauth/callback`, z. B. `https://clumoove.example.com/api/oauth/callback`).
3. Aktiviere unter **Application Scopes** den Lese- und Schreibzugriff für Dateien und Ordner (**Read and write all files and folders stored in Box**).
4. Speichere die Änderungen über **Save Changes**.
5. Kopiere unter **OAuth 2.0 Credentials** die **Client ID** und das **Client Secret**.

:::note Scope-Übergabe
Clumoove lässt den `scope`-Parameter im OAuth-Autorisierungsaufruf bewusst weg, damit Box exakt die in der Box Developer Console konfigurierten App-Berechtigungen anwendet.
:::

### Schritt 3: Zugangsdaten in Clumoove hinterlegen
1. Melde dich als Administrator an und öffne **Administration → System → OAuth-Anbieter**.
2. Wähle **Box**.
3. Trage **Client ID** und **Client Secret** ein und speichere. Die Angaben werden AES-256-GCM-verschlüsselt in der Datenbank abgelegt.

## Verbindung in Clumoove herstellen

1. Öffne **Einstellungen → Verbindungen → Neue Verbindung** (oder den Verbindungsdialog einer Aufgabe) und wähle **Box**.
2. Klicke auf **Mit Box verbinden** und bestätige den Zugriff im Box-OAuth-Dialog.

Box verwendet einmalig gültige, rotierende Refresh-Tokens (Single-Use Refresh Tokens). Clumoove serialisiert jede Token-Erneuerung über einen Compare-and-Swap-Lock, sodass parallele Worker-Threads oder geplante Jobs einen Refresh-Token nicht gegenseitig ungültig machen. Widerruft Box die Autorisierung dennoch, autorisiere die Verbindung erneut.

## Uploads, Überschreiben und Integritätsprüfung

- **Integritätsprüfung (`cryptographic_hash`):** Box liefert native SHA-1-Dateihashes, die Clumoove als `SHA1:<hex>` normalisiert und beim Transfer gegen Quelle und Stream prüft.
- **Upload-Verfahren:** Dateien bis einschließlich `50.000.000` Bytes (50 MB) werden als einzelner Multipart-Request inklusive SHA-1-Prüfsumme übertragen. Größere Dateien streamt Clumoove über Box Chunked Upload Sessions ohne lokale Festplattenzwischenspeicherung.
- **Verhalten bei `OVERWRITE`:** Da Box kein atomares Umbenennen von temporären Dateien unterstützt (`SupportsAtomicRename() == false`), lädt Clumoove beim Überschreiben eine neue Dateiversion direkt auf die vorhandene Box-Datei-ID hoch (`POST /files/{id}/content` bzw. `POST /files/{id}/upload_sessions`). Schlägt der Upload fehl, bleibt die bisherige Version in Box unverändert erhalten.
- **Backups & Wiederherstellung:** Box implementiert `RangeDownloader`, sodass bei Snapshot-Wiederherstellungen gezielt einzelne 4-MiB-Blöcke aus Backup-Packs geladen werden können.

## Übersprungene Elemente, Einschränkungen und Namensregeln

- **Automatisch übersprungene Objekte:** Box Notes (`.boxnote`), Box Canvas (`.boxcanvas`) und `web_link`-Verknüpfungen lassen sich nicht als reguläre Dateien exportieren. Clumoove erkennt sie beim Indexieren, überspringt sie und protokolliert den Grund im Aufgabenbericht.
- **Download-gesperrte Dateien:** Ist der Download einer Datei durch eine Box-Richtlinie gesperrt (HTTP `403`), schlägt die Aufgabe für diese Datei dauerhaft ohne unnötige Wiederholungen fehl.
- **Namensregeln:** Ordnerlisten in Box sind nicht Groß-/Kleinschreibungs-sensitiv. Bei Zielpfaden bereinigt Clumoove `/` und `\`, entfernt führende und abschließende Leerzeichen, stellt `.` und `..` ein Präfix voran und begrenzt Dateinamen auf 255 Zeichen.
- **Downloads & Cloud-Dateimanager:** `302`-Weiterleitungen zu `dl.boxcloud.com` werden vor dem Verbindungsaufbau gegen die SSRF-Regeln geprüft; der `Authorization`-Header wird bei der Weiterleitung entfernt. Im Cloud-Dateimanager nutzt Box native Ordner- und Datei-IDs (Root `"0"`), serverseitiges Kopieren und Vorschaubilder (`.png`/`.jpg`).
