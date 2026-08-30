---
id: common-errors
title: Fehlercodes und Behebung
sidebar_position: 1
---

# Fehlercodes und Behebung

Die API gibt ausschließlich maschinenlesbare `error_code`-Werte zurück. Die Oberfläche übersetzt sie in die gewählte Sprache; unbekannte Codes fallen auf `errors.UNKNOWN` zurück.

## Anmeldung und Verbindungen

| Code | Bedeutung und Behebung |
|---|---|
| `UNAUTHORIZED` | Anmelden oder Sitzung erneuern. |
| `CREDENTIALS_INVALID` / `USER_DISABLED` | Zugangsdaten prüfen; nach fünf Fehlversuchen gilt eine 15-Minuten-Sperre, administrative Sperrungen müssen Admins aufheben. |
| `OAUTH_PROVIDER_MISSING` | Der Administrator muss Client-ID und Secret unter **Administration → System** hinterlegen. |
| `REFRESH_TOKEN_INVALID` / `REFRESH_TOKEN_MISSING` | Gespeicherte OAuth-Verbindung erneut autorisieren. |
| `SOURCE_URL_INVALID` / `TARGET_URL_INVALID` | HTTPS-URL und SSRF-Vorgaben prüfen. Loopback und Link-Local sind immer unzulässig. |
| `SOURCE_CONNECTION_FAILED` / `TARGET_CONNECTION_FAILED` | URL, Zugangsdaten, Zertifikat und Netzwerkzugriff prüfen. |
| `PROFILE_NOT_FOUND` / `PROFILE_NAME_EXISTS` | Das passende eigene Profil wählen bzw. einen eindeutigen Namen verwenden. |
| `MEGA_MFA_UNSUPPORTED` | MEGA-Konten mit MFA können nicht verbunden werden. |

## Migration und Sync

| Code | Bedeutung und Behebung |
|---|---|
| `MIGRATION_NOT_FOUND` / `MIGRATION_NOT_OWNED` / `SYNC_NOT_FOUND` | Passendes Benutzerkonto und vorhandenen Auftrag prüfen. |
| `MIGRATION_INVALID_STATE` / `SYNC_INVALID_STATE` | Die Aktion ist im aktuellen Status nicht erlaubt; laufende Jobs erst pausieren oder abschließen lassen. |
| `SYNC_INTERVAL_INVALID` | Erlaubt sind 5, 15, 30, 60, 360 oder 1440 Minuten. |
| `NO_SOURCE_PATHS` | Mindestens eine Datei oder einen Ordner wählen. |
| `THREADS_OUT_OF_RANGE` / `BANDWIDTH_OUT_OF_RANGE` | 1–16 Threads bzw. 0–1000 Mbps festlegen. |
| `CONFLICT_STRATEGY_INVALID` | Nur `SKIP`, `OVERWRITE` oder `RENAME` verwenden. |

## Backup und Wiederherstellung

| Code | Bedeutung und Behebung |
|---|---|
| `BACKUP_CRON_INVALID` / `BACKUP_TIMEZONE_INVALID` / `BACKUP_RETENTION_INVALID` | Fünfteiligen Cron-Ausdruck, IANA-Zeitzone und Aufbewahrung von 1–365 prüfen. |
| `BACKUP_TARGET_NOT_EMPTY` | Einen leeren, ausschließlich für das Backup verwendeten Zielordner wählen. |
| `BACKUP_PATHS_INVALID` / `BACKUP_SOURCE_TARGET_OVERLAP` | Nicht überlappende absolute Quellpfade wählen; das Repository darf nicht Teil der Quelle sein. |
| `IMMICH_BACKUP_UNSUPPORTED` | Einen anderen Anbieter für Backup-Quelle und -Ziel verwenden. |
| `RESTORE_PREVIEW_EXPIRED` / `RESTORE_PREVIEW_STALE` | Die schreibgeschützte Wiederherstellungsvorschau neu erstellen und bestätigen. |
| `RESTORE_PACK_CORRUPT` | Repository-Prüfung starten und fehlende oder beschädigte Pack-Dateien im Ziel prüfen. |

## Eingaben

`INVALID_BODY` weist auf ungültige oder zu große Formulardaten hin. Passwörter müssen mindestens 12 und höchstens 72 Bytes lang sein. Für Ressourcen sind nur `files`, `calendars` und `contacts` zulässig.
