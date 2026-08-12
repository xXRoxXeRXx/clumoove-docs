---
id: conflict-strategies
title: Konfliktstrategien (SKIP, OVERWRITE, RENAME)
sidebar_position: 2
---

# Konfliktstrategien bei Dateikollisionen

Wenn am Zielort bereits eine Datei mit identischem Namen existiert, wendet Clumoove die gewählte Konfliktstrategie an. Zuvor werden Dateinamen bereinigt und Konflikte bei Groß- und Kleinschreibung aufgelöst.

## 1. `SKIP` (Überspringen)

Prüft die Dateigröße am Zielort. Existiert die Datei und stimmt ihre Größe überein, wird der Upload übersprungen. Dies eignet sich für die Wiederholung abgebrochener Übertragungen.

## 2. `OVERWRITE` (Überschreiben)

Lädt die neue Datei zunächst in eine temporäre Datei (`filename.tmp`) auf dem Zielserver hoch. Nach erfolgreichem Stream und Prüfsummen- oder Größen-Check wird die Datei atomar umbenannt, sofern der Speicheranbieter dies unterstützt. Dadurch bleibt bei Verbindungsabbrüchen die ursprüngliche Datei erhalten.

Speicheranbieter ohne Unterstützung für atomares Umbenennen (S3, Seafile und Immich) schreiben direkt auf den Zielpfad. Immich unterstützt `OVERWRITE` nicht nativ und nutzt stattdessen das Verhalten von `SKIP`.

## 3. `RENAME` (Umbenennen)

Erstellt bei Namenskonflikten automatisch eine neue Datei mit laufender Nummer. Aus `dokument.pdf` wird `dokument_1.pdf` (bis zu 100 Versuche). Es werden keine bestehenden Dateien überschrieben. Für Immich steht `RENAME` nicht zur Verfügung.

:::note Kalender und Kontakte
Kalender (CalDAV) und Kontakte (CardDAV) werden bei Einzel-Migrationen unabhängig von der gewählten Strategie immer überschrieben (`OVERWRITE`). Bei Sync-Jobs werden Kalender und Kontakte nicht verarbeitet.
:::