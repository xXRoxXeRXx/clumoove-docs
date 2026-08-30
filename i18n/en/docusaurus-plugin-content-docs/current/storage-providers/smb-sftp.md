---
id: smb-sftp
title: SMB and SFTP network storage
sidebar_position: 11
---

# SMB and SFTP network storage

Clumoove supports Windows shares through SMB/CIFS and SSH file servers through SFTP. Both providers transfer files only and verify existence and size afterwards.

## SFTP

When creating an SFTP connection, enter host, port, username, and a password or key. A trusted SHA-256 host-key fingerprint is also required, in the `SHA256:<base64>` format emitted by `ssh-keygen`. Clumoove pins this fingerprint and rejects every SSH connection that presents another server key.

Obtain the fingerprint through a trusted administrative channel, not an unverified first connection.

## SMB / CIFS

Enter the server, share name, username, and password. Clumoove requires SMB message signing and rejects servers that cannot negotiate it. SMB3 encryption is used when the server or share requires it, but cannot be enforced solely by the client. Use SMB only on trusted networks or enforce encryption at the server.
