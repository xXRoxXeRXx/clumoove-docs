---
id: index
title: Overview & Introduction
sidebar_position: 1
---

# Welcome to Clumoove Documentation

**Clumoove** is a self-hosted, open-source platform for high-performance cloud migrations and two-way synchronizations across diverse storage providers (Nextcloud, OpenCloud, WebDAV, S3, Google Drive, OneDrive Personal, Dropbox, HiDrive, MagentaCLOUD, Immich, Seafile, MEGA, SMB/SFTP, FTPS, and local storage).

:::note Key Features
- **Multi-Provider Support**: Seamless migration between cloud and on-premise storages (16 whitelisted providers).
- **Durable Transfer Queue**: Resilient PostgreSQL-backed task queue (`SELECT … FOR UPDATE SKIP LOCKED`).
- **Cryptographic Hash Verification**: 3-way checksum verification (SHA-1, MD5, SHA-256, QuickXor) after every transfer, with file size fallbacks.
- **High Security**: AES-256-GCM credential encryption, SSRF protection, 2FA/TOTP, and role-based administration.
:::

## Quick Navigation

- [🚀 Installation via Docker Compose](./installation.md)
- [⚙️ Initial Admin Setup](./initial-setup.md)
- [🔌 Connect Storage Providers](../storage-providers/index.md)
- [🔄 Single Migrations & Sync Jobs](../features-and-usage/single-migrations.md)
- [💡 Troubleshooting & Error Codes](../troubleshooting/common-errors.md)
