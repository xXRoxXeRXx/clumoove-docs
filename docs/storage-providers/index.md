---
id: index
title: Übersicht Speicheranbieter
sidebar_position: 1
---

# Unterstützte Speicheranbieter

Clumoove unterstützt 19 ausgewählte Cloud-, Objekt- und Netzwerkspeicher. Alle Anbieter sind fest freigegeben; nicht unterstützte Anbieterbezeichnungen werden abgewiesen.

| Anbieter | Anmeldung | Ressourcen | Integritätsprüfung |
|---|---|---|---|
| Nextcloud | Benutzer/App-Passwort | Dateien, Kalender, Kontakte | Größe |
| OpenCloud | Benutzer/App-Passwort oder Bearer-Token | Dateien | Größe |
| Seafile | Benutzer/Passwort oder Personal Access Token | Dateien | Größe |
| MagentaCLOUD | Benutzer/App-Passwort | Dateien | Größe |
| Koofr | E-Mail/Benutzername + App-Passwort | Dateien | MD5 |
| Generisches WebDAV | Benutzer/Passwort | Dateien | Größe |
| Dropbox | OAuth 2.0 | Dateien | Dropbox Content Hash |
| Google Drive | OAuth 2.0 | Dateien, Kalender, Kontakte | MD5 |
| OneDrive Personal | OAuth 2.0 | Dateien; Outlook.com-Kalender & -Kontakte (nur Quelle) | QuickXor (mit Größen-Fallback) |
| Microsoft 365 (OneDrive & Outlook) | OAuth 2.0 (gemeinsame Microsoft-App) | Dateien (OneDrive for Business); Outlook-Kalender & -Kontakte (nur Quelle) | QuickXor (mit Größen-Fallback) |
| Microsoft SharePoint | OAuth 2.0 (gemeinsame Microsoft-App) | Dateien (Dokumentbibliotheken) | QuickXor (mit Größen-Fallback) |
| Box | OAuth 2.0 | Dateien | SHA-1 |
| STRATO HiDrive | OAuth 2.0 | Dateien | HiDrive-`chash` |
| S3-kompatibel | Access Key + Secret Key | Dateien | Größe |
| SMB/CIFS | Benutzer/Passwort | Dateien | Größe |
| SFTP | Benutzer/Passwort oder Schlüssel + Host-Fingerprint | Dateien | Größe |
| FTPS | Benutzer/Passwort | Dateien | Größe |
| Local Storage | keine Zugangsdaten | Dateien | SHA-1 |
| MEGA | E-Mail/Passwort | Dateien | Größe |
| Immich | Server-URL + API-Schlüssel | Dateien, einmalige Migration | SHA-1 |

## Gemeinsame Grenzen

- Benutzerdefinierte Web-Anbieter (Nextcloud, OpenCloud, WebDAV, Immich, Seafile und ein eigener S3-Endpunkt) benötigen HTTPS. Klartext-HTTP und Zertifikatsumgehungen sind nicht verfügbar.
- Loopback- und Link-Local-Ziele werden immer blockiert. `MIGRATION_BLOCK_PRIVATE=1` blockiert zusätzlich private RFC1918-/ULA-Netze.
- `OVERWRITE` ist bei S3, Seafile, Koofr und Box nicht atomar (Box lädt stattdessen direkt eine neue Dateiversion auf die bestehende Datei-ID hoch). Immich verwendet ausschließlich seine native Duplikaterkennung (`SKIP`) und unterstützt weder Überschreiben noch Umbenennen.
- Immich ist nicht für Syncs, Backups oder Wiederherstellungsziele verfügbar. Local Storage ist ein pro Benutzer isolierter Server-Sandboxspeicher; Veränderungen sind unter Windows nicht verfügbar.

Wähle in der Navigation einen Anbieter für die jeweilige Einrichtung und besondere Anforderungen.
