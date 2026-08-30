---
id: verification
title: Checksum verification and reports
sidebar_position: 7
---

# Data integrity and CSV reports

For comparable provider hashes, Clumoove compares three values: source, the hash calculated while streaming, and the target hash reported by the provider. Depending on the provider, this uses SHA-1, MD5, SHA-256, Dropbox Content Hash, QuickXor, or the HiDrive hash.

Nextcloud, OpenCloud, WebDAV, MagentaCLOUD, Seafile, S3, SMB, SFTP, FTPS, and MEGA do not expose a comparable target hash; Clumoove verifies existence and file size there. ETags are not integrity evidence. See the [provider overview](../storage-providers/index.md) for details.

Verification runs automatically after a transfer. Migration and sync CSV reports then list failed tasks and indexing errors. Clumoove neutralizes formula characters at the start of CSV cells so file names and server errors are not executed as spreadsheet formulas.
