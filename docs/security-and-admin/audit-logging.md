---
id: audit-logging
title: Audit-Logging und Sicherheitsüberwachung
sidebar_position: 3
---

# Audit-Logging und Sicherheitsüberwachung

Sicherheits- und betriebsrelevante Aktionen werden best-effort in `audit_log` festgehalten. Ein Fehler beim Schreiben des Audit-Logs blockiert die eigentliche Benutzeraktion nicht.

## Erfasste Ereignisse

| Bereich | Beispiele |
|---|---|
| Konten | Anmeldung, fehlgeschlagene Anmeldung, Registrierung, Sitzungswiderruf, 2FA-Änderungen |
| Verbindungen und Dateimanager | Verbindung erstellt, geändert oder gelöscht; Datei-Upload abgeschlossen; Ordner angelegt |
| Übertragungen | Migrationen und Syncs erstellt, gestartet, pausiert, fortgesetzt, abgeschlossen, fehlgeschlagen oder gelöscht |
| Backups und Wiederherstellungen | Backup- und Snapshot-Ereignisse, Repository-Prüfungen sowie Erstellung, Vorschau, Start, Abschluss oder Abbruch einer Wiederherstellung |
| Administration | Benutzer- und Rollenänderungen, Sperrungen sowie System-, SMTP- und OAuth-Anbieter-Einstellungen |

Audit-Einträge enthalten keine Passwörter, Tokens oder andere Geheimnisse. Pfade sind ebenfalls kein normaler Bestandteil der Ereignisdetails.

## Zugriff und IP-Adressen

Nur Administratoren können das Audit-Log einsehen. IP-Werte werden vor dem Speichern von Steuerzeichen und Zeilenumbrüchen bereinigt, um Log-Injektionen zu verhindern.
