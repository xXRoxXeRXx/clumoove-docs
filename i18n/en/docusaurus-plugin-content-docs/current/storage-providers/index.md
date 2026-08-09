---
id: index
title: Supported Storage Providers
sidebar_position: 1
---

# Supported Storage Providers

Clumoove supports a wide variety of cloud storages, protocols, and local network shares. All supported providers are listed in a central whitelist (`providerRegistry`); unlisted provider strings are rejected.

## Capability Matrix

| Provider | Type | OAuth | Files | Calendars | Contacts | Atomic Overwrite | Verification |
|---|---|:---:|:---:|:---:|:---:|:---:|---|
| **Nextcloud** | Cloud / Self-Host | ❌ (App Password) | ✅ | ✅ | ✅ | ✅ | File Size |
| **OpenCloud** (oCIS) | Cloud / Self-Host | ❌ (App Password/Bearer) | ✅ | ❌ | ❌ | ✅ | File Size |
| **Google Drive** | Cloud | ✅ | ✅ | ✅ | ✅ | ✅ | Crypto Hash |
| **OneDrive Personal** | Cloud | ✅ | ✅ | ❌ | ❌ | ✅ | Crypto Hash (QuickXor) |
| **Dropbox** | Cloud | ✅ | ✅ | ❌ | ❌ | ✅ | Crypto Hash |
| **STRATO HiDrive** | Cloud | ✅ | ✅ | ❌ | ❌ | ✅ | Crypto Hash |
| **Telekom MagentaCLOUD** | Cloud | ❌ (WebDAV) | ✅ | ❌ | ❌ | ✅ | File Size |
| **AWS S3 / MinIO** | Object Storage | ❌ (Access Key) | ✅ | ❌ | ❌ | ❌ | File Size |
| **Immich** | Photos / Media | ❌ (API Key) | ✅ (Photos/Videos) | ❌ | ❌ | ❌ (Virtual) | Crypto Hash |
| **Seafile** | Cloud / Self-Host | ❌ (User/Pass or Token) | ✅ | ❌ | ❌ | ❌ | File Size |
| **MEGA** | Cloud | ❌ (Email/Password) | ✅ | ❌ | ❌ | ✅ | File Size |
| **WebDAV** | Standard Protocol | ❌ (Basic Auth) | ✅ | ❌ | ❌ | ✅ | File Size |
| **SMB / SFTP** | Network Share | ❌ (SSH/SMB Auth) | ✅ | ❌ | ❌ | ✅ | File Size |
| **FTPS** | Network Share | ❌ (FTP/TLS Auth) | ✅ | ❌ | ❌ | ✅ | File Size |
| **Local Storage** | Local Path | ❌ | ✅ | ❌ | ❌ | ✅ | Crypto Hash |

:::note Explanations
- **Atomic Overwrite**: ✅ = `OVERWRITE` initially uploads to a `.tmp` file and atomically promotes it after hash/size check. ❌ = uploads directly to the final path (S3, Seafile, Immich do not support atomic promotion).
- **Verification**: *Crypto Hash* compares native provider checksums (SHA-1/MD5/SHA-256/QuickXor/HIDRIVE); *File Size* uses file size and existence verification because the provider does not expose comparable hashes (Nextcloud/WebDAV/MagentaCLOUD/Seafile/S3/SMB/SFTP/FTPS/MEGA).
- **HTTPS Requirement**: User-configured HTTP providers (Nextcloud, OpenCloud, WebDAV, Immich, Seafile, and custom S3 endpoints) strictly require HTTPS. Unencrypted HTTP and the former S3 `insecure=true` exception are not supported.
- **SSRF Protection**: Providers with `RequiresEgressValidation` check the target address against loopback/link-local (always blocked) and private RFC1918 networks (when `MIGRATION_BLOCK_PRIVATE=1`).
:::

---

Select a storage provider from the left sidebar for a detailed setup guide including developer portal steps and form field guidance.
