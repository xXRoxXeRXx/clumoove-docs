---
id: index
title: Übersicht und Einführung
sidebar_position: 1
---

# Clumoove Dokumentation

Clumoove ist eine selbstgehostete Plattform für einmalige Migrationen, wiederkehrende Datei-Synchronisationen und versionierte Backups. Alle Jobs und gespeicherten Verbindungen gehören genau einem Benutzerkonto.

:::tip Was Clumoove abdeckt
- 19 Speicheranbieter für Dateien; Nextcloud und Google Drive zusätzlich für Kalender und Kontakte sowie Microsoft OneDrive als Quelle für Outlook-Kalender und -Kontakte
- einmalige oder zeitgesteuerte Migrationen, ein- und zweiseitige Sync-Jobs sowie geplante Snapshots
- verschlüsselte Verbindungsprofile, ein profilgebundener Dateimanager und Live-Fortschritt
- Prüfsummenvergleich, Größen-Fallback und exportierbare CSV-Berichte
:::

## Schnellnavigation

- [Installation mit Docker Compose](./installation.md)
- [Ersteinrichtung für Administratoren](./initial-setup.md)
- [Speicheranbieter verbinden](../storage-providers/index.md)
- [Migrationen, Syncs, Backups und Wiederherstellungen](../features-and-usage/single-migrations.md)
- [Verbindungen und Dateimanager](../features-and-usage/connection-profiles.md)
- [Fehlercodes und Behebung](../troubleshooting/common-errors.md)

## Die drei Arbeitsabläufe

| Arbeitsablauf | Zweck | Zeitplanung |
|---|---|---|
| Migration | Einmalig ausgewählte Dateien, Ordner, Kalender oder Kontakte übertragen | sofort oder zu einem einmaligen Zeitpunkt |
| Synchronisation | Dateiänderungen regelmäßig ein- oder zweiseitig abgleichen | Intervall von 5 Minuten bis 24 Stunden |
| Backup | Punkt-in-Zeit-Snapshots mit Deduplizierung anlegen und später wiederherstellen | Cron-Zeitplan in einer IANA-Zeitzone |

Die [Architekturübersicht](./architecture.md) erklärt, wie API, Worker, PostgreSQL und Redis diese Abläufe absichern.
