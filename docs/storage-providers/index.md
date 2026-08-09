---
id: index
title: Übersicht Speicher-Anbieter
sidebar_position: 1
---

# Unterstützte Speicher-Anbieter

Clumoove unterstützt eine Vielzahl von Cloud-Speichern, Protokollen und lokalen Netzwerkspeichern. Alle Anbieter sind in einer zentralen Whitelist (`providerRegistry`) hinterlegt; nicht gelistete Strings werden abgewiesen.

## Kompatibilitäts- & Feature-Matrix

| Provider | Typ | OAuth | Dateien | Kalender | Kontakte | Atomares Überschreiben | Verifizierung |
|---|---|:---:|:---:|:---:|:---:|:---:|---|
| **Nextcloud** | Cloud / Self-Host | ❌ (App-Passwort) | ✅ | ✅ | ✅ | ✅ | Dateigröße |
| **OpenCloud** (oCIS) | Cloud / Self-Host | ❌ (App-Passwort/Bearer) | ✅ | ❌ | ❌ | ✅ | Dateigröße |
| **Google Drive** | Cloud | ✅ | ✅ | ✅ | ✅ | ✅ | Krypto-Hash |
| **OneDrive Personal** | Cloud | ✅ | ✅ | ❌ | ❌ | ✅ | Krypto-Hash (QuickXor) |
| **Dropbox** | Cloud | ✅ | ✅ | ❌ | ❌ | ✅ | Krypto-Hash |
| **STRATO HiDrive** | Cloud | ✅ | ✅ | ❌ | ❌ | ✅ | Krypto-Hash |
| **Telekom MagentaCLOUD** | Cloud | ❌ (WebDAV) | ✅ | ❌ | ❌ | ✅ | Dateigröße |
| **AWS S3 / MinIO** | Object Storage | ❌ (Access Key) | ✅ | ❌ | ❌ | ❌ | Dateigröße |
| **Immich** | Fotos / Medien | ❌ (API Key) | ✅ (Bilder/Videos) | ❌ | ❌ | ❌ (Virtuell) | Krypto-Hash |
| **Seafile** | Cloud / Self-Host | ❌ (User/Pass oder Token) | ✅ | ❌ | ❌ | ❌ | Dateigröße |
| **MEGA** | Cloud | ❌ (E-Mail/Passwort) | ✅ | ❌ | ❌ | ✅ | Dateigröße |
| **WebDAV** | Standard-Protokoll | ❌ (Basic Auth) | ✅ | ❌ | ❌ | ✅ | Dateigröße |
| **SMB / SFTP** | Netzwerk-Speicher | ❌ (SSH/SMB Auth) | ✅ | ❌ | ❌ | ✅ | Dateigröße |
| **FTPS** | Netzwerk-Speicher | ❌ (FTP/TLS Auth) | ✅ | ❌ | ❌ | ✅ | Dateigröße |
| **Local Storage** | Lokaler Pfad | ❌ | ✅ | ❌ | ❌ | ✅ | Krypto-Hash |

:::note Erläuterungen
- **Atomares Überschreiben**: ✅ = `OVERWRITE` lädt zunächst in eine `.tmp`-Datei hoch und promotet sie erst nach Hash-/Größen-Check atomar. ❌ = der Upload erfolgt direkt auf den finalen Pfad (S3, Seafile, Immich unterstützen kein atomares Promoten).
- **Verifizierung**: *Krypto-Hash* vergleicht Provider-Prüfsummen (SHA-1/MD5/SHA-256/QuickXor/HIDRIVE); *Dateigröße* nutzt Größen- bzw. Existenzabgleich, da der Provider keine vergleichbaren Hashes liefert (Nextcloud/WebDAV/MagentaCLOUD/Seafile/S3/SMB/SFTP/FTPS/MEGA).
- **HTTPS-Pflicht**: Benutzerkonfigurierte HTTP-Anbieter (Nextcloud, OpenCloud, WebDAV, Immich, Seafile sowie benutzerdefinierte S3-Endpunkte) erfordern HTTPS. Unverschlüsseltes HTTP und die ehemalige S3 `insecure=true`-Ausnahme werden nicht unterstützt.
- **SSRF-Schutz**: Anbieter mit `RequiresEgressValidation` prüfen die Zieladresse gegen Loopback/Link-Local (immer blockiert) und private RFC1918-Netzwerke (bei `MIGRATION_BLOCK_PRIVATE=1`).
:::

---

Wähle in der linken Seitenleiste den gewünschten Speicher-Anbieter für eine ausführliche Einrichtungsanleitung inklusive Developer-Portal-Schritten und Formularhilfe.