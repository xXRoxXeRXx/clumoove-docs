---
id: index
title: Übersicht & Einführung
sidebar_position: 1
---

# Willkommen zur Clumoove Dokumentation

**Clumoove** ist eine selbstgehostete Open-Source-Plattform für Hochleistungs-Cloud-Migrationen und Zwei-Wege-Synchronisationen zwischen verschiedenen Speicheranbietern (Nextcloud, OpenCloud, WebDAV, S3, Google Drive, OneDrive Personal, Dropbox, HiDrive, MagentaCLOUD, Immich, Seafile, MEGA, SMB/SFTP, FTPS und lokalem Speicher).

:::note Kernmerkmale
- **Multi-Provider Support**: Nahtlose Migration zwischen Cloud- und On-Premise-Speichern (16 Whitelist-Anbieter).
- **Durable Transfer Queue**: Ausfallsichere Warteschlange auf PostgreSQL-Basis (`SELECT … FOR UPDATE SKIP LOCKED`).
- **Cryptographic Hash Verification**: 3-Wege-Prüfsummenvalidierung (SHA-1, MD5, SHA-256, QuickXor) nach jeder Übertragung, mit Dateigrößen-Fallback.
- **Hohe Sicherheit**: AES-256-GCM Verschlüsselung von Zugangsdaten, SSRF-Schutz, 2FA/TOTP und rollenbasierte Administration.
:::

## Schnellnavigation

- [🚀 Installation via Docker Compose](./installation.md)
- [⚙️ Erste Admin-Einrichtung](./initial-setup.md)
- [🔌 Speicher-Anbieter verbinden](../storage-providers/index.md)
- [🔄 Einzel-Migrationen & Sync-Jobs](../features-and-usage/single-migrations.md)
- [💡 Fehlerbehebung & Error Codes](../troubleshooting/common-errors.md)