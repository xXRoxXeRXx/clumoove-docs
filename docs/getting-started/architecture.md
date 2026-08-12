---
id: architecture
title: Architektur und Konzepte
sidebar_position: 4
---

# Architektur und Konzepte

Clumoove ist modular aufgebaut, um Ausfallsicherheit und hohe Parallelität bei Dateiübertragungen zu gewährleisten.

## Hauptkomponenten

1. API Gateway (`cmd/api`)
   - Verarbeitet HTTP-Anfragen, Authentifizierung (JWT), TOTP-2FA und Rollenrechte (Benutzer und Administratoren).
   - Betreibt den Hintergrund-Scheduler (`scheduler.Run`), der fällige Migrationen und Sync-Jobs startet. Verteilte Redis-Sperren (`SET NX`) verhindern doppelte Starts bei mehreren Instanzen.
   - Verarbeitet OAuth2-Autorisierungen und betreibt den Rotationsdienst (`RunOAuthRotationDaemon`), der Refresh-Tokens vor ihrem Ablauf erneuert.
   - Erzwingt Rate-Limiting, SSRF-Schutz und Sicherheits-Header.

2. Migration Worker (`cmd/worker`)
   - Übernimmt Aufgaben aus der PostgreSQL-Warteschlange per `SELECT FOR UPDATE SKIP LOCKED`.
   - Führt Datei-Streams im Arbeitsspeicher aus, indexiert Verzeichnisse und prüft Prüfsummen.
   - Betreibt Hintergrunddienste für Worker-Heartbeats, Retries, Verbindungs-Wiederherstellung, verwaiste Aufgaben, Benachrichtigungen und Prüfsummenvalidierung.
   - Versendet Benachrichtigungen (E-Mail, Gotify, ntfy, Telegram, Discord) über eine Datenbank-Outbox.

3. PostgreSQL-Datenbank
   - Speichert Benutzer, Verbindungsprofile, Migrationen, Aufgaben, Sync-Jobs, Audit-Logs, Zeitpläne, SMTP- und OAuth-Einstellungen sowie die Benachrichtigungs-Outbox.
   - Dient gleichzeitig als Aufgaben-Warteschlange und verwaltet exklusive Zugriffe (Leases) für Verifizierungsdurchläufe.

4. Redis-Queue und Sperren
   - Speichert Heartbeats der Worker, verteilte Dienst-Sperren (`SET NX`), Anfragedrosselungen und Nachrichtenkanäle (Pub/Sub) für Abbrüche und Bandbreitenänderungen.
   - Redis ist passwortgeschützt und nur intern erreichbar.

## Ablauf einer Migration

```
1. Migration wird gestartet
        │
        ▼
2. Indexer durchsucht Quellspeicher (Breitensuche mit Zyklen-Erkennung)
        │  · Fehlerhafte Dateien oder Ordner werden protokolliert und übersprungen
        ▼
3. Worker verarbeiten Aufgaben parallel (RAM-Stream, 1–16 Threads)
        │  · Prüfsummenberechnung erfolgt direkt während des Streams
        ▼
4. Checksum-Verifizierung (Prüfung von Quelle, Stream und Ziel)
        │  · Fallback auf Dateigröße, falls keine vergleichbaren Hashes existieren
        ▼
5. Abschluss: Statusaktualisierung, Erstellung des CSV-Berichts und Versand von Benachrichtigungen
```

## Sync-Jobs

Synchronisationsabläufe laufen als API-Prozesse. Sie ermitteln Abweichungen zum gespeicherten Zustand (`sync_state`), erstellen Aufgaben für Upload, Download oder Löschung und speichern nach Abschluss den neuen Status. Tritt beim Schreiben des Status ein Fehler auf, wird der Durchlauf als fehlerhaft markiert. Bei Abbrüchen bleibt die Instanzsperre bestehen, während aktive Worker noch laufende Dateien abschließen (30 Sekunden Wartezeit).