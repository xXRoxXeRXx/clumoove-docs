---
id: single-migrations
title: Einzel-Migrationen
sidebar_position: 1
---

# Einmalige Migrationen durchführen

Eine Migration kopiert Dateien, Ordnerstrukturen, Kalender oder Kontakte von einem Quellspeicher zu einem Zielspeicher.

## 1. Migration konfigurieren

1. Klicke im Dashboard auf **Neue Migration erstellen**.
2. Wähle das Quellprofil aus und markiere die Ordner im Dateibrowser.
3. Wähle das Zielprofil aus und gib den Zielordner an.
4. Wähle die Ressourcen-Typen aus:
   - `Dateien`: Durchsucht und überträgt Ordner und Dateien.
   - `Kalender`: Überträgt VCALENDAR-Einträge.
   - `Kontakte`: Überträgt VCARD-Kontakte.
5. Stelle die Anzahl paralleler Übertragungsthreads ein (1 bis 16).

## 2. Fortschritt und Überwachung

Nach dem Start zeigt die Detailseite den Fortschritt in Echtzeit an:
- Übertragene Dateien und Datenrate
- Gesamtzahl indizierter, übertragener, übersprungener und fehlgeschlagener Dateien
- Fehlerprotokolle für einzelne Ordner
