---
id: audit-logging
title: Audit Logging & Security Monitoring
sidebar_position: 3
---

# Audit Logging & Security Monitoring

All security-relevant actions in Clumoove are immutably logged in the `audit_log` database table. Audit write attempts never block the primary request (best-effort execution).

## Logged Events

Audit actions are defined as backend constants (`db.AuditAction`) and include:

**Authentication & Accounts**
- `LOGIN_SUCCESS` / `LOGIN_FAILED` — successful and failed login attempts
- `SESSION_REVOKED` — revocation of a login session
- `REGISTRATION` — new user registration
- `2FA_ENABLED` / `2FA_DISABLED` — enabling/disabling of two-factor authentication

**User Management**
- `USER_CREATED` / `USER_DELETED` — user creation/deletion
- `USER_SUSPENDED` / `USER_REACTIVATED` — account suspension/reactivation
- `USER_ROLE_CHANGED` — role change (`USER` ↔ `ADMIN`)

**Migrations**
- `MIGRATION_CREATED` / `MIGRATION_STARTED` / `MIGRATION_COMPLETED` / `MIGRATION_FAILED`
- `MIGRATION_PAUSED` / `MIGRATION_RESUMED` / `MIGRATION_CANCELLED` / `MIGRATION_DELETED`

**Sync Jobs**
- `SYNC_CREATED` / `SYNC_STARTED` / `SYNC_COMPLETED` / `SYNC_FAILED`
- `SYNC_PAUSED` / `SYNC_RESUMED` / `SYNC_DELETED` / `SYNC_RECOVERED` / `SYNC_UPDATED`

**System**
- `SETTING_UPDATED` — system setting changes by administrators (including OAuth provider and SMTP configurations)

:::note No Connection Profile Audit
Creating, editing, or deleting storage profiles (connection profiles) is **not** logged in the audit log. Similarly, password reset requests are not logged as distinct audit actions (the reset flow uses separate, time-limited reset/email-change tokens).
:::

## IP Sanitization

IP addresses stored in audit logs are sanitized (stripping control characters & CR/LF to prevent log injection, CWE-117).
