---
id: architecture
title: Architektur und Konzepte
sidebar_position: 4
---

# Architektur und Konzepte

Clumoove trennt die Web-API von den Hintergrund-Workern. Übertragungen werden gestreamt; normale Dateiübertragungen verwenden keinen lokalen Dateizwischenspeicher.

## Hauptkomponenten

| Komponente | Aufgabe |
|---|---|
| API Gateway | Anmeldung, Rechteprüfung, Benutzeroberfläche-API, OAuth, Scheduler, Server-Sent Events und Erstellung von Sync- sowie Restore-Vorschauen |
| Worker | Migrationen und Sync-Aufgaben, Backup-Läufe, Wiederherstellungen, Integritätsprüfungen, Wiederholungen und Benachrichtigungen |
| PostgreSQL | Dauerhafte Systemdaten und native Aufgabenwarteschlange mit `SELECT … FOR UPDATE SKIP LOCKED` |
| Redis | Rate Limits, verteilte Sperren, Worker-Heartbeats, kurzlebige Download-Tickets sowie Abbruch- und Bandbreitenereignisse; keine Aufgabenwarteschlange |

## Migration und Sync

Bei einer Migration durchsucht der Indexer die ausgewählten Verzeichnisse per Breitensuche. Fehler einzelner Einträge werden protokolliert, statt den gesamten Auftrag anzuhalten. Worker übernehmen die daraus entstandenen Aufgaben parallel, prüfen die Übertragung und veröffentlichen den Abschlussbericht.

Ein Sync-Lauf erzeugt aus dem gespeicherten vorherigen Zustand eine neue Delta-Menge. Der endgültige Statistikstand, der neue Synchronisationszustand und der Übergang zurück zu `IDLE` werden gemeinsam gespeichert. Läuft ein Job noch, überspringt der Scheduler den nächsten Fälligkeitstermin.

## Backup und Wiederherstellung

Ein Backup liest die ausgewählten Dateien in 4-MiB-Blöcken, dedupliziert gleiche SHA-256-Blöcke und schreibt unveränderliche Packs bis 64 MiB in ein eigenes Repository-Verzeichnis. Nach erfolgreicher Prüfung ist der Snapshot `READY`; bei einzelnen nicht kritischen Leseproblemen kann er als `PARTIAL` erscheinen. Die Aufbewahrung löscht ältere Snapshots über dem festgelegten Limit.

Eine Wiederherstellung hat immer zwei Phasen: Zuerst erzeugt Clumoove eine schreibgeschützte Vorschau mit Konfliktzählung und Beispielen. Erst das Bestätigen dieser Vorschau startet den Restore-Lauf. So können Dateien nicht versehentlich ohne vorherige Konfliktprüfung überschrieben werden.
