---
id: backups-and-restore
title: Backups, Snapshots und Wiederherstellung
sidebar_position: 5
---

# Backups, Snapshots und Wiederherstellung

Ein Backup erstellt unveränderliche Punkt-in-Zeit-Snapshots ausgewählter Dateien. Clumoove zerlegt Dateien in 4-MiB-Blöcke, dedupliziert identische SHA-256-Blöcke und legt die Daten in einem eigenen Repository-Verzeichnis auf dem Ziel ab. Verwende einen leeren Zielordner ausschließlich für dieses Backup.

## Backup anlegen

1. Wähle im Übertragungsassistenten **Backup** sowie gespeicherte Quell- und Zielverbindungen. Immich kann nicht als Backup-Quelle oder -Ziel dienen.
2. Wähle nicht überlappende absolute Quellpfade und einen leeren Repository-Zielordner.
3. Lege Aufbewahrung (1–365 Snapshots), Threads und einen Zeitplan fest. Neben stündlich, täglich, wöchentlich und monatlich ist ein fünfteiliger Cron-Ausdruck in einer IANA-Zeitzone möglich.
4. Starte sofort oder warte auf den nächsten Termin. Jeder Lauf veröffentlicht nach der Pack-Prüfung einen Snapshot mit `READY` oder bei nicht kritischen Lesefehlern `PARTIAL`.

Ältere Snapshots oberhalb der Aufbewahrungszahl werden automatisch bereinigt. Lösche Repository-Dateien nicht manuell.

## Repository prüfen

Im Snapshot-Browser kannst du eine Prüfung starten: **Metadaten**, ein begrenztes Lese-Budget oder eine vollständige Prüfung. Die Prüfung kontrolliert Katalog und Pack-Dateien; ihr Fortschritt bleibt sichtbar und sie kann bei Bedarf abgebrochen werden.

## Sicher wiederherstellen

1. Öffne einen Snapshot, markiere die gewünschten Pfade und wähle ein Zielprofil oder eine direkte Zielverbindung.
2. Wähle Zielordner, Konfliktstrategie, Threads und optional ein Bandbreitenlimit.
3. Erzeuge die Vorschau. Sie liest das Ziel nur und zeigt Anzahl von Konflikten, Zusammenführungen, Umbenennungen, Überspringen und Beispielpfade.
4. Prüfe die Vorschau und bestätige sie erst dann. Dadurch entsteht ein Wiederherstellungslauf, dessen Fortschritt und CSV-Bericht du verfolgen kannst.

Eine Vorschau ist kurzlebig und an ihre exakte Konfiguration gebunden. Änderungen an Ziel, Auswahl oder Konfliktstrategie erfordern eine neue Vorschau.
