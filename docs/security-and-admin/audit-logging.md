---
id: audit-logging
title: Audit-Logging und Sicherheitsüberwachung
sidebar_position: 3
---

# Audit-Logging und Sicherheitsüberwachung

Sicherheitsrelevante Aktionen werden in der Datenbank-Tabelle `audit_log` protokolliert. Schreibfehler blockieren die ursprüngliche Anfrage nicht.

## Protokollierte Ereignisse

Die Ereignis-Typen sind im Backend als Konstanten definiert (`db.AuditAction`):

### Authentifizierung und Konten
- `LOGIN_SUCCESS` / `LOGIN_FAILED`: Erfolgreiche und fehlerhafte Anmeldungen
- `SESSION_REVOKED`: Widerruf einer Sitzung
- `REGISTRATION`: Neuregistrierung von Konten
- `2FA_ENABLED` / `2FA_DISABLED`: Aktivierung und Deaktivierung von 2FA

### Benutzerverwaltung
- `USER_CREATED` / `USER_DELETED`: Erstellung und Löschung von Konten
- `USER_SUSPENDED` / `USER_REACTIVATED`: Sperrung und Freischaltung von Konten
- `USER_ROLE_CHANGED`: Änderung der Rolle (`USER` oder `ADMIN`)

### Migrationen
- `MIGRATION_CREATED` / `MIGRATION_STARTED` / `MIGRATION_COMPLETED` / `MIGRATION_FAILED`
- `MIGRATION_PAUSED` / `MIGRATION_RESUMED` / `MIGRATION_CANCELLED` / `MIGRATION_DELETED`

### Sync-Jobs
- `SYNC_CREATED` / `SYNC_STARTED` / `SYNC_COMPLETED` / `SYNC_FAILED`
- `SYNC_PAUSED` / `SYNC_RESUMED` / `SYNC_DELETED` / `SYNC_RECOVERED` / `SYNC_UPDATED`

### System
- `SETTING_UPDATED`: Änderungen an Systemeinstellungen (einschließlich OAuth-Anbietern und SMTP-Einstellungen)

:::note Speicherprofile und Passwörter
Das Erstellen, Ändern oder Löschen von Verbindungsprofilen wird nicht im Audit-Log erfasst. Auch Anfragen zum Zurücksetzen von Passwörtern werden nicht als eigene Audit-Aktion gespeichert.
:::

## Bereinigung von IP-Adressen

IP-Adressen werden vor dem Speichern im Audit-Log bereinigt (Entfernen von Steuerzeichen sowie Zeilenumbrüchen zur Vermeidung von Log-Injektionen).