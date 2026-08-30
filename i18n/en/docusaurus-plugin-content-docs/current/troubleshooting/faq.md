---
id: faq
title: Frequently Asked Questions (FAQ)
sidebar_position: 2
---

# Frequently Asked Questions (FAQ)

### Are credentials stored in plaintext?

No. Passwords, app tokens, OAuth tokens, and session data are stored encrypted. Clumoove decrypts them only in the process that needs them and only for the necessary time.

### Does Clumoove keep files on disk between endpoints?

Normal migrations and syncs stream files through memory. Backups are the exception: they intentionally store deduplicated immutable pack files in your selected backup repository.

### What happens after a connection interruption?

Tasks retry with increasing delays. With a persistent connection loss, the job pauses and can resume after a successful reconnection. Individual indexing errors appear in the report without stopping the remaining paths.

### Can I restore a backup snapshot safely?

Yes, if you inspect the mandatory preview. It is read-only and shows conflicts before execution. Files are written to the target only after you explicitly confirm it.

### Can Clumoove operate on a local network?

Yes. Local Storage, SMB, SFTP, MinIO, and self-hosted Nextcloud, OpenCloud, WebDAV, and Seafile instances can operate internally. Leave `MIGRATION_BLOCK_PRIVATE=0` when private networks must be reachable; loopback and link-local targets are always blocked.

### Can multiple workers run at once?

Yes. Workers safely share the PostgreSQL task queue. Plan enough PostgreSQL connections and scale the `migration-worker` Compose service.
