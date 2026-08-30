---
id: conflict-strategies
title: Konfliktstrategien (SKIP, OVERWRITE, RENAME)
sidebar_position: 3
---

# Konfliktstrategien bei Dateikollisionen

Wenn bereits ein Zielobjekt mit demselben Namen existiert, bereinigt Clumoove zunächst den Dateinamen und behandelt Kollisionen auf Zielen ohne Groß-/Kleinschreibungsunterscheidung. Danach gilt die ausgewählte Strategie.

| Strategie | Wirkung |
|---|---|
| `SKIP` | Gleiche Dateien werden übersprungen; bei einem existierenden, aber abweichenden Ziel bleibt dieses unverändert und die Aufgabe wird als übersprungen bzw. konfliktbehaftet erfasst. |
| `OVERWRITE` | Der Quellstand ersetzt den Zielstand. Bei atomarem Umbenennen lädt Clumoove zunächst nach `.tmp` und fördert erst nach erfolgreichem Transfer; andere Ziele schreiben direkt in den Zielpfad. |
| `RENAME` | Der Quellstand bleibt erhalten und erhält bei Bedarf einen Suffix wie `_1`. Clumoove probiert höchstens 100 Namen. |

## Anbieterabhängige Grenzen

S3, Seafile und Koofr können das temporäre Objekt nicht atomar zum endgültigen Namen fördern; `OVERWRITE` schreibt dort direkt. Immich erkennt Duplikate nativ und unterstützt für Migrationen ausschließlich dieses `SKIP`-Verhalten – kein Überschreiben oder Umbenennen.

:::note Kalender und Kontakte
Kalender und Kontakte werden bei Migrationen immer überschrieben. Sync-Jobs unterstützen nur Dateien.
:::
