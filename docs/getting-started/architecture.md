---
id: architecture
title: Architektur & Konzept
sidebar_position: 4
---

# System-Architektur & Konzepte

Clumoove ist modular aufgebaut, um maximale Ausfallsicherheit und hohe Parallelität bei großen Datei-Übertragungen zu gewährleisten.

## Hauptkomponenten

1. **API Gateway (`cmd/api`)**:
   - Nimmt HTTP/REST-Anfragen entgegen und handhabt Benutzer-Authentifizierung (JWT), TOTP-2FA und Rollen (USER/ADMIN).
   - Führt den **Hintergrund-Scheduler** (`scheduler.Run`) aus, der fällige Migrationen und Sync-Jobs minütlich triggert (Redis-`SET NX`-Locking pro Schedule verhindert Multi-Instance-Doppeltrigger).
   - Verarbeitet OAuth2-Autorisierungen und betreibt den **OAuth-Rotationsdaemon** (`RunOAuthRotationDaemon`), der Refresh-Tokens für Dropbox, Google, OneDrive und HiDrive vor Ablauf rotiert.
   - Setzt Rate-Limiting, SSRF-Schutz und Security-Header durch.

2. **Migration Worker (`cmd/worker`)**:
   - Entnimmt Tasks aus der PostgreSQL-Queue via `SELECT FOR UPDATE SKIP LOCKED` (`RUNNING`/`INDEXING` für Migrationen, `RUNNING` für Sync-Pässe).
   - Führt Datei-Streams (RAM-Buffer, Zero Disk Retention), Verzeichnis-Indexierung (BFS) und 3-Wege-Checksummenprüfungen aus.
   - Betreibt mehrere Hintergrund-Scheduler: Worker-Liveness-Heartbeat, Retry-Scheduler, Connection-Recovery, Orphaned-Task-Recovery, Notifier (durable Outbox), Progress-Reconciler und Checksum-Verifier.
   - Versendet Benachrichtigungen (E-Mail, Gotify, ntfy, Telegram, Discord) über die dauerhafte Outbox.

3. **PostgreSQL Database**:
   - Speichert Benutzer, Verbindungsprofile, Migrationen, Tasks, Sync-Jobs, Audit-Logs, Zeitpläne, instanzweite SMTP-/OAuth-Konfiguration und die Notification-Outbox.
   - Dient zugleich als native Task-Queue (Skip-Locked) und Single-Writer-Fencing für Verifizierungs-Pässe (Lease/Generation).

4. **Redis Queue & Locks**:
   - Worker-Liveness-Heartbeat-Store, verteilte Scheduler-/Recovery-/OAuth-Sperren (`SET NX`), Rate-Limiting (Fixed-Window), sowie Cancellation-/Bandwidth-Pub/Sub.
   - Redis ist passwortgeschützt und nicht am Host-Netzwerk exponiert.

## Ablauf einer Migration

```
1. Benutzer startet Migration
        │
        ▼
2. Indexer durchsucht Quell-Speicher (BFS, visited-Map gegen Zyklen)
        │  · einzelne Datei-/Ordnerfehler werden aufgezeichnet und übersprungen
        ▼
3. Worker verarbeitet Tasks parallel (RAM-Stream, konfigurierbare Threads 1–16)
        │  · io.TeeReader berechnet Provider-Hash während des Streams
        ▼
4. Checksum-Verifizierer (3-Wege-Hash: Quelle · Stream · Ziel)
        │  · Fallback auf Dateigröße, wenn Hashes nicht vergleichbar sind
        ▼
5. Abschluss: Status, Statistiken & CSV-Report; Notifications via Outbox
```

## Sync-Jobs

Sync-Pässe laufen als API-Goroutinen (Coordinator). Sie bauen ein Delta zur persistierten `sync_state`-Basis auf, erstellen Upload-/Download-/Delete-Tasks (Ein-Wege oder Zwei-Wege) und commiten am Ende atomar die neuen Statistiken, die reconcilte Basis und den `IDLE`-Übergang. Ein Basis-Schreib-Fehler rollt den Erfolg zurück und schlägt den Durchlauf fehl. Bei Abbruch behält der Coordinator seinen Cross-Instance-Pass-Lock, während Worker drainen (30-s-Grace-Period).