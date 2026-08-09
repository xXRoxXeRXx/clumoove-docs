---
id: recurring-syncs
title: Wiederkehrende Syncs & Zeitpläne
sidebar_position: 3
---

# Wiederkehrende Sync-Jobs & Zeitpläne

Neben Einmal-Migrationen ermöglicht Clumoove das automatische Synchronisieren von Ordnern nach Zeitplan.

:::note Sync ist rein dateibasiert
Sync-Jobs arbeiten **ausschließlich mit Dateien** (`files`). Kalender und Kontakte werden in Sync-Jobs nicht unterstützt (die Regel, dass Kalender/Kontakte immer überschrieben werden, gilt nur für **Einzel-Migrationen**). Immich als Sync-Ziel wird nicht unterstützt.
:::

## Modus-Auswahl

- **Ein-Wege-Sync (`one_way`)**: Spiegelt Änderungen von der Quelle zum Ziel (Quelle gewinnt immer, Konfliktstrategie kommt nicht zum Tragen).
- **Zwei-Wege-Sync (`two_way`)**: Gleicht Änderungen bidirektional ab. Hier greift die gewählte Konfliktstrategie (`SKIP`, `OVERWRITE`, `RENAME`) bei Kollisionen.
- **Löschweitergabe (Delete Propagation)**: Optional (standardmäßig deaktiviert). In der Quelle gelöschte Dateien werden im Ziel entfernt; im Zwei-Wege-Modus auch umgekehrt. Ein unvollständiger Scan schlägt den Durchlauf fehl, statt Löschungen zu fälschen.

## Intervalle

Sync-Jobs laufen in festen Intervallen. Im Web-UI stehen folgende Werte zur Auswahl:

| Intervall | Wert |
|---|---|
| 5 Minuten | `5` |
| 15 Minuten | `15` |
| 30 Minuten | `30` |
| 1 Stunde | `60` |
| 6 Stunden | `360` |
| 24 Stunden | `1440` |

Andere Werte werden beim Bearbeiten zurückgewiesen (`SYNC_INTERVAL_INVALID`).

## Bandbreiten-Limits (Mbps)

Du kannst pro Sync-Job ein **Live-Bandbreitenlimit** (0 bis 1000 Mbps; 0 = unbegrenzt) festlegen, das auch während eines laufenden Syncs in Echtzeit angepasst wird (Redis Pub/Sub benachrichtigt den laufenden Worker ohne Neustart).

## Überlappungsschutz

Der Clumoove-Scheduler verhindert automatisch das doppelte Ausführen eines Jobs: Wenn ein 60-Minuten-Sync nach 60 Minuten noch läuft, wird der nächste Durchlauf übersprungen und die nächste Ausführungszeit berechnet. Status `RUNNING`/`INDEXING`/`VERIFYING`/`PAUSED_CONNECTION_LOSS` blockieren einen erneuten Start.

---

## Bestehende Sync-Jobs bearbeiten

Bereits angelegte Sync-Jobs müssen nicht gelöscht und neu erstellt werden. Klicke im **Sync Dashboard** bei einem Job auf **Bearbeiten** (Stift-Symbol), um das Bearbeitungs-Modal zu öffnen. Bearbeitbar sind:

- **Quell-Pfade anpassen**: Wähle über den integrierten Dateibrowser zusätzliche Ordner/Dateien aus oder hebe die Auswahl auf.
- **Zielverzeichnis ändern**: Öffne den Ziel-Browser und passe den Ziel-Ordner an.
- **Modus & Optionen**: Wechsle zwischen Ein-Wege- (`one_way`) und Zwei-Wege-Sync (`two_way`), aktiviere/deaktiviere die Löschweitergabe oder ändere die Konfliktstrategie (`SKIP`, `OVERWRITE`, `RENAME`).
- **Intervall**: Wähle eines der oben genannten Intervalle.
- **Bandbreite**: Passe das Live-Bandbreitenlimit an.

:::warning Nicht bearbeitbar: Verbindungsdaten
Die **Quell-/Ziel-Verbindung selbst** (Provider, URL, Benutzername, Passwort, OAuth-Tokens) ist nach dem Anlegen **nicht mehr änderbar** und wird im Bearbeitungs-Modal nur lesend angezeigt. Bei geänderten Zugangsdaten lege einen neuen Sync-Job an. Änderungen am Scope/Modus setzen den Sync-Zustand (`sync_state`) zurück, sodass der nächste Durchlauf ein frisches Delta aufbaut. Bearbeiten ist nur möglich, wenn der Job nicht aktiv läuft (`RUNNING`/`INDEXING`/`VERIFYING` werden abgewiesen).
:::