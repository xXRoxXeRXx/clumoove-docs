---
id: index
title: Übersicht Speicheranbieter
sidebar_position: 1
---

# Unterstützte Speicheranbieter

Clumoove unterstützt verschiedene Cloud-Speicher, Protokolle und Netzwerkspeicher. Alle Anbieter sind in einer zentralen Liste (`providerRegistry`) definiert.

## Übersicht der Funktionen

| Speicheranbieter | Typ | OAuth | Dateien | Kalender | Kontakte | Atomares Überschreiben | Verifizierung |
|---|---|:---:|:---:|:---:|:---:|:---:|---|
| **Nextcloud** | Cloud / Self-Host | ❌ (App-Passwort) | ✅ | ✅ | ✅ | ✅ | Dateigröße |
| **OpenCloud** (oCIS) | Cloud / Self-Host | ❌ (App-Passwort/Bearer) | ✅ | ❌ | ❌ | ✅ | Dateigröße |
| **Google Drive** | Cloud | ✅ | ✅ | ✅ | ✅ | ✅ | Prüfsumme |
| **OneDrive Personal** | Cloud | ✅ | ✅ | ❌ | ❌ | ✅ | Prüfsumme (QuickXor) |
| **Dropbox** | Cloud | ✅ | ✅ | ❌ | ❌ | ✅ | Prüfsumme |
| **STRATO HiDrive** | Cloud | ✅ | ✅ | ❌ | ❌ | ✅ | Prüfsumme |
| **Telekom MagentaCLOUD** | Cloud | ❌ (WebDAV) | ✅ | ❌ | ❌ | ✅ | Dateigröße |
| **AWS S3 / MinIO** | Object Storage | ❌ (Access Key) | ✅ | ❌ | ❌ | ❌ | Dateigröße |
| **Immich** | Fotos / Medien | ❌ (API Key) | ✅ (Bilder/Videos) | ❌ | ❌ | ❌ (Virtuell) | Prüfsumme |
| **Seafile** | Cloud / Self-Host | ❌ (User/Pass oder Token) | ✅ | ❌ | ❌ | ❌ | Dateigröße |
| **MEGA** | Cloud | ❌ (E-Mail/Passwort) | ✅ | ❌ | ❌ | ✅ | Dateigröße |
| **WebDAV** | Standard-Protokoll | ❌ (Basic Auth) | ✅ | ❌ | ❌ | ✅ | Dateigröße |
| **SMB / SFTP** | Netzwerk-Speicher | ❌ (SSH/SMB Auth) | ✅ | ❌ | ❌ | ✅ | Dateigröße |
| **FTPS** | Netzwerk-Speicher | ❌ (FTP/TLS Auth) | ✅ | ❌ | ❌ | ✅ | Dateigröße |
| **Local Storage** | Lokaler Pfad | ❌ | ✅ | ❌ | ❌ | ✅ | Prüfsumme |

:::note Erläuterungen
- Atomares Überschreiben: Bei Anbietern mit ✅ lädt `OVERWRITE` zunächst eine temporäre Datei (`.tmp`) hoch und benennt sie erst nach erfolgreicher Prüfung um. Bei ❌ wird direkt auf den Zielpfad geschrieben.
- Verifizierung: *Prüfsumme* vergleicht Hashes der Anbieter (SHA-1, MD5, SHA-256, QuickXor, HIDRIVE). *Dateigröße* vergleicht Dateigrößen, falls der Anbieter keine Hashes bereitstellt.
- HTTPS-Pflicht: Web-Anbieter (Nextcloud, OpenCloud, WebDAV, Immich, Seafile sowie benutzerdefinierte S3-Endpunkte) erfordern HTTPS.
- SSRF-Schutz: Verbindungsziele werden gegen interne Adressen geprüft und bei Aktivierung von `MIGRATION_BLOCK_PRIVATE=1` auch in privaten Netzwerken blockiert.
:::

Wähle in der Seitenleiste einen Speicheranbieter aus, um Einrichtungsanleitungen und Formularbeschreibungen anzuzeigen.