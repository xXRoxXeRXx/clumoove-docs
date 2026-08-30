---
id: audit-logging
title: Audit logging and security monitoring
sidebar_position: 3
---

# Audit logging and security monitoring

Security- and operations-relevant actions are recorded best-effort in `audit_log`. An audit-write failure never blocks the user's primary action.

## Recorded events

| Area | Examples |
|---|---|
| Accounts | login, failed login, registration, session revocation, 2FA changes |
| Connections and file manager | connection created, changed, or deleted; file upload completed; directory created |
| Transfers | migrations and syncs created, started, paused, resumed, completed, failed, or deleted |
| Backups and restores | backup and snapshot events, repository checks, and restore creation, preview, start, completion, or cancellation |
| Administration | user and role changes, suspensions, and system, SMTP, or OAuth-provider settings |

Audit events contain no passwords, tokens, or other secrets. Paths are also not a normal part of event details.

## Access and IP addresses

Only administrators can view the audit log. IP values are stripped of control characters and line breaks before storage to prevent log injection.
