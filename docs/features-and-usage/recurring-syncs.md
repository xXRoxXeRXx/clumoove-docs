---
id: recurring-syncs
title: Wiederkehrende Syncs und Zeitpläne
sidebar_position: 3
---

# Wiederkehrende Sync-Jobs und Zeitpläne

Neben einmaligen Migrationen unterstützt Clumoove das automatische Synchronisieren von Ordnern nach Zeitplan.

:::note Nur für Dateien
Sync-Jobs verarbeiten ausschließlich Dateien. Kalender und Kontakte werden nicht unterstützt. Immich ist als Sync-Ziel nicht verfügbar.
:::

## Modusauswahl

- Ein-Wege-Sync (`one_way`): Überträgt Änderungen von der Quelle zum Ziel. Die Quelle überschreibt den Zielstand.
- Zwei-Wege-Sync (`two_way`): Gleicht Änderungen in beiden Richtungen ab. Bei Namenskonflikten greift die gewählte Konfliktstrategie (`SKIP`, `OVERWRITE`, `RENAME`).
- Löschweitergabe: Optional und standardmäßig deaktiviert. In der Quelle gelöschte Dateien werden im Ziel entfernt (im Zwei-Wege-Modus auch umgekehrt). Ein unvollständiger Scan bricht den Durchlauf ab.

## Intervalle

Sync-Jobs laufen in festen Intervallen. In der Benutzeroberfläche stehen folgende Werte zur Auswahl:

| Intervall | Wert in Minuten |
|---|---|
| 5 Minuten | `5` |
| 15 Minuten | `15` |
| 30 Minuten | `30` |
| 1 Stunde | `60` |
| 6 Stunden | `360` |
| 24 Stunden | `1440` |

Abweichende Werte werden beim Speichern abgewiesen (`SYNC_INTERVAL_INVALID`).

## Bandbreitenbegrenzung

Pro Sync-Job kann ein Bandbreitenlimit zwischen 0 und 1000 Mbps eingestellt werden (0 bedeutet unbegrenzt). Änderungen werden auch während eines laufenden Durchlaufs übernommen.

## Überlappungsschutz

Der Scheduler verhindert parallele Ausführungen desselben Jobs. Läuft ein Sync-Job beim Erreichen des nächsten Intervalls noch, wird der neue Durchlauf übersprungen. Die Status `RUNNING`, `INDEXING`, `VERIFYING` und `PAUSED_CONNECTION_LOSS` verhindern einen Neustart.

## Bestehende Sync-Jobs bearbeiten

Angelegte Sync-Jobs lassen sich im **Sync-Dashboard** über die Schaltfläche **Bearbeiten** anpassen:

- Quellpfade: Ordner und Dateien auswählen oder abwählen.
- Zielverzeichnis: Zielordner anpassen.
- Modus und Optionen: Wechsel zwischen Ein-Wege- (`one_way`) und Zwei-Wege-Sync (`two_way`), Löschweitergabe umschalten oder Konfliktstrategie (`SKIP`, `OVERWRITE`, `RENAME`) ändern.
- Intervall: Wert aus der Tabelle oben wählen.
- Bandbreite: Limit anpassen.

:::warning Verbindungsdaten sind nicht änderbar
Die Quell- und Zielverbindungen (Speicheranbieter, URL, Zugangsdaten, Tokens) bleiben nach dem Erstellen unverändert. Bei geänderten Zugangsdaten muss ein neuer Sync-Job angelegt werden. Änderungen an Pfaden oder Modus setzen den Speicherzustand (`sync_state`) zurück, sodass der nächste Durchlauf den Stand neu ermittelt. Das Bearbeiten ist nur im Status `IDLE` möglich.
:::