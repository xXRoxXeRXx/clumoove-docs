---
id: user-management
title: Benutzerverwaltung und Rollen
sidebar_position: 1
---

# Benutzerverwaltung und Rollen

Clumoove verwendet ein rollenbasiertes Rechtesystem (RBAC).

## Benutzerrollen

1. Administrator (`ADMIN`)
   Vollzugriff auf Einstellungen, Benutzerverwaltung und Audit-Logs. Kann Konten erstellen, bearbeiten, sperren und freischalten.

2. Benutzer (`USER`)
   Kann eigene Verbindungsprofile anlegen, Migrationen und Sync-Jobs starten sowie eigene Berichte einsehen. Zugriff auf Daten anderer Konten ist nicht möglich.

## Konten sperren oder freischalten

Wird ein Benutzerkonto gesperrt:
- Alle aktiven Migrationen und Sync-Jobs des Benutzers werden pausiert.
- Laufende Dateiübertragungen werden abgebrochen.
- Bei der Freischaltung des Kontos werden die Zeitpläne wieder aktiviert.
