---
id: recurring-syncs
title: Wiederkehrende Syncs und Zeitpläne
sidebar_position: 4
---

# Wiederkehrende Sync-Jobs und Zeitpläne

Sync-Jobs gleichen ausgewählte Dateien und Ordner wiederholt ab. Sie unterstützen keine Kalender oder Kontakte; Immich ist für Syncs nicht verfügbar.

## Modus und Konflikte

- **Einweg-Sync:** Änderungen der Quelle bestimmen den Zielstand.
- **Zweiweg-Sync:** Änderungen werden in beide Richtungen abgeglichen. Bei gleichzeitig geänderten Objekten entscheidest du zwischen Quellstand übernehmen, beide Stände durch Umbenennen behalten oder Konflikt überspringen.
- **Löschweitergabe:** Optional und standardmäßig aus. Mit ihr werden Löschungen an die andere Seite weitergegeben. Ein unvollständiger Scan beendet den Durchlauf, statt Löschungen aus unsicheren Daten abzuleiten.

## Intervall, Leistung und Überlappung

Die Oberfläche bietet 5, 15 oder 30 Minuten sowie 1, 6 oder 24 Stunden. Pro Job sind 1–16 Threads und 0–1000 Mbps möglich; `0` bedeutet unbegrenzt. Die Werte für Threads und Bandbreite lassen sich auch während eines Laufs ändern.

Ein Job startet nicht doppelt. Ist er beim nächsten Termin noch `RUNNING`, `INDEXING`, `VERIFYING` oder wegen eines Verbindungsproblems pausiert, wird dieser Termin übersprungen. Nach erfolgreichem Lauf werden die Statistiken und der neue Vergleichsstand zusammen gespeichert.

## Bestehende Jobs bearbeiten

Bearbeite einen `IDLE`-Job im Sync-Dashboard, um Pfade, Zielordner, Richtung, Löschweitergabe, Konfliktstrategie oder Intervall zu ändern. Solche Änderungen setzen den Vergleichsstand zurück; der nächste Lauf erstellt einen frischen Ausgangsstand. Ändere Zugangsdaten dagegen in der zugehörigen gespeicherten Verbindung oder lege einen neuen Job an.
