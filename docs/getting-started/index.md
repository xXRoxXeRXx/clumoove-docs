---
id: index
title: Übersicht und Einführung
sidebar_position: 1
---

# Clumoove Dokumentation

Clumoove ist eine selbstgehostete Software für Cloud-Migrationen und Synchronisationen zwischen verschiedenen Speicheranbietern. Unterstützt werden Nextcloud, OpenCloud, WebDAV, S3, Google Drive, OneDrive Personal, Dropbox, HiDrive, MagentaCLOUD, Immich, Seafile, MEGA, SMB, SFTP, FTPS und lokaler Speicher.

:::note Eigenschaften
- Übertragungen zwischen 16 unterstützten Cloud- und Netzwerkspeichern
- Aufgaben-Warteschlange auf PostgreSQL-Basis (`SELECT FOR UPDATE SKIP LOCKED`)
- 3-Wege-Prüfsummenvalidierung (SHA-1, MD5, SHA-256, QuickXor) mit Größen-Fallback
- AES-256-GCM-Verschlüsselung für Zugangsdaten, SSRF-Schutz, 2FA und Benutzerrollen
:::

## Schnellnavigation

- [Installation mit Docker Compose](./installation.md)
- [Ersteinrichtung für Administratoren](./initial-setup.md)
- [Speicheranbieter verbinden](../storage-providers/index.md)
- [Migrationen und Sync-Jobs](../features-and-usage/single-migrations.md)
- [Fehlercodes und Behebung](../troubleshooting/common-errors.md)