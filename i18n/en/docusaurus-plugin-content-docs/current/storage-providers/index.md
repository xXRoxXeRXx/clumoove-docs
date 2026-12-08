---
id: index
title: Storage provider overview
sidebar_position: 1
---

# Supported storage providers

Clumoove supports 19 selected cloud, object, and network storage providers. Providers are explicitly allow-listed; unsupported provider values are rejected.

| Provider | Authentication | Resources | Integrity verification |
|---|---|---|---|
| Nextcloud | user/app password | files, calendars, contacts | size |
| OpenCloud | user/app password or bearer token | files | size |
| Seafile | user/password or Personal Access Token | files | size |
| MagentaCLOUD | user/app password | files | size |
| Koofr | email/username + app password | files | MD5 |
| Generic WebDAV | user/password | files | size |
| Dropbox | OAuth 2.0 | files | Dropbox Content Hash |
| Google Drive | OAuth 2.0 | files, calendars, contacts | MD5 |
| OneDrive Personal | OAuth 2.0 | files; Outlook.com calendars & contacts (source only) | QuickXor (with size fallback) |
| Microsoft 365 (OneDrive & Outlook) | OAuth 2.0 (shared Microsoft app) | files (OneDrive for Business); Outlook calendars & contacts (source only) | QuickXor (with size fallback) |
| Microsoft SharePoint | OAuth 2.0 (shared Microsoft app) | files (document libraries) | QuickXor (with size fallback) |
| Box | OAuth 2.0 | files | SHA-1 |
| STRATO HiDrive | OAuth 2.0 | files | HiDrive `chash` |
| S3-compatible | access key + secret key | files | size |
| SMB/CIFS | user/password | files | size |
| SFTP | user/password or key + host fingerprint | files | size |
| FTPS | user/password | files | size |
| Local Storage | no credentials | files | SHA-1 |
| MEGA | email/password | files | size |
| Immich | server URL + API key | files, one-time migration | SHA-1 |

## Shared constraints

- User-configured web providers (Nextcloud, OpenCloud, WebDAV, Immich, Seafile, and a custom S3 endpoint) require HTTPS. Plain HTTP and certificate bypasses are unavailable.
- Loopback and link-local destinations are always blocked. `MIGRATION_BLOCK_PRIVATE=1` also blocks private RFC1918/ULA networks.
- `OVERWRITE` is not atomic on S3, Seafile, Koofr, and Box (Box uploads a new version directly to the existing file ID instead). Immich uses only its native duplicate detection (`SKIP`) and supports neither overwrite nor rename.
- Immich cannot be used for sync, backup, or as a restore target. Local Storage is a per-user server sandbox; mutations are unavailable on Windows.

Select a provider in the navigation for setup instructions and its special requirements.
