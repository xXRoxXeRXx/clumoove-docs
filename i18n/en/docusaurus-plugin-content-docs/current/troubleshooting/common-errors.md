---
id: common-errors
title: Error Codes Reference
sidebar_position: 1
---

# Error Codes Reference (API Error Codes)

The Clumoove backend always returns **machine-readable `error_code` strings** upon failure (never plain text error messages). The frontend translates these via `translateApiError` into the language selected by the user. Unknown codes fall back to `errors.UNKNOWN`.

## Authentication & Accounts

| Error Code | Meaning | Resolution |
|---|---|---|
| `UNAUTHORIZED` | Missing credentials, token expired or invalid | Log in again or renew access token. |
| `CREDENTIALS_INVALID` | Invalid email/password | Verify login credentials. 5 failed attempts trigger `USER_DISABLED` (15 min). |
| `USER_DISABLED` | Account disabled (5 failed logins/2FA attempts or admin disabled) | Wait 15 minutes or contact an administrator. |
| `FORBIDDEN` | Access denied (e.g., insufficient role permissions) | Check account permissions. |
| `RATE_LIMITED` | Too many requests within the rate limit window | Wait a few minutes and retry. |
| `SETUP_ALREADY_COMPLETED` | Initial admin setup has already been completed | Bootstrap setup form is disabled. |
| `REGISTRATION_DISABLED` | Self-registration is disabled | Ask an administrator to create an account. |

## OAuth & Connections

| Error Code | Meaning | Resolution |
|---|---|---|
| `OAUTH_PROVIDER_MISSING` | OAuth provider is not yet configured by an admin | Configure Client ID/Secret under **Administration → System → OAuth Providers**. |
| `OAUTH_PROVIDER_UNKNOWN` | Unknown OAuth provider | Verify selected provider. |
| `OAUTH_ORIGIN_UNTRUSTED` | Untrusted OAuth callback origin | Configure CORS/origin or check Redirect URI in developer portal. |
| `REFRESH_TOKEN_INVALID` | OAuth refresh token expired or revoked | Re-authorize the connection via the **Reconnect** button. |
| `REFRESH_TOKEN_MISSING` | OAuth refresh token missing | Perform OAuth authorization flow again. |
| `SOURCE_URL_INVALID` / `TARGET_URL_INVALID` | Provider URL invalid or SSRF-blocked (Loopback/Link-Local/Private when `MIGRATION_BLOCK_PRIVATE=1`) | Specify a valid external HTTPS server address. |
| `SOURCE_CONNECTION_FAILED` / `TARGET_CONNECTION_FAILED` | Connection attempt to source/target failed | Check URL, credentials, and network connectivity. |
| `SEAFILE_AUTH_FAILED` | Seafile authentication failed | Check Seafile username/password or API token. |
| `MEGA_MFA_UNSUPPORTED` | MEGA account with MFA is unsupported | Use a MEGA account without multi-factor authentication. |
| `PROVIDER_UNSUPPORTED` | Provider not in the whitelist | Select a supported provider. |

## Migrations & Sync Jobs

| Error Code | Meaning | Resolution |
|---|---|---|
| `MIGRATION_NOT_OWNED` | Access to another user's migration denied | Log in as the owner of the migration. |
| `MIGRATION_INVALID_STATE` | Migration is not in the required state for action | Mind the status lifecycle (e.g., cannot start a `RUNNING` migration). |
| `MIGRATION_NOT_FOUND` | Migration does not exist or belongs to another user | Verify migration ID and account ownership. |
| `SYNC_NOT_FOUND` | Sync job does not exist or belongs to another user | Verify sync job ID and account ownership. |
| `SYNC_INVALID_STATE` | Sync job cannot be edited in its current state | Pause the active sync job before editing. |
| `SYNC_INTERVAL_INVALID` | Disallowed sync interval | Allowed values: 5, 15, 30, 60, 360, or 1440 minutes. |
| `SYNC_DIRECTION_INVALID` | Invalid sync direction | Must be either `one_way` or `two_way`. |
| `NO_SOURCE_PATHS` | No source files/folders selected | Select at least one folder or file in the browser. |
| `THREADS_OUT_OF_RANGE` | Thread count out of bounds (1–16) | Set value within the allowed range (1–16). |
| `BANDWIDTH_OUT_OF_RANGE` | Bandwidth limit out of bounds (0–1000 Mbps) | Set value within the allowed range (0–1000 Mbps). |
| `CONFLICT_STRATEGY_INVALID` | Invalid conflict strategy | Must be `SKIP`, `OVERWRITE`, or `RENAME`. |

## Inputs & Validation

| Error Code | Meaning | Resolution |
|---|---|---|
| `INVALID_BODY` | Request body invalid or exceeds maximum size limit | Check form data and resubmit request. |
| `MISSING_REQUIRED_FIELDS` | Required fields are missing | Fill in all mandatory fields. |
| `EMAIL_ALREADY_EXISTS` | Email address is already registered | Use a different email address. |
| `PASSWORD_TOO_SHORT` | Password is too short | Follow password policy (at least 12 characters). |
| `INVALID_RESOURCE_TYPE` | Invalid resource type | Allowed resource types: `files`, `calendars`, `contacts`. |

:::tip Automatic Token Rotation
A background daemon (`RunOAuthRotationDaemon`) automatically rotates OAuth refresh tokens for Google, Dropbox, OneDrive, and HiDrive prior to expiry. `REFRESH_TOKEN_INVALID` only occurs in practice if access was manually revoked by the user in the third-party provider account.
:::

:::note Complete Code List
This reference lists the most common API error codes. The complete enum of machine-readable codes lives in the backend codebase (`APIErrorCode`). Not all internal codes are expected during normal user operation.
:::
