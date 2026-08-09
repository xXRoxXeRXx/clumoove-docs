---
id: conflict-strategies
title: Konfliktstrategien (SKIP, OVERWRITE, RENAME)
sidebar_position: 2
---

# Konfliktstrategien bei Dateikollisionen

Wenn am Zielort bereits eine Datei mit identischem Namen existiert, wendet Clumoove die von dir gewählte Konfliktstrategie an. Vor der Strategie laufen stets **Dateinamen-Sanitisierung** und **Case-Collision-Auflösung** (für case-insensitive Ziele).

## 1. `SKIP` (Überspringen)
- **Verhalten**: Prüft die Dateigröße am Ziel. Wenn die Datei existiert und die Größe übereinstimmt, wird der Upload übersprungen (Short-Circuit).
- **Einsatz**: Ideal für schnelle Wiederholungen abgebrochener Übertragungen.

## 2. `OVERWRITE` (Sicheres Überschreiben)
- **Verhalten**: Clumoove lädt die neue Datei zunächst in eine temporäre Datei (`filename.tmp`) auf dem Zielserver hoch. Nach erfolgreichem Stream und Hash-/Größen-Check wird die Datei **atomar umbenannt** (Promotion) — sofern der Anbieter atomares Promoten unterstützt.
- **Vorteil**: Bei Verbindungsunterbrechungen bleibt die alte Originaldatei unbeschädigt.
- **Nicht-atomare Anbieter**: S3, Seafile und Immich unterstützen kein atomares Promoten. Hier lädt Clumoove **direkt auf den finalen Pfad** hoch (die alte Datei wird überschrieben). Immich unterstützt `OVERWRITE` zudem nativ nicht und verwendet stattdessen die Duplicate-`SKIP`-Logik.

## 3. `RENAME` (Automatisch Umbenennen)
- **Verhalten**: Wenn `dokument.pdf` existiert, erstellt Clumoove automatisch `dokument_1.pdf` (bis zu **100 Suffix-Versuche**).
- **Vorteil**: Keine Daten werden überschrieben.
- **Immich**: `RENAME` wird für Immich-Ziele nicht unterstützt.

:::note Kalender & Kontakte
Kalender (CalDAV) und Kontakte (CardDAV) werden bei Einzel-Migrationen **immer überschrieben** (`OVERWRITE`), unabhängig von der gewählten Strategie. Ein `SKIP` würde veraltete Einträge stehen lassen und ist für dynamische Daten nicht zulässig. Diese Regel gilt nur für **Einzel-Migrationen** — Sync-Jobs sind rein dateibasiert.
:::