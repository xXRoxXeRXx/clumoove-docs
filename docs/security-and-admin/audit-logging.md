---
id: audit-logging
title: Audit-Logging & Sicherheitsüberwachung
sidebar_position: 3
---

# Audit-Logging & Sicherheitsüberwachung

Alle sicherheitsrelevanten Aktionen in Clumoove werden unveränderlich in der Datenbank-Tabelle `audit_log` protokolliert. Schreibversuche blockieren nie den primären Request (Best-Effort).

## Protokollierte Ereignisse

Die Audit-Actions sind als Konstanten im Backend definiert (`db.AuditAction`) und umfassen:

**Authentifizierung & Konten**
- `LOGIN_SUCCESS` / `LOGIN_FAILED` — erfolgreiche und fehlgeschlagene Anmeldungen
- `SESSION_REVOKED` — Widerruf einer Login-Sitzung
- `REGISTRATION` — Neuregistrierung
- `2FA_ENABLED` / `2FA_DISABLED` — Aktivierung/Deaktivierung der Zwei-Faktor-Authentifizierung

**Benutzerverwaltung**
- `USER_CREATED` / `USER_DELETED` — Konto anlegen/löschen
- `USER_SUSPENDED` / `USER_REACTIVATED` — Sperren/Reaktivieren
- `USER_ROLE_CHANGED` — Rollenänderung (USER ↔ ADMIN)

**Migrationen**
- `MIGRATION_CREATED` / `MIGRATION_STARTED` / `MIGRATION_COMPLETED` / `MIGRATION_FAILED`
- `MIGRATION_PAUSED` / `MIGRATION_RESUMED` / `MIGRATION_CANCELLED` / `MIGRATION_DELETED`

**Sync-Jobs**
- `SYNC_CREATED` / `SYNC_STARTED` / `SYNC_COMPLETED` / `SYNC_FAILED`
- `SYNC_PAUSED` / `SYNC_RESUMED` / `SYNC_DELETED` / `SYNC_RECOVERED` / `SYNC_UPDATED`

**System**
- `SETTING_UPDATED` — Änderungen an Systemeinstellungen durch Administratoren (inkl. OAuth-Provider- und SMTP-Konfiguration)

:::note Kein Profil-Audit
Das Erstellen, Ändern und Löschen von Speicher-Profilen (Verbindungsprofile) wird **nicht** im Audit-Log erfasst. Ebenso werden Password-Reset-Anforderungen nicht als eigene Audit-Action protokolliert (der Reset-Flow verwendet separate, begrenzte Reset-/E-Mail-Änderungs-Tokens).
:::

## IP-Bereinigung

IP-Adressen in Audit-Logs werden bereinigt (Stripping von Steuerzeichen & CR/LF gegen Log-Injection, CWE-117).