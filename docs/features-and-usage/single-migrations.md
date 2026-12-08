---
id: single-migrations
title: Einzel-Migrationen
sidebar_position: 1
---

# Einmalige Migrationen durchführen

Eine Migration überträgt einmalig ausgewählte Dateien und Ordner. Nextcloud und Google Drive können zusätzlich Kalender und Kontakte übertragen; OneDrive Personal und Microsoft 365 unterstützen Outlook-Kalender und -Kontakte als Quelle bei einmaligen Migrationen. Immich unterstützt ausschließlich Dateien und nur bei einmaligen Migrationen.

## Migration einrichten

1. Starte im Dashboard eine neue Übertragung und verbinde Quelle sowie Ziel oder wähle gespeicherte [Verbindungen](./connection-profiles.md).
2. Wähle im Browser die zu übertragenden Pfade und am Ziel den Stammordner.
3. Lege Ressourcen, Konfliktstrategie, Threads (1–16) und optional eine Bandbreitengrenze fest.
4. Starte sofort oder aktiviere einen einmaligen Zeitpunkt. Geplante Migrationen werden zu diesem Zeitpunkt indexiert und ausgeführt.

`SKIP`, `OVERWRITE` und `RENAME` sind in der [Konfliktstrategie-Referenz](./conflict-strategies.md) beschrieben. Kalender und Kontakte werden immer überschrieben, damit keine veralteten dynamischen Daten erhalten bleiben.

## Fortschritt, Steuerung und Bericht

Die Detailansicht zeigt Dateien, Bytes, aktive Transfers und Fehler live über eine angemeldete Verbindung. Je nach Status kannst du pausieren, fortsetzen oder abbrechen und die Thread-Anzahl bzw. das Bandbreitenlimit anpassen.

Fehler beim Indexieren einzelner Pfade halten die gesamte Migration nicht an. Nach Abschluss steht ein CSV-Bericht mit fehlgeschlagenen Aufgaben und Indexierungsfehlern bereit. Der [Integritätscheck](./verification.md) erklärt, welche Prüfungen nach einem Transfer erfolgen.
